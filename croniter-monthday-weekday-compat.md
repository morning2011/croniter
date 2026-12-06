# croniter 月日（day-of-month）与星期（day-of-week）兼容语义分析

> 分析对象：`src/croniter/croniter.py`（分支 task/226）
> 主题：传统 cron 中两个"日"字段同时受限时，并集/交集选择、通配符识别、下一次触发推进三者的相互约束，以及同一业务日被重复派发或被排除的边界。

---

## 1. 传统 cron 的语义基线

Vixie/ISC cron 的规则是：

- 月日（DOM）与星期（DOW）**至少一个为 `*`**（不受限）时，另一个字段单独生效；
- **两个都受限**时，命中条件取**并集（OR）**：只要日期满足任一字段即触发。

此外，Vixie cron 存在一个著名 bug（<https://crontab.guru/cron-bug.html>）：当任一字段**以 `*` 开头**（如 `*/2`）时，实现错误地把两个字段按**交集（AND）**处理。croniter 通过 `implement_cron_bug=True` 复现该行为，以便与线上 crontab 逐秒对齐。

croniter 的三个开关对应三种语义：

| 构造参数 | 语义 | 适用场景 |
|---|---|---|
| `day_or=True`（默认） | 两字段皆受限时取并集 | 兼容 Vixie cron 标准行为 |
| `day_or=False` | 两字段皆受限时取交集 | Quartz 式"且"语义，业务上"15 号且是周一" |
| `implement_cron_bug=True` | 任一字段以 `*` 开头时强制交集 | 逐点复现线上 crontab 的实际派发 |

## 2. 通配符识别：什么算"不受限"

并集/交集分支的判定完全依赖"字段是否为通配"，因此通配符识别是第一层约束。识别发生在 `_expand()`（`croniter.py:1012-1284`），有三条路径把字段归一为 `["*"]`：

1. **字面 `*`**：直接保留（`croniter.py:1284`）。
2. **`?` → `*`**：`?` 只允许出现在 DOM/DOW 字段，且不能与其他字符混用，展开时直接当作 `*`（`croniter.py:1022-1034`）。这意味着 Quartz 风格的 `0 0 ? * MON` 与 `0 0 * * MON` 在后续语义判定中完全等价。
3. **全集折叠（LEN_MEANS_ALL）**：若某字段展开后的取值个数等于该字段的全集大小（`LEN_MEANS_ALL = (60, 24, 31, 12, 7, 60, 130)`，`croniter.py:297`），例如 DOM 写 `1-31`、DOW 写 `0-6` 或 `*/1`，则折叠为 `["*"]`——**但有一个交叉条件**（`croniter.py:1275-1282`）：仅当**另一个日字段含有 `*`** 时才折叠，否则保留完整列表。

第 3 条的交叉条件直接决定了 `_calc_next` 走哪条分支：

```python
# croniter.py:507
if (expanded[DAY_FIELD][0] != "*" and expanded[DOW_FIELD][0] != "*") and self._day_or:
```

实测验证：

- `0 0 1-31 * *` → DOM 折叠为 `['*']`，单趟交集路径（等价每日）；
- `0 0 1-31 * mon` → DOM **不折叠**（因为 DOW 无 `*`），`1-31` 保留为 31 个值的列表，于是两字段"都受限"，进入并集双跑路径。语义上 `1-31` 与 `*` 等价，但折叠与否改变了代码路径，这正是"避免过度优化"注释（`croniter.py:1276`）的用意：折叠必须不改变 day_or 判定结果。

另需注意 `re_star = re.compile("[*]")`（`croniter.py:124`）只做**子串匹配**：`*/2`、`*/15` 都被视为"以星号开头"。它只服务于 cron bug 复现（见 §3.3），不影响常规通配判定。

## 3. 并集/交集的选择机制

### 3.1 并集（`day_or=True`，默认）

`_calc_next`（`croniter.py:501-563`）把一次求值拆成**两趟独立计算**：

- 第一趟：DOW 置 `*`，只按 DOM 求下一触发 `t1`；
- 第二趟：DOM 置 `*`，只按 DOW 求下一触发 `t2`；
- 前进方向取 `min(t1, t2)`，后退方向（`get_prev`）取 `max(t1, t2)`。

关键约束在 **clean split**（`croniter.py:531`）：

```python
clean_split = not nth_weekday_of_month and not self.nearest_weekday
```

`#`（第 N 个星期 X）和 `W`（最近工作日）这两种语义的载体**不在** DOM/DOW 字段里，而在 `nth_weekday_of_month` 与 `self.nearest_weekday` 两个旁路结构中。把字段置 `*` 并不能把它们从对应那一趟里摘除，所以：

