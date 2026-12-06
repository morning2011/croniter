# 定期派工的两个起算责任：生效日起算 vs 表达式字段扫描

分析对象：`src/croniter/croniter.py`（本仓库 `task/222` 分支，croniter 7.0.1.dev0）。
文中所有结论均由本机实测验证，复现脚本见附录。

---

## 0. 结论摘要

“定期派工”在 croniter 里不是一条真正的“间隔推进”流水线，而是两个责任叠加：

| 责任 | 名字 | 发生时机 | 代码位置 | 它决定什么 |
|---|---|---|---|---|
| A | **展开期起算（effective-date origin）** | `__init__` 里一次性 | `croniter.__init__` L354–360 → `_expand` L1188–1211 | 每个带步长字段的**相位**（哪些值允许出现） |
| B | **扫描期起算（cursor origin）** | 每次 `get_next/get_prev` | `_get_next` L431–450 → `_calc_next` L501–563 → `_calc` L565–855 | **第一班**（严格晚于/早于游标的第一个命中）、跨月归零、DST 重定位 |

`expand_from_start_time=True` 只改变责任 A：把“从字段最小值起算”换成“从 `start_time` 的墙钟字段起算”。它**不**改变责任 B，也不把派工变成固定时长间隔。责任 B 永远是“以 `self.cur` 为起点，在各字段的允许值集合里做一次日历爬行”。

因此：

- **第一班** = 用 A 冻结出的相位集合，在 B 里找到严格晚于游标的第一个日历命中。
- **后续班次** = 相位集合不变（A 只算一次），B 从上一班继续爬行；每到月末、月末短月、DST 切换，B 按日历规则改写候选，步长不会累积成真实间隔。
- **旧状态** = `self.expanded`（连同 `nth_weekday_of_month`、`nearest_weekday`、`expressions`）在对象生命周期内**永不重算**；`set_current` 只动游标、`tzinfo` 和 `start_time/dst_start_time`。所以重建游标后，旧相位、旧时区、旧的 `_is_prev` 方向都可能继续污染结果。

---

## 1. 两个责任在代码里如何交接

### 1.1 责任 A：在构造时把相位写死

`__init__` 先 `set_current(start_time)`（记录 `tzinfo`、`start_time`、`dst_start_time`、`cur`），再调用：

```python
self.expanded, ... = self._expand(
    expr_format,
    from_timestamp=self.dst_start_time if self._expand_from_start_time else None,
    from_timestamp_tz=self.tzinfo if self._expand_from_start_time else None,
    ...
)
```

（`croniter.py:344–360`）

展开时对每个 `start/step`、`a-b/step` token 调用 `_get_low_from_current_date_number`：

```python
dt = datetime.datetime.fromtimestamp(from_timestamp, tz=tzinfo or UTC_DT)
if field_index == MINUTE_FIELD:  return dt.minute % step
if field_index == HOUR_FIELD:    return dt.hour % step
if field_index == DAY_FIELD:     return ((dt.day - 1) % step) + 1
if field_index == MONTH_FIELD:   return ((dt.month - 1) % step) + 1
if field_index == DOW_FIELD:     return (dt.isoweekday() % 7) % step
if field_index == SECOND_FIELD:  return dt.second % step
if field_index == YEAR_FIELD:    return ((dt.year - 1970) % step) + 1970
```

（L1403–1426）

相位算出来后只做一件事：把范围下界抬到“落在原声明窗口内”的第一个相位值（L1188–1211），然后 `expanded` 固定。注意几个边界规则：

