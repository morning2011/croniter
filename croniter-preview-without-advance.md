# croniter 预览不推进：预览、起点更新与方向切换的状态责任与兼容边界

分析对象：`src/croniter/croniter.py`（croniter `7.0.1.dev0`，分支 `task/214`，基线提交 `d409aa5`）。
验证方式：直接以 `src/` 下源码导入（Python 3.12.3 + python-dateutil 2.8.2），用独立探针脚本实测全部状态写入与序列对比；`pytest src/croniter/tests/` 全量 **267 passed**，其中 `test_get_next_update_current`（`src/croniter/tests/test_croniter.py:3308`）锁定了 `update_current=False` 的基本幂等语义。

## 结论先行

1. **"预览下一班"在 croniter 里没有专用 API；`get_next/get_prev(update_current=False)` 只保证不回写结果游标，并不保证实例状态零变化。** 一次调用的状态写入分三步，发生在计算之前的两步不受 `update_current` 控制（`croniter.py:431-450`）：

   ```python
   self.set_current(start_time, force=True)   # ① 传了 start_time 就强制 seek，连 update_current=False 也拦不住
   if is_prev is None: is_prev = self._is_prev
   self._is_prev = is_prev                    # ② 方向标志永远被覆写（影响迭代器协议）
   result = self._calc_next(is_prev)          # ③ 纯计算
   if update_current:
       self.cur = timestamp                   # ④ 只有这一步受 update_current 门控
   ```

2. 因此"哪些结果只属于查询、哪些会改变后续序列"的判据是**调用后活实例的残留状态 `(cur, tzinfo, _is_prev)` 是否被改写**，而不是返回值是不是"预览"。实测六种组合中，只有"**无 `start_time`、与正式通道同方向、且正式派发用显式命名方法**"的预览是严格查询；带候选起点的预览即使 `update_current=False` 也会把生产游标 seek 到候选锚点，切方向的预览会留下 sticky 方向标志。

3. **兼容边界可以精确表述为**：设预览前游标状态为 `S0=(C0, T, d0)`，无预览正式序列为 `S=[s1,s2,...]`（`s1=calc(C0)`，之后 `s_{k+1}=calc(s_k)`）。一次预览后正式序列 `S'` 与 `S` 逐元素相同，当且仅当预览满足：**(a) `cur` 仍为 `C0`；(b) `tzinfo` 未变；(c) 正式派发通道显式携带方向（`live.get_next()`/`live.get_prev()`），从而覆盖预览残留的 `_is_prev`。** 实测满足时 `S' == S` 且预览值恰好等于 `s1`（预览不消费班次，首个正式派发会重复该时间点一次——只要预览不写入派发台账，就没有重复派发）。

4. 排程服务的正确架构是**把预览放在隔离对象上求值**（一次性 `croniter` 实例或 `copy.copy(live)` 副本），生产实例的 `cur` 只由正式派发或用户显式提交改写；起点/方向属于"草稿配置"，提交时再整体应用。报告第 8 节给出已实测通过的 helper 与提交/取消协议。

---

## 1. 状态模型：实例上到底有哪些"状态"

一个长期存活的 `croniter` 对象承载的可变状态可以分成四类，责任各不相同：

| 状态字段 | 写入点 | 计算期是否读取 | 状态责任 |
|---|---|---|---|
| `cur: float` | `set_current` (`croniter.py:401`)、`_get_next` 结果回写 (`croniter.py:447`)、构造 (`:352`) | **是**，`_calc_next` 第一行 `timestamp_to_datetime(self.cur)` (`:502`) | **序列游标（唯一的位置真相）**。正式派发从哪里继续，完全由它决定 |
| `tzinfo: tzinfo \| None` | `set_current` 中 `self.tzinfo = start_time.tzinfo` (`:396`)；构造初始化 `:347` | **是**，`timestamp_to_datetime` (`:413-427`) 与 `_calc` 的 DST 处理 (`:810`) | 解释 `cur` 时间戳的时区；传 naive 起点会被置 `None`，传 aware 起点会换区 |
| `_is_prev: bool` | 构造 (`:362`)；每次 `_get_next` (`:437`)；`all_next/all_prev` 每次产出 (`:467,:483`) | 仅被 `_get_next` 当默认方向读取 (`:435-436`)，以及 `iter()` 选择生成器 (`:494`) | **sticky 方向标志**，只服务于无显式方向的迭代协议（`next(c)`、`for dt in c`） |
| `start_time` / `dst_start_time: float` | `set_current` (`:399-400`)、构造初值 (`:349-350`) | `dst_start_time` 仅在**构造期** `_expand(..., from_timestamp=self.dst_start_time if expand_from_start_time else None)` (`:357`) 读取；运行期计算不再读取 | 起点锚点的记录属性；`expand_from_start_time=True` 时它决定表达式周期相位的展开，**构造后改它不会重新展开** |
| `expanded` / `nth_weekday_of_month` / `nearest_weekday` / `_day_or` 等 | 构造期 `_expand` (`:354-360`) | 是，但 `_calc_next` 先做 `self.expanded[:]` 与 `.copy()` (`:503-504`)，DOM/DOW 并集拆分只重绑局部副本并还原 (`:533-542`) | 排程定义；支持的表达式形态下计算不回写这些结构（见 §4） |

