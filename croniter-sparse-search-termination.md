# croniter 稀疏日期搜索的终止判定：真正无解、达到边界、仍可继续

> 分析对象：`src/croniter/croniter.py`（当前 `task/218` 分支）
> 核心问题：一个排程表达式可能在很长时间内没有命中日期，croniter 如何区分
> 「真正无解」「达到搜索边界」「仍可继续」三种情况？

## 结论速览

croniter 的 `_calc()` 里只有 **两个相互独立的出口触发器**，外加一个库本身
并未主动防御的 `datetime` 物理边界：

| 情形 | 触发机制 | 代码位置 | 与 `max_years_between_matches` 的关系 |
|---|---|---|---|
| **真正无解**（仅 7 字段、显式年份列表可判定） | `proc_year` 收到 `nearest_diff(..., range_val=None)` 返回的 `None`，置 `stop=True` 立即跳出 | `_calc()` 主循环 + `_get_next/prev_nearest_diff` | **无关**，第 1 轮循环即终止，窗口设多大都一样 |
| **达到边界**（窗口耗尽） | `while abs(year - current_year) <= self._max_years_between_matches` 条件变假，循环正常退出后统一抛 `CroniterBadDateError` | `_calc()` 末尾 | 完全由该参数决定（默认 50 年，闭区间） |
| **仍可继续** | 某个字段处理器返回 `(True, 新时间)`，主循环 `continue` 重走全部处理器 | 主循环内 `next` 分支 | 只要年份差还在窗口内就继续，单次调用可跨越数十年 |
| （附）**datetime 物理边界** | 年份越过 1..9999，`dateutil` 抛 `OverflowError`/`ValueError`，**不被 croniter 捕获** | 仅无年份字段的表达式、反复迭代时可达 | 与窗口参数无关 |

关键洞察：**对于没有显式年份字段的表达式（5/6 字段），croniter 在结构上
无法区分「真正无解」与「稀疏但窗口内没找到」**。像 `0 0 31 2 *`（2 月 31 日，
永远不可能）这样的表达式，与「下一个匹配在 5 年后」的合法稀疏表达式走的是
同一条窗口耗尽路径，抛出完全相同的 `CroniterBadDateError`。只有显式年份
字段能提供数学上确定的「无解」信号。

---

## 1. 搜索主循环：三个状态的编码方式

核心代码在 `croniter.py:786-855`。每个字段处理器（`proc_year`、`proc_month`、
`proc_day_of_month` 等，见 `croniter.py:591-784`）返回二元组
`(changed, unaware_time)`，其中 `changed` 有三种取值，恰好编码三种状态：

```python
while abs(year - current_year) <= self._max_years_between_matches:   # 边界守卫
    next = False
    stop = False
    for proc in procs:
        (changed, unaware_time) = proc(unaware_time)
        if changed is None:      # 状态 A：确定性无解
            stop = True
            break
        if changed:              # 状态 B：本字段做了跳转，仍可继续
            month, year = unaware_time.month, unaware_time.year
            next = True
            break
    if stop:
        break                    # -> 跳出后落到统一的 raise（见第 2 节）
    if next:
        continue                 # -> 仍可继续：从 proc_year 重新级联
    # changed 全为 False：所有字段都已匹配， unaware_time 即答案
    ...
    return unaware_time          # 状态 C：成功返回
# 循环条件变假 -> 同样落到统一的 raise
if is_prev:
    raise CroniterBadDateError("failed to find prev date")
raise CroniterBadDateError("failed to find next date")
```

- **`changed is None`（确定性终止）**：目前只有 `proc_year` 会产生
  （`croniter.py:591-610`），且仅当表达式是 7 字段、年份字段不是 `*` 时。
- **`changed is True`（继续搜索）**：处理器找到了同字段内更靠近目标的合法
  值，把时钟拨到该值并重置更细粒度字段（例如月份跳到 7 月时把日/时/分/秒
  归零），然后 `break` 出处理器链、`continue` 重跑整条链。这就是「跳过
  不命中的月份/日期/小时」的推进机制。