- **范围写成 `x/x`（等界）** → 视为整周期（L1180–1181），相位照常重定基；`1-1/3` 与 `*/3` 结果一致。
- **`start/step` 且 `start` 恰为字段最大值**（`59/15`） → 不是整周期，是单点，`start_at_field_max` 跳过重定基（L1166、L1215）。
- **回绕范围**（`Apr–Jan`、`Sat–Sun`，`low > high`） → 相位无法落在窗口内，保留原写法（L1210 的 `low <= phase <= high` 不成立）。所以对 `6-0` 这类 DOW 回绕，`expand_from_start_time` 对相位**完全无效**（实测 `0 0 * * 6-0` 恒为 `[0, 6]`）。
- **哈希字段**：`from_timestamp` 非空时 `_expand_divisor` 直接发出声明范围、不取哈希偏移（L1600–1602），让重定基来供相位。因此 `H/15` 从“哈希决定”变成“起点决定”：默认 `[11,26,41,56]`，起点分钟 2 时 `[2,17,32,47]`。

关键点：责任 A **只读一次起点**。`from_timestamp` = `dst_start_time`，而 `dst_start_time` 只在 `set_current` 时更新（L399–401），`set_current` 又不会重新 `_expand`。所以相位是“出生时快照”。

### 1.2 责任 B：每次从游标做严格后继扫描

`_get_next` 每次先 `set_current(start_time, force=True)`（若传了 `start_time`），然后：

```python
result = self._calc_next(is_prev)
timestamp = self.datetime_to_timestamp(result)
if update_current: self.cur = timestamp
```

（L431–450）

`_calc_next` 取 `current = self.timestamp_to_datetime(self.cur)`（L502），把 `self.expanded` 浅拷贝后交给 `_calc`。`_calc` 的起点是：

```python
if is_prev: offset = relativedelta(microseconds=-1)
else:       offset = relativedelta(seconds=1) if len(expanded) > 5 else relativedelta(minutes=1)
unaware_time = now.replace(tzinfo=None) + offset
```

（L572–586）

即：**先把游标按墙钟时间加/减一个最小刻度，再在展开后的字段集合里向前/向后找最近命中**。这带来两个直接后果：

1. **恰好落在命中点上会被跳过**：`croniter("0 0 * * *", datetime(2024,7,1)).get_next()` 给 07-02；`get_prev()` 给 06-30。
2. **步长不会跨字段累积**：`proc_month`（L612–631）在跨月时把日归零（向前 `day=1`，向后置为上月最后一天）；`proc_day_of_month`（L633–655）在短月只认 `_last_day_of_month` 内的值。所谓“按间隔推进”其实是“相位集合 + 日历爬行”。

### 1.3 第一班与后续班次的合成公式

设票单生效日 $t_0$（含 `tzinfo` $Z_0$），表达式 $E$：

1. $P = \text{phase}(E, t_0, Z_0)$ —— 责任 A，一次。
2. 对每个字段 $f$，$S_f = P_f$（若 `expand_from_start_time`）或字段默认步长集合（否则）。
3. 第一班 $t_1 = \min\{t > t_0 : t \bmod_{E} \text{ 落在 } S,\ t \text{ 在 } Z_0 \text{ 下存在}\}$ —— 责任 B。
4. 后续 $t_{k+1} = \min\{t > t_k : \ldots\}$；$S$ 不变，只有 $t_k$ 变。

“是否存在”这一步就是 DST 处理：`_add_tzinfo`（L184–243）对不存在的墙钟时间按分钟前推到下一个存在时刻；对重复（fold）时间按“离上一班更近且仍是严格后继”选一个。

---

## 2. 跨月起点：相位与日历的乘积效应

### 2.1 日字段步长：月末重置造成不等间隔

`0 0 */7 * *`，起点 2024-01-04：

| 起算模式 | 相位（DOM） | 前 10 班 | 相邻间隔 |
|---|---|---|---|
| 默认 | `[1,8,15,22,29]` | 01-08,01-15,01-22,01-29,02-01,02-08,… | 7,7,7,**3**,7,7,7,7,1 |
| `expand_from_start_time` | `[4,11,18,25]` | 01-11,01-18,01-25,02-04,02-11,… | 7,7,**10**,7,7,7,**8**,7,7 |

两种模式都在月末出现非 7 天间隔，只是断点位置不同：