关键观察：**`_calc_next` 是 `(cur, tzinfo, expanded, nth, nearest_weekday, 方向, 若干开关)` 的纯函数**；预览调用对后续序列的全部影响，都来自 `_get_next` 在计算之外对 `cur / tzinfo / _is_prev / start_time*` 的写入。这就是"状态责任"分析的立足点。

### 1.1 三个入口的方向语义

- `croniter.get_next(ret_type=None, start_time=None, update_current=True)` (`:371-378`)：显式以 `is_prev=False` 调用 `_get_next`；并有一条守卫——`expand_from_start_time=True` 时传 `start_time` 直接抛 `ValueError` (`:372-375`)。
- `croniter.get_prev(...)` (`:380-383`)：显式以 `is_prev=True` 调用；**没有** `expand_from_start_time` 守卫（不对称，见 §5 组合 F）。
- `__next__ = next = _get_next` (`:499`)：裸 `next(c)` / `for dt in c` 走 `_get_next` 全默认参数，`is_prev=None` → 沿用 `self._is_prev`，且 `update_current` 默认 `True`（即**会推进游标**）。
- `iter()` (`:493-494`)：按 `self._is_prev` 返回 `all_prev` 或 `all_next` 生成器；生成器每产出一个值都会把 `self._is_prev` 强制设为对应方向 (`:467,:483`)。

---

## 2. 入口状态写入矩阵（实测 + 代码定位）

下表中"seek"指 `set_current(start_time, force=True)` 对 `cur` 的重置；"回写结果"指 `self.cur = 算出的时间戳`。

| 调用（活实例 `live`） | seek 到传入起点？ | 回写结果游标？ | 写 `_is_prev`？ | 可能改 `tzinfo`/`start_time*`？ | 对后续序列的净影响 |
|---|---|---|---|---|---|
| `live.get_next()` | 否（`start_time=None`，守卫 `:394` 不满足） | **是** (`:447`) | 写 `False` | 否 | 正式前进一步：`cur=下一班` |
| `live.get_prev()` | 否 | **是** | 写 `True` | 否 | 正式后退一步：`cur=上一班` |
| `live.get_next(update_current=False)` | 否 | **否** | 写 `False` | 否 | 无（同向时）；返回值是查询结果 |
| `live.get_prev(update_current=False)` | 否 | **否** | **写 `True`** | 否 | `cur` 不动，但 sticky 方向被翻转（影响迭代器通道） |
| `live.get_next(start_time=A, update_current=False)` | **是**：`cur=A` | 否 | 写 `False` | **是**：`tzinfo=A.tzinfo`，`start_time/dst_start_time=A` 时间戳 | **起点 seek 泄漏**：游标停在候选锚点 A，而非结果 P |
| `live.get_prev(start_time=A, update_current=False)` | **是** | 否 | 写 `True` | 同上 | 同上，且方向标志为 prev |
| `live.set_current(A)`（默认 `force=True`） | 是 | — | 否 | 是 | 显式移动游标/锚点（提交动作） |
| `next(live)` / `for d in live` | 否 | **是** | 沿用并重写 `_is_prev` | 否 | 按 sticky 方向正式推进 |
| `live.all_next(..., update_current=False)` 每次 `next(gen)` | 仅首次且传了 `start_time` 时 | 否 | 每次写 `False` | 首次可能 | 重复产出同一个值（测试 `:3393-3401` 锁定），但会把标志钉在 forward |
| `live.get_current()` | — | — | — | 否 | 纯读（返回 `cur` 或按 `tzinfo` 转换的 datetime） |
| `croniter.expand(expr)` 类方法 | — | — | — | — | 纯解析，不接触实例 |

矩阵里最容易被误解的一格是第三/四行与第五/六行的差别：**`update_current=False` 的语义是"算出结果后不要把 `cur` 前移到结果"，不是"本次调用不碰任何状态"。** 它对 ① `set_current` 的起点重置和 ② `_is_prev` 的方向写入都没有约束力。既有测试 `test_get_next_update_current` 只验证了"不传 `start_time`、同方向、连续预览返回同值且 `get_current` 不变"（`test_croniter.py:3364-3390`），恰好没有覆盖这两个残留写入——这正是本报告要补齐的组合边界。

---

## 3. 计算的严格边界语义：游标时刻是"方向上的排他边界"

理解兼容边界还需要知道 `_calc` 如何处理游标恰好落在某个班次上的情况（`croniter.py:572-586`）：

```python
if is_prev:
    nearest_diff_method = self._get_prev_nearest_diff
    offset = relativedelta(microseconds=-1)          # 向后：先退 1 微秒
else:
    nearest_diff_method = self._get_next_nearest_diff
    offset = relativedelta(minutes=1) if len(expanded) == UNIX_CRON_LEN else relativedelta(seconds=1)
unaware_time = now.replace(tzinfo=None) + offset
...
unaware_time = unaware_time.replace(second=0, microsecond=0)   # 5 字段表达式
```

效果是**沿迭代方向严格越过游标瞬间**：