- **clean split（无 `#` 无 `W`）**：某一趟抛出 `CroniterBadDateError`（如"2 月 31 日"永不满足）时，该侧被吞掉，仅由另一侧兜底；两侧都失败才向上抛出。这保证并集语义下"不可满足的一侧贡献空集，而不是判死整个表达式"。
- **非 clean split（含 `#` 或 `W`）**：任一趟失败都直接传播异常。因为此时每一趟内部仍是"字段 ∩ 旁路结构"的交集，吞掉失败会错误地把另一字段从调度中丢弃（`test_issue_k33` 固定的语义）。

实测：

```
0 0 31 2 mon   (day_or=True)  → 2024-02-05 Mon, 02-12 Mon, ...   # DOM 侧空集，DOW 侧兜底
0 0 31 2 1#1   (day_or=True)  → CroniterBadDateError             # 含 '#'，非 clean，异常传播
```

### 3.2 交集（`day_or=False`）

不进入 `_calc_next` 的双跑分支，直接单趟 `_calc`：在 `procs` 链（`croniter.py:776-784`）中 `proc_day_of_month` 与 `proc_day_of_week`（或 `proc_day_of_week_nth` / `proc_nearest_weekday`）**依次**对同一候选日期施加约束，任何一环推进了日期都会重置低位字段并重启循环，直到所有环节 `changed=False`。两个日字段因此天然是"且"的关系。

### 3.3 cron bug 复现（`implement_cron_bug=True`）

`croniter.py:511-518`：即使 `day_or=True`，只要**原始表达式文本**（`self.expressions`，未经折叠）中 DOM 或 DOW 匹配 `re_star`（含 `*/n`），就跳过并集双跑，落入单趟交集路径。判定用的是原始文本而非展开结果，因此 `*/2`（展开后不是 `*`）也会触发 bug 语义——这正是 Vixie 实现的真实行为。

实测：

```
0 0 */2 * mon  implement_cron_bug=True  → 01-15 Mon, 01-29 Mon, ...   # 交集：偶数日且周一
0 0 */2 * mon  默认                     → 01-03, 01-05, 01-07, 01-08 Mon, ...  # 并集
```

## 4. 下一次触发的推进机制及其与日字段语义的耦合

### 4.1 推进链

`_calc`（`croniter.py:565-855`）从 `now + 1 分钟`（或 `+1 秒`，秒级表达式）开始，按 `年→月→日→时→分→秒` 顺序执行 proc 链。日字段位置由表达式内容动态选择（`croniter.py:779-780`）：

- DOM 位置：`nearest_weekday` 非空时用 `proc_nearest_weekday`，否则 `proc_day_of_month`；
- DOW 位置：`nth_weekday_of_month` 非空时用 `proc_day_of_week_nth`，否则 `proc_day_of_week`。

任一 proc 返回 `changed=True` 即把时/分/秒重置到边界（前进时归零，后退时置 23:59:59）并**从头重启整条链**，保证高位字段变化后低位约束重新求值。搜索窗口受 `max_years_between_matches`（默认 50 年）限制，窗口内无解抛 `CroniterBadDateError`（`croniter.py:853-855`）——交集语义下"2 月 30 日且周一"正是通过该路径报错的。

### 4.2 月长环绕

`proc_day_of_month` 的 `range_val` 是**当月实际天数**（`_last_day_of_month`，`croniter.py:158-163`，含闰年 2 月 29 日）；后退方向用**上月**天数（`croniter.py:641-645`）。`_get_next_nearest_diff`（`croniter.py:858-879`）在当前周期内找不到候选时返回 `to_check[0] - x + range_val`，把差值环绕进下一个周期（下一个月）。由此产生两条边界规则：

- **短月跳过**：`31` 号在 30 天的月份里，`31 > range_val` 被 `continue` 跳过，差值环绕到下月 1 号之后重新匹配——即 `0 0 31 * *` 在 4 月整月不触发。并集语义下这是"该侧空集"，由 DOW 侧兜底；交集语义下则整月静默。
- **`l`（月末）**：`l` 在比较时被替换为 `range_val`（`croniter.py:867-870`），因此 `0 0 l * *` 在闰年 2 月命中 29 日、平年命中 28 日，随月长自适应。

### 4.3 旁路结构的推进

- `proc_day_of_week_nth`（`croniter.py:670-709`）：把 `nth_weekday_of_month` 中的 `*` 键先扩散到 0-6 每个星期，再取当月所有"第 N 个星期 X"候选日中最近的一个；当月无候选时整体跳到下月 1 日（前进）或上月末（后退）。
- `proc_nearest_weekday`（`croniter.py:711-735`）：`W` 只在**当月内**找最近工作日。实测边界：`1W` 遇 1 号是周六时取当月 3 号（周一），**不回退到上月末的周五**；`15W` 遇周六取 14 号（周五）、遇周日取 16 号（周一）。月末 `31W` 同理不向次月溢出。

### 4.4 时区与 DST