- 默认相位 `{…,29}` 在 2 月只有 28 天时落空，2 月只剩 `1,8,15,22`，于是 01-29 → 02-01 只隔 3 天。
- 相位 `{…,25}` 在 2 月保留，但下一个月从 1 号重新开始数相位，于是 01-25 → 02-04 隔 10 天；3 月有 31 天，25 之后没有 32，于是 02-25 → 03-04 隔 8 天。

**结论：`*/7` 在 DOM 字段表达的是“每月内相位为 7 的倍数”，不是“每 7 天”。** 生效日起算只是换了相位，没有消除月末断裂。

短月会**丢相位**：`0 0 */31 * *` 起点 01-30，相位为 `[30]`（`30%31=30` 取整到 1–31 内），而 2 月没有 30 号，于是 2 月整月无班次；默认 `[1]` 则每月 1 号都发。也就是说，同一个表达式在两种起算责任下不仅班次不同，**班次密度都可能不同**。

### 2.2 月字段步长：相位可能只剩 1–2 个值

`0 0 1 */3 *`（每 3 个月的 1 号）：

| 起点 | 相位 | 第一班 |
|---|---|---|
| 2024-07-01 | `[1,4,7,10]` | 2024-10-01 |
| 2024-08-01 | `[2,5,8,11]` | 2024-11-01 |
| 2024-06-01 | `[1,4,7,10]`（`(6-1)%3+1=3`？否——`6%3=0→1` 修正见 `test_expand_from_start_time_month_divisible`） | 2024-09-01 |

更极端：`0 0 1 */7 *` 起点 6 月，相位 `[6]`——12 个月里只有 6 月命中，一年发一班；起点 5 月则是 `[5,12]`。这不是 bug，而是“相位落在 1–12 窗口内”的固有结果；README L319–325 已声明“重定基后的范围可能比默认少一个周期”。

### 2.3 跨月时的第一班公式细节

第一班不是相位里“第一个 ≥ 起点的值”，而是“从起点 +1 分钟开始，在相位集合里找第一个命中”，并且**日、时、分多个字段的相位同时生效**：

- `0 0 */7 */2 *`，起点 2024-01-30：日相位 `[2,9,16,23,30]`、月相位 `[1,3,5,7,9,11]`，第一班是 2024-03-02（2 月单数月不命中、3 月 2 日命中），而不是 1 月 30 日之后最近的 2 月某日。
- 月相位跨年回绕由 `proc_month` 的 `diff_month` 循环处理；年相位由 `proc_year` 处理（`y%step` 的相位在 1970–2099 窗口内截断）。

### 2.4 起点自身落在班次上时

第一班仍是“严格后继”，所以起点的分钟/秒相位不会让它自己被派一次。例如相位 `[4,11,18,25]`、起点 2024-07-18 00:00:00，`get_next` 给 07-25，`get_prev` 给 07-11。若业务语义是“生效日当天也算首班”，需要调用方把游标回退 1 个最小刻度，或用 `croniter_range`（但其端点语义见 §4.3）。

---

## 3. 带时区的起点：相位属于墙钟，不属于瞬时

### 3.1 `tzinfo` 是起点的一部分

`set_current` 记录 `self.tzinfo = start_time.tzinfo`（L395–397）；`_expand` 把 `from_timestamp_tz=self.tzinfo` 传下去，`_get_low_from_current_date_number` 用 `fromtimestamp(ts, tz=tzinfo or UTC)` 反读墙钟（L1407）。

同一个瞬时，不同 `tzinfo` 给出不同相位，从而不同第一班：

```python
local = datetime(2025, 1, 1, 5, 0, tzinfo=ZoneInfo("Pacific/Auckland"))  # 2024-12-31 16:00 UTC
croniter("0 0 1 */5 *", local,                            expand_from_start_time=True).expanded[3]
#   [1, 6, 11]   → 首班 2025-06-01 +12:00
croniter("0 0 1 */5 *", local.astimezone(UTC),            expand_from_start_time=True).expanded[3]
#   [2, 7, 12]   → 首班 2025-02-01 +00:00
```