- 5 字段 `*/15 * * * *`，游标 `10:00:00`（本身就是匹配班）：
  - `get_next`：`10:00 + 1min → 10:01`，截到整分后从 `10:01` 找起 → 首个结果 **`10:15`**（不返回 `10:00`）；
  - `get_prev`：`10:00 − 1µs = 09:59:59.999999`，`replace(second=0, microsecond=0)` 回到 **`09:59:00`** 再向前找 → 首个结果 **`09:45`**（不返回 `10:00`）。
- 6/7 字段（含秒）用 `+1 秒` / `−1 微秒` 后清微秒，同理。

由此产生一个重要的**锚点不对称**：构造时 `start_time=A` 只是游标，不是候选。从 `A=2026-03-01 09:00`（`*/15` 的匹配时刻）预览：

- 向前"下一班" = **`09:15`**（实测）；
- 向后"上一班" = **`08:45`**（实测，默认相位 `[0,15,30,45]`）。

如果业务上希望"起点时刻本身若是班次就立即作为首班"（例如锚点表示"当前时刻，本轮 00 分就该派发"），不能直接把锚点当 `start_time` 交给 `get_next`；需要像 `croniter_range`（`croniter.py:1520-1527`）和 `match_range`（`:1471-1474`）那样做 `±1 微秒` 的边界调整，或用 `croniter_range(..., exclude_ends=False)`。预览 UI 应明确自己采用的是"严格后继"约定（croniter 原生约定）还是"含端点"约定。

DST/时区侧，`_add_tzinfo`（`:184-243`）与 `_calc` 的 DST 备选逻辑（`:809-851`）只影响算出的时间如何挂回 `now.tzinfo`；它们不写实例状态（递归调用传入的是局部 `expanded`/`nth` 副本）。

---

## 4. 组合分析：预览 × 起点更新 × 方向切换

以下数值均为本次实测（脚本 `/tmp/croniter-preview-lab/probe*.py`，源码树直连）。统一道具：表达式 `*/15 * * * *`，朴素锚点 `2026-01-01 10:00`，`ret_type=datetime`。

### 组合 A：纯预览，不换起点、不切方向 —— 唯一的"干净查询"

先正式派发 3 班建立生产游标：

```
正式 get_next ×3 → 10:15, 10:30, 10:45；cur = 2026-01-01 10:45
```

然后连续 3 次 `c.get_next(datetime, update_current=False)`：

```
preview ×3 = 11:00, 11:00, 11:00
预览后 cur 仍 = 2026-01-01 10:45；_is_prev=False；tzinfo=None
再正式 get_next ×3 = 11:00, 11:15, 11:30
```

与"从未预览"的基线链 `10:15…11:30` 从同一游标续跑的结果**逐元素一致**。预览值 `11:00` 就是正式序列的下一个 `s1`；因为游标没动，正式首班会再次得到 `11:00`——预览不消费班次，这正是"预览不推进"的预期行为。若服务把预览也写进派发台账，才会出现重复记账；查询结果本身不属于派发序列。

### 组合 B：预览方向切换（向前游标上 `get_prev(update_current=False)`）—— 游标干净，方向标志残留

同一实例（cur=10:45）调用 `c.get_prev(datetime, update_current=False)`：

```
preview = 2026-01-01 10:30
预览后 cur 仍 = 10:45；但 _is_prev 已被写成 True
```

之后分两条正式通道，行为分叉：

- **通道 B1：服务正式派发始终调用显式命名方法** `c.get_next()`（当前模式仍是向前）：

  ```
  c.get_next() ×3 = 11:00, 11:15, 11:30；调用后 _is_prev 回到 False
  ```

  命名方法在 `get_next` 内以 `is_prev=False` 显式传入，`_get_next` 的 `self._is_prev = is_prev`（`:437`）立即覆盖预览残留。**序列与无预览完全相同**——方向预览对正式序列零影响，代价仅是一个会被下一次显式调用覆盖的私有标志。

- **通道 B2：服务用迭代器协议驱动正式派发**（`next(c)`、`for d in c`、或 `c.iter()` 选出的生成器）：

  ```
  next(c) ×3 = 10:30, 10:15, 10:00；结束时 cur = 10:00，_is_prev=True
  ```

  迭代器走 `_get_next` 默认 `is_prev=None`，沿用被预览翻转的 `_is_prev`。此时正式序列真的变成了反方向链。这不是计算错误，而是**方向状态被查询调用改写后，无显式方向的派发通道继承了它**。在排程服务里，这属于必须消除的泄漏：要么正式通道一律用命名方法，要么预览在副本上做（见 §8）。

### 组合 C：切换起点预览（传 `start_time=A`）+ `update_current=False` —— seek 照样发生

生产游标在 10:45 时，用户在起点选择器里试 `A=2026-03-01 09:00`，调用：

```python
c.get_next(datetime, start_time=datetime(2026, 3, 1, 9, 0), update_current=False)
# → 2026-03-01 09:15
```

调用后实测状态：

```
cur = 2026-03-01 09:00:00        # 不是结果 09:15，而是候选锚点 A（set_current 的写入）
start_time = dst_start_time = 1772355600.0
_is_prev = False；tzinfo = None（A 是朴素时间）
```