- **`changed is False`（命中）**：链上所有处理器都未改动时间，说明年、月、日、
  时、分、秒全部满足表达式，该时间就是答案（带时区时还要再过 DST 校验，
  `croniter.py:810-851`）。

## 2. 「真正无解」如何被确定：`range_val=None` 的年份专用通道

其它字段都在有限环上取值（月 12、日 28-31、时 24、分 60……），找不到更近的
值时**回绕**到字段起点并让上层字段进位（例如当前月没有匹配日，就进下个月
再试）。因此月/日/时/分/秒层面不存在「永远没有」，只有「今年没有，明年再试」。

年份是唯一没有环的字段。`_get_next_nearest_diff`
（`croniter.py:857-879`）和 `_get_prev_nearest_diff`
（`croniter.py:881-915`）对此有专门约定：

```python
# range_val 为 None 表示「无环」，目前只用于年份字段
if range_val is None:
    return None      # 显式年份列表中，目标方向上再无任何候选年份
```

`proc_year` 以 `None` 作为 `range_val` 调用该方法（`croniter.py:597`），
拿到 `None` 后原样返回 `(None, d)`（`croniter.py:598-599`），主循环据此
置 `stop=True`。这是**不依赖窗口大小的确定性判定**：

```text
表达式 "* * * * * * 2020"，起点 2030 年（向后找）
  -> 年份列表 [2020] 中没有 >= 2030 的元素，且无环可回绕
  -> nearest_diff 返回 None -> 第 1 轮循环即 stop
无论 max_years_between_matches=1 还是 5000，都在 0.1ms 内抛错（实测一致）
```

注意该通道的前提是 7 字段表达式中**显式枚举了年份且不含 `*`**
（`croniter.py:592-595` 先检查 `"*" in expanded[YEAR_FIELD]`）。
年份的可解析范围固定为 1970-2099（`RANGES`，`croniter.py:279`；
README 第 282 行亦有说明）。实测把 `2090-2099` 的匹配全部耗尽后，最后一个
命中是 `2099-01-01 00:00:59`，下一次调用立即得到
`CroniterBadDateError('failed to find next date')`；反向在 1970 地板处
同理（`'failed to find prev date'`）。

## 3. 「达到边界」：窗口耗尽是兜底，而非无解证明

### 3.1 窗口语义

- 参数 `max_years_between_matches` 在构造时校验：必须是 `int >= 1` 或
  `None`；`bool`、浮点、字符串、0、负数均被拒绝（`croniter.py:324-342`，
  对应测试 `test_max_years_between_matches_validation`）。
- 传 `None` 时默认取 **50**（v0.3.35 之前是 1 年；见 README「Gaps between
  date matches」一节与 CHANGELOG）。
- 守卫条件是**闭区间**：`abs(year - current_year) <= N`，即年份差恰好等于
  N 的候选仍然可达，差 N+1 才被拒。实测起点 2020、目标年份 2022（差 2）、
  N=2 时成功；目标 2023（差 3）时抛错。
- 锚点 `current_year` 是**本次 `_calc()` 调用开始时**的年份。每次
  `get_next/get_prev` 都是一次独立的搜索，窗口随当前位置滑动，因此反复
  迭代可以走出任意远（见第 5 节）。

### 3.2 为什么窗口耗尽无法证明无解

5/6 字段表达式没有年份字段，`proc_year` 直接返回 `(False, d)`
（`croniter.py:610`），`None` 通道永远不会触发。所有「不存在的日期」只能
靠年复一年的回绕来穷尽：

- `0 0 31 2 *`（2 月 31 日）：每个 2 月都由 `proc_day_of_month` 推到 3 月，
  再由月份/年份处理器滚到下一年，永远凑不齐全部字段，最终窗口耗尽抛错。