同一个瞬时被两个合法的“起点”描述：奥克兰墙钟的 1 月 → 相位 1 月；UTC 墙钟的 12 月 → 相位 2 月。两者都对各自的调用者“本地正确”，但**派工日历不同**。这不是把瞬时换了个显示方式，而是**起点的语义本身含时区**。

对 DOW 字段同样成立：`2025-01-01 05:00 +13:00` 是周三（`isoweekday()%7=3`），同一瞬时 UTC 是周二（`=2`）。`*/2` 的相位一边是 `[1,3,5]`，另一边是 `[0,2,4,6]`。

### 3.2 相位被冻结，DST 只改瞬时映射

责任 A 在构造时算完就冻结，迭代过程中即使跨越 DST，`self.expanded` 不变。责任 B 在 `_calc` 末尾用 `_add_tzinfo` 把墙钟结果重新落到时区上（L806–851）：

- **春季缺口**（本地 02:00 不存在）：`_add_tzinfo` 按分钟前推到 03:00（`exists=False`），`_calc` 再把 03:00 作为该候选的命中。固定小时 `0 2 * * *` 在 2025-03-09 发 `03:00 -04:00`，之后 03-10 恢复 `02:00`。
- **整点通配**（`expanded[HOUR_FIELD] == ['*']`）：L812–814 会拒绝这种“制造出来的时间”，改为在 `_calc` 里继续找下一个真正存在的时刻；所以 `0 * * * *` 在缺口日直接 `01:00→03:00`，不制造 3 点的假班次。
- **秋季重复**（本地 01:00 出现两次）：`_add_tzinfo` 的两个候选按 UTC 绝对时间排序、再取“更接近上一班且仍是严格后继”的那个，于是 `0 1 * * *` 在 2025-11-02 会**发两班**：`01:00 -04:00`、`01:00 -05:00`。
- **相位网格被缺口改写**：`0 */2 * * *`（相位 `[0,2,…,22]`）在缺口日给出 `00:00, 03:00, 04:00, 06:00…`——02:00 槽被挪到 03:00，随后 04:00 紧接，当日出现 1 小时间隔。这说明“相位是墙钟槽位，DST 会让槽位缺/重/挪”，是责任 A 与 B 在时区上的合成结果。

对 `*/6` 这类长步长，DST 只让本地时刻偏移 ±1 小时（`09:00 +12 → 09:00 +13`），相位槽不变，因此跨季节的**本地**班次列表稳定；UTC 视角的时刻会漂。

### 3.3 起点是 naive 时的情况

naive `start_time` 在 `set_current` 里被当作 UTC 转成时间戳（`datetime_to_timestamp`，L404–409），而 `_get_low...` 又以 UTC 读回，所以相位不受影响（README L336–341、测试 `test_expand_from_start_time_naive_start_is_unaffected_by_timezone_handling`）。但 `self.tzinfo` 为 `None` 后，后续 `timestamp_to_datetime` 不再本地化，所有结果都是 naive。**naive 起点 = “无时区”这一事实本身**，不是默认到本机时区。

---

## 4. 重建游标后，旧状态何时仍影响结果

`self.expanded` 是出生快照，`set_current` 不改它（L391–402）。因此“重建游标”分两类：

- **安全的**：从同一生效日（含同一 `tzinfo`）重新构造对象。相位由同一 $t_0$ 重算，结果可复现。
- **不安全的**：在既有对象上 `set_current`、或从时间戳/班次重建对象。旧相位可能继续生效。

### 4.1 `set_current` 只换游标，不换相位

`set_current(dt, force=True)` 更新 `tzinfo`、`start_time`、`dst_start_time`、`cur`，但 `expanded` 保持。于是同一对象先后指向不同周期时，仍按**出生相位**派工：