即 `update_current=False` 只跳过了 ④ 号写入，① 号 seek 已经把生产游标从 `10:45` 搬到了候选锚点 `09:00`。此后若用户**取消**起点变更、服务在同一实例上继续旧游标：

```
c.get_next() ×2 = 2026-03-01 09:15, 09:30   # 旧游标 2026-01-01 10:45 已丢失
```

这是本主题下最危险的组合：**"我只是预览了一个新起点"在共享实例上等价于"把游标 seek 到了候选起点"**。反过来，若用户**确认**新起点，同一调用序列给出干净的提交闭环（实测）：

```python
pv = c.get_next(datetime, start_time=NEW, update_current=False)  # 09:15，cur 停在 09:00
c.get_next(datetime)                                             # 09:15 == pv
c.get_next(datetime)                                             # 09:30
```

预览值与提交后首个正式派发完全相等（相同 `(表达式, 锚点, 方向)` 输入下 `_calc` 确定性），UI 可直接把预览显示为"确认后的首班"，且不需要再额外推进一次。

时区交叉污染实测（组合 C 的变体）：

```
实例以 aware 起点 2026-01-01 10:00+08:00 构造 → tzinfo=UTC+08:00
用朴素起点 2026-03-01 09:00 预览 → 返回 09:15（朴素墙钟），tzinfo 被置为 None
用 UTC aware 起点 2026-03-01 09:00+00:00 预览 → 返回 09:15+00:00，tzinfo=UTC
```

`set_current` 无条件执行 `self.tzinfo = start_time.tzinfo`（`:396`），所以候选起点的时区会替换生产实例的时区解释；即使将来手动恢复了 `cur` 而漏恢复 `tzinfo`，同一时间戳也会按错误时区解释。状态恢复必须把 `(cur, tzinfo, _is_prev, start_time, dst_start_time)` 作为一个bundle 处理（§8 helper 已覆盖）。

### 组合 D：默认参数预览（`update_current=True`）—— 预览即推进

```
cur=10:45 时 c.get_next(datetime) → 11:00，且 cur 立即 = 11:00
随后 c.get_next() ×3 = 11:15, 11:30, 11:45
```

预览返回值本身就是游标前进后的位置；把它当"只看一眼"会让正式序列跳过 `11:00` 这一班（若预览同时入了台账则恰好一次，否则漏派）。**任何"预览"语义都必须显式 `update_current=False` 或在隔离对象上调用。**

### 组合 E：预览计算抛异常 —— 计算前的写入不回滚

用无解表达式 `0 0 31 2 *`（2 月没有 31 日，搜索到年份上限抛 `CroniterBadDateError`，`croniter.py:853-855`），并带 `start_time=2026-01-01 00:00`、`update_current=False` 预览：

```
预览抛 CroniterBadDateError: failed to find next date
异常后 cur = 2026-01-01 00:00:00（seek 已生效），_is_prev 已写为 False
```

`_get_next` 的顺序是"先 `set_current`/写方向，再 `_calc_next`"（`:434-444`），而结果回写在 calc 成功之后。因此**失败的预览不保证实例状态回到调用前**；带起点/方向参数的预览异常后，调用方要么走隔离对象，要么在 `except` 中恢复快照。

### 组合 F：`expand_from_start_time=True` —— 相位在构造时绑定，换起点必须重建实例

该标志让步进周期的相位取自构造起点（README "Support for start_time shifts"；实现见 `_expand` 的 re-basing，`:1188-1211` 与 `_get_low_from_current_date_number` `:1402-1426`）。实测：

```
croniter("*/15 * * * *", datetime(2026,1,1,10,7), expand_from_start_time=True).expanded[0]
→ [7, 22, 37, 52]
前向链：10:22 → 10:37 → 10:52
c.get_next(datetime, start_time=2026-03-01 09:00)
→ ValueError: start_time is not supported when using expand_from_start_time = True.   # :372-375 守卫
c.get_prev(datetime, start_time=2026-03-01 09:00, update_current=False)
→ 2026-03-01 08:52:00   # 无守卫：游标换成了 3 月锚点，展开相位仍是 1 月 10:07 的 [7,22,37,52]
```

`get_prev` 缺少与 `get_next` 对称的守卫（对比 `:371-378` 与 `:380-383`），所以在这种表达式上用 `get_prev(start_time=...)` 做"换起点预览"会静默产出**新游标 + 旧相位**的混合结果（对照默认模式同一锚点向后应为 `08:45`）。服务层不应依赖这一行为；对 `expand_from_start_time=True` 的草稿起点预览，唯一正确方式是用候选起点**新建实例**。

### 组合 G：隔离副本上的任意组合 —— 活实例零残留（推荐路径）

`copy.copy(live)` 得到浅拷贝（`croniter` 无 `__slots__`，`__dict__` 独立；`cur` 是不可变 float，`tzinfo` 引用与 schedule 结构共享但计算不回写，见 §1）。在副本上做最激进的组合——**新起点 + 反方向 + `update_current=False`**：

```
live 正式派发 3 班后 cur=2026-01-01 10:45
p = copy.copy(live)
p.get_prev(datetime, start_time=datetime(2026,6,1,12,0), update_current=False)
→ 2026-06-01 11:45
之后 live 的状态：cur=10:45、_is_prev=False、tzinfo=None（全部不变）
live.get_next() ×2 = 11:00, 11:15
```