`_calc` 在无时区的"墙钟"上推进，命中后由 `_add_tzinfo`（`croniter.py:184-226`）还原时区：不存在的时间（春季拨快）逐分钟前跳到下一个存在的时刻；歧义时间（秋季回拨）按与前一触发点的先后关系选择 fold。若偏移发生变化，还会用另一 UTC 偏移重算一个候选并取更优者（`croniter.py:829-851`）。这意味着日字段语义先在地平面上决定"哪一天"，DST 只影响"当天哪一刻"，不会把触发挤到别的日期——但**可能把同一 wall-clock 触发在回拨日派发两次的风险被 `_is_successor` 检查抑制**（候选必须严格晚于上一触发点）。

## 5. 重复派发与被排除的边界

### 5.1 重复派发：被取 min/max 抑制

并集语义下，同一业务日**同时命中两个字段**时（如 `0 0 15 * mon` 遇到"15 号恰为周一"的 2024-01-15），两趟 `_calc` 返回同一时刻，`min(t1, t2)` 只保留一个，**不会重复派发**。实测序列 `01-08, 01-15, 01-22, 01-29` 中 01-15 只出现一次。

需要警惕的重复风险在两处，且均已由机制兜底：

1. **迭代器状态**：`get_next` 内部从 `cur + 1 分钟` 起算，同一时刻不会被连续返回；
2. **DST 回拨**：见 §4.4，`_is_successor` 保证严格递增。

但如果调用方**不用迭代器**而自行以"上次触发时刻"为 `start_time` 反复构造新 `croniter`，需保证传入的是触发时刻本身（库内 `+1 分钟` 偏移会跳过它），传错基准（如传入触发时刻前一天）会在并集语义下重新命中已派发过的日期——这属于调用侧约束，库内无法防御。

### 5.2 被排除的边界（同一业务日"应该"触发却不触发）

| 边界 | 条件 | 结果 | 机制 |
|---|---|---|---|
| 短月 31 日 | `day_or=False`，DOM 含 31，遇 30 天月份 | 该月整月排除 | 交集下无兜底侧 |
| 2 月 29/30/31 | `day_or=False`，DOM=29/30/31 且月份=2 | 平年/永远排除；50 年窗口内无解则 `CroniterBadDateError` | `_last_day_of_month` + 搜索窗口 |
| `strict=True` 校验 | DOM 最小值 > 所给月份最大可能天数（如 `0 0 31 2 *`） | 构造期直接 `CroniterBadCronError` | `croniter.py:1299-1332`，闰年按"可能存在"宽免 |
| cron bug 交集 | `implement_cron_bug=True` 且任一字段含 `*` 子串 | 用户预期并集、实际交集，部分业务日被静默排除 | `re_star` 子串匹配，`*/2` 也中招 |
| `#`/`W` 非 clean 拆分 | `day_or=True` 且表达式含 `#` 或 `W`，且一侧不可满足 | 整体 `CroniterBadDateError`，而非另一侧兜底 | `clean_split` 保护，宁可报错不可错排 |
| `W` 不跨月 | `1W` 遇周六 | 取当月 3 号，上月末周五**不被补发** | `proc_nearest_weekday` 当月内求解 |
| DOW 环绕 | `_get_next_nearest_diff` 以 7 为周期环绕 | 无排除，但注意 `7` 经 `LOWMAP` 归一为 `0`（周日），`0-7` 折叠为 `*` | `croniter.py:295` |

### 5.3 三者相互约束的总结

1. **通配识别决定语义分支**：全集折叠的交叉条件（§2 第 3 条）保证"写法上的全集"与"语义上的通配"在 day_or 判定中一致；`?` 归一为 `*` 让 Quartz 表达式无缝落入同一判定。
2. **语义分支决定推进拓扑**：并集拆成两趟独立 `_calc` 再取极值，交集共用一趟 proc 链；拆分的合法性由 clean split 约束，`#`/`W` 旁路结构的存在会禁止容错拆分。
3. **推进机制反过来定义"不可满足"**：月长环绕、`max_years_between_matches` 窗口和 `CroniterBadDateError` 共同界定了并集语义下"一侧空集"与"整体无解"的分界线，也界定了交集语义下业务日被排除的最终边界。

## 6. 业务接入建议

- 需要与传统 crontab 逐点对齐：保持 `day_or=True` 默认；若线上 crontab 含 `*/n` 形式的日字段且依赖 Vixie 实际行为，显式开 `implement_cron_bug=True` 并回归验证。
- 需要"每月 15 号且周一"类业务语义：显式 `day_or=False`，并对"短月 31 日""2 月 30 日"类表达式做好 `CroniterBadDateError` 的告警兜底——排除是静默发生的，只有完全无解时才抛错。
- 避免在同一表达式中混用 `#`/`W` 与受限的双日字段：非 clean split 下容错被禁用，排障成本高。
- 派发侧以迭代器（`get_next`/`iter_next`）为唯一推进方式，不要自行以历史触发点重建迭代器，以免破坏"严格后继"约束造成重复派发。