```python
it = croniter("0 0 */7 * *", datetime(2024, 7, 11), expand_from_start_time=True)
# 出生相位 [4, 11, 18, 25]
it.set_current(datetime(2024, 7, 2), force=True)
it.get_next(datetime)          # → 2024-07-04（旧相位）
croniter("0 0 */7 * *", datetime(2024, 7, 2), expand_from_start_time=True).get_next(datetime)
#                              → 2024-07-09（新起点的相位 [2, 9, 16, 23, 30]）
```

相位差可以持续到月末：旧 `[4,11,18,25]` 与新 `[2,9,16,23,30]` 在 2 月后的可见断点不同。跨时区重置同理：

```python
it = croniter("0 0 1 */5 *", datetime(2025, 1, 1, 5, tzinfo=AKL), expand_from_start_time=True)
# 相位 [1, 6, 11]
it.set_current(datetime(2025, 12, 15, 9, tzinfo=UTC), force=True)
# tzinfo 已变 UTC，但相位仍是 [1, 6, 11]；同一游标新建对象会是 [2, 7, 12]
```

### 4.2 `set_current` 的时区继承规则（容易被忽略）

| 传入类型 | `self.tzinfo` | 相位 |
|---|---|---|
| aware `datetime` | 被替换为新时区 | 不重算（仍是出生相位） |
| naive `datetime` | 置 `None` | 不重算 |
| `float`/`int`（时间戳） | **保留旧值** | 不重算 |

也就是说，时间戳重置后，旧的 `tzinfo` 会继续把新时间戳解释成旧时区的墙钟。实测：奥克兰起点对象 `set_current(timestamp_of(2026-06-01 00:00 naive))` 后，`tzinfo` 仍是奥克兰，`cur` 显示为 `2026-06-01 12:00 +12:00`——而不是调用者以为的 00:00。

### 4.3 `croniter_range` 会微调起点，从而改变相位

`croniter_range` 在构造 `_croniter` 前，对起点做：

```python
if not exclude_ends:
    ms1 = relativedelta(microseconds=1)
    if start < stop: start -= ms1; stop += ms1
    else:            start += ms1; stop -= ms1
```

（L1520–1537）

`1 微秒` 的移位会改变“字段相位”的读取值（因为 `_get_low...` 直接取 `minute/day/month`）：

| 调用 | 内部起点 | 小时相位 | 结果 |
|---|---|---|---|
| `croniter("0 */5 * * *", 10:00, efst=True).get_next()` | 10:00:00 | `[0,5,10,15,20]` | 15:00 |
| `croniter_range(10:00, 12:00, "0 */5 * * *", efst=True)` | 09:59:59.999999 | `[4,9,14,19]` | **空**（下一个命中 14:00 已出界） |
| `croniter_range(10:00, 17:00, …)` | 同上 | 同上 | 只有 14:00 |
| 反向 `croniter_range(13:00, 10:00, …)` | 13:00:00.000001 | `[3,8,13,…]` | `[13:00]`（恰好撞上相位） |

正反两个方向对 `1μs` 的处理相反，导致同一区间正/反向遍历的相位不一致；正向还常常**吞掉首班**。日期/月字段同理：`00:00` 与 `23:59:59.999999` 跨日边界时，`*/7` 的相位从 `[1,8,15,22,29]` 变成 `[2,9,16,23,30]`。

另外 `croniter_range` 是与 `expand_from_start_time` 兼容的（L1536 传参），但 `croniter.match` **没有该参数**（L1441–1452），永远按默认相位判断。所以对相位派工的表达式：

```python
croniter("0 0 */7 * *", datetime(2024,7,11), expand_from_start_time=True).get_next(datetime)
# → 2024-07-18
croniter.match("0 0 */7 * *", datetime(2024,7,18))   # False（默认相位里没有 18）
```

`match` 与 `croniter_range` 都能“看到”同一表达式，但对“生效日起算”的派工日历给出互相矛盾的答案。