把四类预览（同向刷新、换起点、切方向、换起点+切方向）与 6 次正式派发交错的完整服务模拟中，正式序列与无预览基线 **`MATCH: True`**（见 §9 记录）。

---

## 5. 责任划分总表：哪些只属于查询，哪些改变后续序列

| 类别 | 具体对象/动作 | 归属责任层 | 是否改变正式后续序列 |
|---|---|---|---|
| **查询产物** | 预览返回的时间戳/datetime、预览列表 | 请求-响应/UI 草稿 | 否（值本身是数据；不得写入派发游标或台账） |
| **纯读操作** | `get_current()`、`croniter.expand()`、`is_valid()`、`match()` 内部新建实例 | 查询层 | 否 |
| **隔离查询** | 一次性新 `croniter(...)` 上的 `get_next/get_prev`；`copy.copy/live` 副本上的预览 | 预览会话（对象随请求丢弃） | **对活序列否**（所有写入 confined 在隔离对象） |
| **同实例无起点同向预览** | `live.get_next(update_current=False)`（`_is_prev` 被重写为相同的 False） | 查询，但借用了活对象 | `cur` 不变 → 序列不变；标志写同值，无实际后果 |
| **同实例反向预览** | `live.get_prev(update_current=False)` | 查询 + 残留方向状态 | `cur` 不变；但 `_is_prev=True` 会改变迭代器通道的后续方向 |
| **带候选起点的预览** | 任何 `get_* (start_time=A, ...)`，含 `update_current=False` | 实为**起点 seek** | **是**：`cur=A`，可能连 `tzinfo/start_time*` 一起改；未恢复/未提交时正式序列从 A 继续 |
| **正式推进** | 默认 `get_next/get_prev`、`next(c)`、`for`、推进型 `all_*` | 派发器 | **是**：`cur=结果`，序列从该班之后继续 |
| **显式起点/游标更新** | `set_current(A)`、用新 `start_time`/`is_prev` 构造或重建实例 | 配置提交/派发器 | **是**：定义新序列的起点与方向 |
| **异常路径** | 预览 calc 抛错 | — | calc 前的 seek/方向写入已落地，无自动回滚 |
| **方向配置真相** | 服务当前模式（forward/backward） | **服务层配置**（不应只存于 `c._is_prev`） | 决定正式通道调用哪个命名方法 |

一句话：**返回值只属于查询；`cur` 只属于正式派发与显式提交；`_is_prev` 只是迭代协议的默认参数残留，不应被服务当作方向配置的真相源；候选起点/方向是 UI 草稿，提交前不得落在生产实例上。**

---

## 6. 兼容边界：一次预览后正式派发序列与变更前的关系

### 6.1 形式化

设预览前活实例状态 `S0=(C0, T, d0)`，服务正式通道在已提交方向 `d*` 下的基线序列为：

```
s1 = Calc(C0, d*)          # 严格沿 d* 越过 C0（§3 的 offset 约定）
s_{k+1} = Calc(s_k, d*)    # 正式调用后 cur = s_k
S = [s1, s2, ...]
```

一次预览 P 后实例残留 `S1=(C1, T1, d1)`，正式通道产出 `S'`。兼容（`S' = S`）的充要条件是：

1. `C1 = C0`：预览没有推进结果游标，也没有用 `start_time` 做 seek（或 seek 回了同一时间戳），且异常没有留下位移；
2. `T1 = T`：时区解释未被候选起点替换；
3. 正式通道显式指定方向（命名 `get_next()`/`get_prev()`，或每次调用显式传 `is_prev`），使 `d1` 不参与计算——命名方法本身会把 `d1` 覆盖为 `d*`。

三条同时满足时，预览是**纯查询**：`P = s1`（同向预览），`S'` 与 `S` 逐元素相同，预览不消费任何班次。这就是"预览之后正式派发仍从正确游标继续"的完整边界。

### 6.2 实测边界对照表（道具同 §4，活实例先正式派发 3 班到 `C0=10:45`）

| # | 一次预览 | 预览后 `cur` | 预览后 `_is_prev` | 正式通道 | 正式序列前 3 项 | 与变更前基线关系 |
|---|---|---|---|---|---|---|
| M1 | `get_next(update_current=False)` | `10:45`（不变） | False | 命名 `get_next` | `11:00, 11:15, 11:30` | **完全兼容**；P=`11:00`=`s1` |
| M2 | `get_prev(update_current=False)` → P=`10:30` | `10:45`（不变） | True→被正式调用覆写 | 命名 `get_next` | `11:00, 11:15, 11:30` | **完全兼容**（标志残留被显式方向覆盖） |
| M3 | 同 M2 | `10:45`（不变） | True | `next(c)` 迭代器 | `10:30, 10:15, 10:00` | **方向切换生效**：变成 C0 的反方向链；与旧前向链在游标 `10:45` 处分界 |
| M4 | `get_next(start_time=03-01 09:00, update_current=False)` → P=`03-01 09:15` | `03-01 09:00`（seek） | False | 命名 `get_next`（未恢复） | `03-01 09:15, 09:30, 09:45` | **序列整体换锚**；`P=S'_1`；与旧链无必然共同前缀 |
| M4′ | 同 M4，但预览在 `copy.copy(live)` 上 / 或快照恢复 | `10:45`（不变） | False | 命名 `get_next` | `11:00, 11:15, 11:30` | **完全兼容**（推荐路径） |
| P4 | `get_next()`（默认推进）→ P=`11:00` | `11:00`（=P） | False | 命名 `get_next` | `11:15, 11:30, 11:45` | 预览消费首班：`S' = S[1:]` |
| E8 | 无解表达式 + `start_time` 预览抛错 | 候选锚点 | 已写 | 任意 | 从残留状态继续 | 无回滚；需隔离/恢复 |