- 实测耗时随窗口线性增长（同一表达式，N=1 约 0.06ms，N=10 约 0.18ms，
  N=50 约 0.70ms），说明它是**被预算叫停的穷举，不是被判定叫停的**。
- 对照合法稀疏表达式 `0 13 8 1,4,7,10 wed`（1/4/7/10 月的 8 号且是周三，
  13:00），起点 2020-09-24：N≤4 时抛与上面完全相同的
  `CroniterBadDateError`，而 N=5 时成功返回 `2025-01-08 13:00:00`
  （测试 `test_issue145_getnext` 固化了这一行为）。

**两者从异常类型和消息上无法区分。** 调用方看到 `CroniterBadDateError`
时，无法据此判断表达式是永不可满足，还是下一个命中只是超出了预算窗口。

### 3.3 OR 语义下的部分无解

当 DOM（日）与 DOW（周几）都被限制且 `day_or=True` 时，`_calc_next()`
（`croniter.py:507-561`）会把表达式拆成两半分别调用 `_calc()`：

- 一半无解（如 2 月 31 日）只让该半返回 `None`，另一半仍可命中——OR 语义
  下不可满足的一侧「不贡献日期」而不是否决整个表达式（测试
  `test_weekday_day_or_with_impossible_day_of_month_*`）。
- 只有**两半都失败**时，`_calc_next` 才主动抛
  `CroniterBadDateError`（`croniter.py:551-555`）。
- 若表达式含 `#`（第 N 个周几，由 `nth_weekday_of_month` 承载）或 `W`
  （最近工作日，由 `nearest_weekday` 承载），拆分不再是干净操作，失败会
  直接向上传播而不是被吞掉（`clean_split` 判定，`croniter.py:531-548`；
  测试 `test_nth_weekday_with_restricted_day_of_month_still_raises` 等）。

## 4. 「仍可继续」：级联跳转与单次调用内的多年跨越

处理器按 `年 → 月 → 日(或 W/第N周) → 周几 → 时 → 分 → 秒` 的顺序级联
（`procs` 列表，`croniter.py:776-784`）。任一处理器发生跳转就重头再跑，
因此一次 `get_next()` 内部可以经历任意多轮「年/月进位」，只要累计年份差
不超过窗口。实测 `0 4 1 1 fri`（1 月 1 日且周五，day_or=False）从 2000 年
起连续取 4 个命中：`2010、2016、2021、2027`，每次调用内部都跨越了 5-10
年的空窗，对外仍是一次正常返回。README 的例子用 `max_years_between_matches=15`
覆盖该表达式（2010→2016→2021→2027→2038）。

每个跳转都把更细粒度字段重置为边界值（向后归 0、向前归 59），保证不会漏解：
例如 `proc_month` 跳到目标月份时把日重置为 1 号 00:00:00（向前）或该月最后
一天 23:59:59（向后），见 `croniter.py:621-630`。

## 5. 边界之外还有边界：datetime 的 1..9999 物理地板/天花板

`max_years_between_matches` 限制的是**单次调用**的搜索跨度，不是迭代器的
总活动范围。反复调用 `get_next/get_prev` 时，窗口以当前年份为新锚点滑动，
因此无年份字段的表达式可以走到 `RANGES` 中 1970/2099 之外——那对边界只
约束显式年份字段的**解析**，不约束 5/6 字段表达式的搜索：

- 实测 `0 0 1 1 *` 从 2090 年向前迭代可返回 2091 年及以后；从公元 30 年
  向后迭代可一路走到公元 1 年。
- 当年份需要越过 1（向前）或 9999（向后）时，`relativedelta` 在
  `_calc()` 入口构造 `unaware_time`（`croniter.py:582`）处直接抛出
  内置异常：向后是 `OverflowError: date value out of range`，向前是
  `ValueError: year 10000 is out of range`。