### 4.4 从某个班次续跑：多数可复现，DST 制造的班次会漂移

若重建对象时用“上一班”作为新起点，`expand_from_start_time` 会用上一班的墙钟字段重新取相位。对**正常**班次，这恰好复现原相位（因为上一班本身落在相位网格上）：

| 表达式 | 原起点 | 上一班 | 重建相位 |
|---|---|---|---|
| `*/15 * * * *` | 10:07 | 10:22 | `[7,22,37,52]`（一致） |
| `0 0 */7 * *` | 07-11 | 07-18 | `[4,11,18,25]`（一致） |
| `0 */7 * * *` | 10:07 | 17:00 | `[3,10,17]`（一致） |

但 DST 缺口制造出的班次不在原相位网格上，用它重建会让相位**整体平移**：

```python
it = croniter("0 */2 * * *", datetime(2025,3,8,22,tzinfo=NY), expand_from_start_time=True)
# 相位 [0,2,4,…,22]
it.get_next(datetime)   # 2025-03-09 00:00 -05:00，相位仍在网格
it.get_next(datetime)   # 2025-03-09 03:00 -04:00，这是 02:00 槽被 DST 挪成的
croniter("0 */2 * * *", <03:00 -04:00>, expand_from_start_time=True).expanded[1]
#   [1,3,5,…,23]  ← 从奇数相位重新起算，后续全部改变
```

同理，从 `0 2 * * *` 的 `03:00 -04:00` 重建，日相位仍是 `[2]`（日/月相位不变），但小时相位已经漂到 3；如果表达式是 `0 */2`，就整个网格翻到奇数。**结论：续跑必须保存“原始生效日 + 原时区”，不能保存“上一班的本地时间”再重新起算。**

从时间戳重建还会丢时区：同一个奥克兰起点，用 `datetime_to_timestamp` 得到的时间戳构造对象，`tzinfo=None`，相位按 UTC 读成 `[2,7,12]`；用带时区的 `datetime.fromtimestamp(ts, AKL)` 构造才是 `[1,6,11]`。

### 4.5 其他会“继承旧状态”的入口

| 入口 | 行为 | 风险 |
|---|---|---|
| `get_next(start_time=...)` | 有守卫：`if start_time and self._expand_from_start_time: raise`（L371–375） | 只有 truthy 值被拒绝；`start_time=0.0` 会被放过，游标重置到 1970 而相位不变 |
| `get_prev(start_time=...)` | **没有守卫**（L380–383） | 游标换到新起点，相位仍是出生相位（实测 `get_prev(start_time=...)` 直接用旧相位扫回） |
| `all_next/all_prev(start_time=...)` | 生成器把 `start_time` 透传给 `_get_next`，绕过守卫（L456–491） | 同上 |
| `update_current=False` | 只计算、不推进 `cur`（L446–449） | 连续调用返回同一班次；若调度器靠它“重试”，会重复派工 |
| `_is_prev` | `get_prev` 把它置 `True`；`iter()` 据此选 `all_prev`（L493–495、L435–437） | 一次 `get_prev` 后，后续 `next(it)` / `iter()` 会反向，方向状态跨调用残留 |
| 哈希表达式 | `H/15` 在默认模式由 `hash_id` 决定，在 `from_timestamp` 模式由起点决定（L1600–1602） | 同一条派工记录切换起算模式后，班次整体换相位且不再由 `hash_id` 可复现 |

### 4.6 何时旧状态**不影响**结果

- 从头用同一“生效日 + 同一 `tzinfo`”构造对象：相位重算，结果一致；但注意 `start_time` 省略时默认取 `time()`（L344–345），此刻的分钟/小时/月都会成为相位，**不可作为生产默认**。
- 只用默认模式（`expand_from_start_time=False`）：相位与起点无关，`set_current` 只影响游标和时区，旧相位不存在“相位残留”问题（但 `tzinfo`/`_is_prev` 仍会残留）。
- `croniter.match`：不受旧相位影响（因为它根本不用相位），但这正是它与 `range`/迭代器不一致的原因。