交错模拟（helper 快照恢复，4 类预览穿插 6 次正式派发）输出 `MATCH: True`：

```
emitted: [10:15, 10:30, 10:45, 11:00, 11:15, 11:30]
baseline: [10:15, 10:30, 10:45, 11:00, 11:15, 11:30]
live flag: False | cur: 2026-01-01 11:30:00
```

### 6.3 方向切换的兼容边界：游标是同一个点，但历史会被反向重走

这是"切换迭代方向"特有的边界，与预览是否推进无关。实测把前向链走到 tip（`cur=11:00`，即最后一个已派发班），随后**正式** `get_prev()` ×4：

```
前向已派发：10:15, 10:30, 10:45, 11:00（cur=11:00 = 最后派发班）
反向正式链：10:45, 10:30, 10:15, 10:00
```

边界性质：

- 分界点就是游标瞬间 `C0=11:00`；§3 的严格越界保证反向第一班是 `C0` 的严格前驱 `10:45`，**不会把 tip `11:00` 再发一次**；
- 但反向链会依次重走前向已经派发过的 `10:45/10:30/10:15`。croniter 的游标是**无方向的单一时间点**，不记录"这个点是沿哪个方向走到的"，所以在 tip 上反转方向必然重放近期历史。若服务的派发台账按时间点去重，反转后会出现重复班次记录；业务上通常应把"反向浏览/预览"与"反向正式派发（新的迭代会话）"分开，或为每个方向维护独立水位。
- 关键区分：**仅仅做 `get_prev(update_current=False)` 预览不会移动游标**（M2），所以"预览方向切换"本身不触发重走；只有用户提交方向切换、正式反向派发后才进入这条重放链。服务要保证的是：UI 的方向预览不要通过 M3 那种迭代器通道意外改变生产派发方向。

### 6.4 起点切换的兼容边界：新链从候选锚点开始，预览即首班

- 预览带 `start_time=A` 时，计算约定是严格后继（§3），所以 P 是"A 之后的第一个班"（A 本身是匹配时刻也不返回）。
- 提交路径（在同一实例上以 `A` 为游标继续、或用 `A` 重建实例）下，首个正式调用与预览输入相同，**`S'_1 = P` 实测恒等**（`preview 2026-03-01 09:15 == first formal 2026-03-01 09:15 -> True`）。因此起点切换的兼容边界是**锚点 A**：A 之后是一条确定性的新序列，预览是它的第一班；A 之前与旧生产序列的衔接由服务层的游标持久化决定，croniter 不提供跨锚点的连续性保证。
- 取消路径必须保证活实例回到 `C0`（副本/快照方案天然满足；同实例裸调用不满足，见 M4）。

### 6.5 一句话边界声明

> **一次"不推进预览"之后，正式派发序列与变更前完全兼容（逐元素相同）的边界，是预览调用不得在共享实例上留下任何游标/时区/方向残留，且正式通道显式携带已提交方向；越过这条边界的两种合法变化——用户提交了新起点（序列从 A 重新起算，预览等于新首班）或提交了新方向（序列从同一游标反向续走，会重放历史）——都是需求本身要求的序列变更，而非预览的副作用；而 `update_current=False` 但传 `start_time`、或反向预览后沿用迭代器通道，属于预览越界写入，必须用隔离求值或状态恢复消除。**

---

## 7. 对排程服务的状态责任约定

建议在服务层把三类状态显式分开，不要让 croniter 实例同时扮演"生产游标"和"UI 草稿计算器"：

1. **生产派发器（owner of `live`）**：持有长期 `croniter` 实例与持久化游标；只有正式派发调用（一律用命名 `live.get_next()` / `live.get_prev()`，方向取自服务层已提交模式）或用户显式提交的 `set_current`/重建实例才能改 `cur`。派发结果写台账、推进持久化水位。
2. **预览会话（draft）**：`(expr, candidate_anchor, direction, 表达式选项如 `expand_from_start_time`/时区)` 是请求级草稿；预览函数是纯查询，每次在隔离对象上求值，返回值给 UI，不写台账、不碰生产游标。需要"预览接下来 N 班"时，在隔离对象上用 `all_next(..., update_current=False)`/`all_prev(...)` 物化列表（或直接循环 `update_current=False`，它会幂等返回同一班，需自行用推进的副本/默认调用取序列——推荐在副本上用默认推进）。
3. **提交/取消协议**：用户确认草稿 → 用草稿配置新建正式实例（或对 `live` 调 `set_current(anchor)` 并在正式循环中使用对应命名方向）；此时预览值与首班恒等，可做"预览即首班"的无缝交接。用户取消 → 丢弃草稿；由于预览在隔离对象上，生产状态无需回滚。
4. **并发**：croniter 实例无锁，`cur` 的读改写不是线程安全的。多线程/协程服务中，正式派发按调度加锁；预览要么每次新建实例，要么在锁内 `copy.copy(live)` 后在副本上计算（`copy.copy` 本身应与正式推进互斥，或直接用持久化的游标时间戳构造新实例）。