- 这两个异常**不是 `CroniterBadDateError`，croniter 不捕获它们**，会原样
  穿透到调用方。这是库未主动防御的死角：正常使用（现代日期 + 默认 50 年
  窗口）不可达，只有持续迭代近两个世纪才会遇到。

## 6. 终止信号在不同接口上的呈现

同一个「窗口耗尽/确定性无解」事件，对外的表现取决于调用方式：

1. **直接调用 `get_next()`/`get_prev()`**：抛 `CroniterBadDateError`，
   消息按方向区分（`failed to find next date` / `failed to find prev date`，
   `croniter.py:853-855`）。两种内部触发原因（`stop=True` 与窗口耗尽）
   共用这一条 raise，外部不可区分。
2. **迭代器 `all_next()`/`all_prev()`**（`croniter.py:456-491`）：
   - 未显式传 `max_years_between_matches`（即用默认 50）：异常**向上传播**，
     因为「隐式预算被耗尽」属于需要调用方知晓的意外。
   - 显式传了该参数：异常被吞掉，生成器正常结束（下一次 `next()` 得到
     `StopIteration`）。理由是调用方已明确接受最大间隔，预算耗尽即视为
     序列自然终点（README 第 423-424 行；测试 `test_explicit_year_forward`）。
3. **`match()`/`match_range()`**：在 `match_range` 内部捕获
   `CroniterBadDateError` 并返回 `False`（`croniter.py:1475-1478`），
   即「中止的搜索」对外呈现为「不匹配」而非错误（测试
   `test_impossible_day_of_month_still_matches` 的注释明确说明了这一点）。
4. **`croniter_range()`**：根据起止年份自动计算
   `max_years_between_matches = floor(|stop.year - start.year|) + 1`
   （`croniter.py` 中 `croniter_range` 的 `year_span`），使窗口必然覆盖
   整个查询区间，从设计上避免窗口误杀区间内真实存在的命中。

## 7. 实践建议

- **要区分「无解」与「超出预算」**：只有 7 字段显式年份表达式能给出确定
  性无解（`stop` 通道，与窗口无关）；对 5/6 字段表达式，不要把
  `CroniterBadDateError` 当作永不可满足的证明，应先放大
  `max_years_between_matches` 重试。
- **处理不受信表达式**：按 README 建议显式设置
  `max_years_between_matches`，把 CPU 上限变成可预期的预算，并通过
  `all_next()`/`all_prev()` 获得干净的 `StopIteration` 结束语义。
- **长期迭代**：留意 datetime 的 1..9999 年份边界，那里抛出的是
  `OverflowError`/`ValueError` 而非 `CroniterBadDateError`，需要单独捕获。
- **判定某时刻是否命中**：优先用 `match()`，它已把搜索中止归一化为
  `False`，无需自行处理异常。

---

## 附：关键代码索引

| 内容 | 位置 |
|---|---|
| 窗口守卫主循环、三态 `changed` 处理、统一 raise | `src/croniter/croniter.py:786-855` |
| `proc_year` 与 `(None, d)` 确定性终止 | `src/croniter/croniter.py:591-610` |
| 无环（`range_val=None`）返回 `None` 的约定 | `src/croniter/croniter.py:857-879`、`881-915` |
| 参数默认值 50 与入站校验 | `src/croniter/croniter.py:324-342` |
| 年份解析范围 1970-2099 | `src/croniter/croniter.py:279` |
| OR 拆分与「两半皆失败才抛错」 | `src/croniter/croniter.py:507-561` |
| 迭代器对异常的差异化处理 | `src/croniter/croniter.py:456-491` |
| `match_range` 吞异常返回 `False` | `src/croniter/croniter.py:1475-1478` |
| `croniter_range` 自动推算窗口（`year_span`） | `src/croniter/croniter.py:1528` |
| 异常类型定义 | `src/croniter/croniter.py:266-267` |