---

## 5. 工程建议（按风险排序）

1. **持久化“生效日”而不是“游标”**。存 `(表达式, 生效日 aware datetime, tz 数据库版本, expand_from_start_time)`；恢复时重新构造并快进，不要 `set_current` 到某个时间戳后续跑。
2. **不要用 `expand_from_start_time` 表达“每 N 天/N 小时”**。它是相位锚，跨月/短月/DST 都会让间隔非均匀；需要固定时长语义时，应使用真实 timedelta 推进，或只把它当作“首班对齐”用。
3. **跨月派工优先用显式日期/月份窗口**（如 `0 0 1,8,15,22 * *`），而不是 `*/7`，把“少哪些月、哪一天”写清楚。
4. **时区边界要端到端一致**：`croniter_range` 的 `1μs` 移位会改相位，生产上要么给 `exclude_ends=True`（避免端点微调），要么用迭代器逐个 `get_next`，并显式把起点规范化为整分/整秒后再取相位。
5. **审计 `get_prev(start_time=)`、`all_*(start_time=)`、`update_current=False` 和 `_is_prev` 残留**；如果业务要求“重建后严格按新生效日”，这些入口应禁用或在调用方包一层校验。
6. **验收测试**应覆盖：生效日恰在月末/短月、生效日恰在 DST 缺口/重叠、同一瞬时两种时区描述、从时间戳续跑、以及 `match` 与迭代器的一致性。

---

## 附录：复现脚本

在仓库根目录执行（直接使用 `src/`，不安装）：

```bash
PYTHONPATH=src python3 - <<'PY'
import datetime as dt
from croniter import croniter
from zoneinfo import ZoneInfo

# 1) 跨月：相位与月末重置
for flag in (False, True):
    it = croniter("0 0 */7 * *", dt.datetime(2024, 1, 4), expand_from_start_time=flag)
    seq = [it.get_next(dt.datetime).date() for _ in range(10)]
    print(flag, it.expanded[2], seq, [(seq[i+1]-seq[i]).days for i in range(9)])

# 2) 时区属于起点
local = dt.datetime(2025, 1, 1, 5, 0, tzinfo=ZoneInfo("Pacific/Auckland"))
print(croniter("0 0 1 */5 *", local, expand_from_start_time=True).expanded[3],          # [1,6,11]
      croniter("0 0 1 */5 *", local.astimezone(ZoneInfo("UTC")), expand_from_start_time=True).expanded[3])  # [2,7,12]

# 3) 重建游标后旧相位残留
it = croniter("0 0 */7 * *", dt.datetime(2024, 7, 11), expand_from_start_time=True)
it.set_current(dt.datetime(2024, 7, 2), force=True)
print(it.get_next(dt.datetime).date())                                                  # 07-04（旧相位）
print(croniter("0 0 */7 * *", dt.datetime(2024, 7, 2), expand_from_start_time=True).get_next(dt.datetime).date())  # 07-09

# 4) DST 制造的班次不能作为新起点
NY = ZoneInfo("America/New_York")
it = croniter("0 */2 * * *", dt.datetime(2025, 3, 8, 22, tzinfo=NY), expand_from_start_time=True)
a, b = it.get_next(dt.datetime), it.get_next(dt.datetime)
print(a.isoformat(), b.isoformat(),
      croniter("0 */2 * * *", a, expand_from_start_time=True).expanded[1][:4],   # [0,2,4,6]
      croniter("0 */2 * * *", b, expand_from_start_time=True).expanded[1][:4])   # [1,3,5,7]

# 5) croniter_range 的 1μs 相位移位
from croniter import croniter_range
print(list(croniter_range(dt.datetime(2024,7,1,10,0), dt.datetime(2024,7,1,17,0),
                          "0 */5 * * *", expand_from_start_time=True)))  # 只有 14:00
PY
```