### 反模式清单（均有上文实测对应）

- ❌ 在共享 `live` 上 `live.get_next(update_current=False, start_time=candidate)` 做起点预览，以为游标不动 → 实际 seek 到候选锚点（组合 C / M4）。
- ❌ 先 `live.get_prev(update_current=False)` 预览反向，再用 `next(live)`/`for d in live` 跑正式派发 → 方向被 sticky 标志翻转（组合 B2 / M3）。
- ❌ 把默认 `get_next()` 的返回当预览展示且不记派发 → 游标已推进，首班被消费（组合 D / P4）。
- ❌ 对 `expand_from_start_time=True` 的实例用 `get_prev(start_time=...)` 换起点预览 → 新游标配旧相位（组合 F / E7）。
- ❌ 预览抛异常后假设状态原样 → seek 与方向写入已落地（组合 E / E8）。
- ❌ 多线程共享同一 croniter 实例做预览与派发。

---

## 8. 可直接采用的预览实现（已实测通过）

### 方案 1（首选）：为每份草稿配置构造一次性实例 —— 起点/方向/表达式/相位/时区完全隔离

```python
from datetime import datetime
from croniter import croniter

def preview_draft(expr: str, anchor: datetime, *, direction: str = "next", **cron_kwargs):
    """请求级预览：对象随请求丢弃，生产实例零接触。

    对 expand_from_start_time=True 的草稿起点尤其必须用本方案：
    周期相位在构造期由 anchor 展开定型（croniter.py:354-360, 1188-1211），
    且 get_next(start_time=...) 在该标志下会直接 ValueError（:372-375）。
    """
    draft = croniter(expr, anchor, ret_type=datetime, **cron_kwargs)
    if direction == "next":
        return draft.get_next(datetime)          # 一次性对象，推进与否都无所谓
    return draft.get_prev(datetime)
```

实测：`preview_draft("*/15 * * * *", datetime(2026,3,1,9,0))` → `2026-03-01 09:15`；`direction="prev"` → `2026-03-01 08:45`；`anchor=2026-01-01 10:07, expand_from_start_time=True` → `2026-01-01 10:22`（相位 `[7,22,37,52]`）。

### 方案 2：复用活实例但在副本上预览 —— 适合高频、同表达式刷新"下一班"

```python
import copy
from datetime import datetime

def preview_on_copy(live: croniter, *, direction: str = "next", start_time=None):
    """在浅拷贝上预览。croniter 的计算只读取并复制调度结构
    （_calc_next 内 self.expanded[:] / nth.copy()，croniter.py:503-504），
    不回写 expanded/nth；cur 是不可变 float，副本上的写入不影响活实例。"""
    draft = copy.copy(live)
    fn = draft.get_next if direction == "next" else draft.get_prev
    return fn(datetime, start_time=start_time, update_current=False)
```

实测在副本上执行"新起点 `2026-06-01 12:00` + 反向"返回 `2026-06-01 11:45`，活实例 `cur=10:45 / _is_prev=False / tzinfo=None` 不变，随后正式链 `11:00, 11:15` 与基线一致。

### 方案 3：同实例快照/恢复 —— 无法接受拷贝时的兜底

```python
from datetime import datetime

def preview_with_restore(live: croniter, *, direction: str = "next", start_time=None):
    saved = (live.cur, live._is_prev, live.tzinfo, live.start_time, live.dst_start_time)
    try:
        fn = live.get_next if direction == "next" else live.get_prev
        return fn(datetime, start_time=start_time, update_current=False)
    finally:
        # 必须整 bundle 恢复：start_time 传入 naive/aware datetime 会改 tzinfo（:396）
        live.cur, live._is_prev, live.tzinfo, live.start_time, live.dst_start_time = saved
```

实测用该 helper 交错执行同向预览、新起点预览、反向预览、新起点+反向预览后，6 次正式派发序列与无预览基线完全相等（`MATCH: True`），且结束时 `_is_prev=False`、游标为最后派发班。

### 提交闭环

```python
# 用户在 UI 确认草稿（anchor=新起点, direction=已提交方向）
preview_value = preview_draft(expr, anchor, direction=direction, **opts)   # UI 已展示

# 提交：用同一配置重建正式实例（或 live.set_current(anchor) 后用对应命名方法）
live = croniter(expr, anchor, ret_type=datetime,
                is_prev=(direction == "prev"), **opts)
first_formal = live.get_prev(datetime) if direction == "prev" else live.get_next(datetime)
assert first_formal == preview_value   # 实测恒等：相同输入下 _calc 确定性
# 此后 live.cur 即首班，正式派发从正确游标继续；预览没有额外消耗任何班次
```

---

## 9. 验证记录与代码位置索引

**环境与测试**

- `Python 3.12.3`，仓库源码 `src/croniter`（版本 `7.0.1.dev0`），`python-dateutil 2.8.2`；探针均以 `python3 -I` 运行并通过 `sys.path.insert(0, "src")` 导入本仓库代码。
- `python3 -m pytest src/croniter/tests/ -q` → **267 passed**；游标相关子集（`-k "update_current or range or prev or next"`）→ **32 passed**。
- 关键既有契约：`test_get_next_update_current`（`src/croniter/tests/test_croniter.py:3308-3401`）锁定 `update_current=False` 下重复预览幂等、`get_current` 停在锚点；本报告的矩阵是对它在"显式起点 + 方向切换 + 迭代器通道"组合下的补充验证。

**实测产物（代表性输出）**

- 基线链 `*/15 * * * *` 自 `2026-01-01 10:00`：`10:15 → 10:30 → 10:45 → 11:00 → 11:15 → 11:30`。
- M1 纯预览（cur=10:45）：预览 `11:00` 幂等 3 次，cur 不变；正式续跑 `11:00, 11:15, 11:30`，与基线一致。
- M2/M3 反向预览 P=`10:30`：命名通道续跑 `11:00,11:15,11:30`（兼容）；`next(c)` 通道续跑 `10:30,10:15,10:00`（方向泄漏）。
- M4 新起点预览（A=`2026-03-01 09:00`）：P=`09:15`，但 `cur=09:00`；不恢复则正式链从 `09:15` 起；提交后首班 == P。
- M6 方向反转边界：前向 tip=`11:00` 后正式反向 → `10:45, 10:30, 10:15, 10:00`（严格不重发 tip，重走历史）。
- E5 时区：aware 实例被 naive 起点预览把 `tzinfo` 改为 `None`；UTC aware 起点把 `tzinfo` 改为 `UTC`。
- E7 相位绑定：`expand_from_start_time=True` + 起点 `10:07` → 分钟相位 `[7,22,37,52]`；`get_next(start_time=...)` 抛 `ValueError`，`get_prev(start_time=...)` 无守卫返回混合相位的 `2026-03-01 08:52`。
- E8 异常：`0 0 31 2 *` 预览抛 `CroniterBadDateError` 后，`cur` 停在传入锚点（写入不回滚）。
- 隔离方案：`copy.copy` 副本上"新起点+反向"预览 → `2026-06-01 11:45`，活实例状态与正式序列不受影响；快照 helper 交错模拟 `MATCH: True`；提交闭环 `preview == first formal → True`。

**关键代码位置**

| 职责 | 位置 |
|---|---|
| 构造与初始状态、表达式展开（含起点相位） | `src/croniter/croniter.py:299-362` |
| `get_next`（含 `expand_from_start_time` 守卫） | `src/croniter/croniter.py:371-378` |
| `get_prev`（无对称守卫） | `src/croniter/croniter.py:380-383` |
| `get_current` | `src/croniter/croniter.py:385-389` |
| `set_current`（tzinfo/cur/start_time 写入） | `src/croniter/croniter.py:391-402` |
| `_get_next`（三步写入 + 条件游标回写） | `src/croniter/croniter.py:431-450` |
| `all_next` / `all_prev` 生成器与方向钉写 | `src/croniter/croniter.py:456-491` |
| `iter` / `__iter__` / `__next__` 别名 | `src/croniter/croniter.py:493-499` |
| `_calc_next`（局部副本 + DOM/DOW 并集拆分） | `src/croniter/croniter.py:501-563` |
| `_calc` 方向 offset 与严格边界、主搜索循环、DST | `src/croniter/croniter.py:565-855` |
| 周期相位 re-basing | `src/croniter/croniter.py:1188-1211`、`1402-1426` |
| `croniter_range` 的 ±1µs 含端点约定与反向选择 | `src/croniter/croniter.py:1485-1561` |
| 游标不推进语义的既有测试 | `src/croniter/tests/test_croniter.py:3308-3401` |

## 最终回答

- **只属于查询的**：预览返回的时间值与预览列表、`get_current`/`expand` 等纯读、以及在一次性实例或副本上完成的全部计算——它们不改变生产序列。
- **会改变后续序列的**：默认推进式调用（`cur=结果`）、任何带 `start_time` 的调用对 `set_current` 的强制 seek（即使 `update_current=False`）、`set_current`/重建实例的显式提交、以及反向预览对 `_is_prev` 的残留翻转（仅在迭代器通道下兑现为方向变更）；异常路径下计算前写入同样不回滚。
- **兼容边界**：一次预览后正式派发序列与变更前逐元素兼容的条件是活实例 `(cur, tzinfo)` 无残留且正式通道显式指定方向；实测满足时预览值就是正式首班、序列不变。用户显式提交起点更新后，序列从新锚点重新起算且预览等于新首班；提交方向切换后序列从同一游标严格反向续走（不重发游标瞬间，但会重放已派发历史）。服务端应以"隔离对象预览 + 服务层持有提交方向 + 命名方法正式派发"的协议实现该需求，即可同时满足"切换起点/方向时可预览下一班"与"正式派发始终从正确游标继续"。
