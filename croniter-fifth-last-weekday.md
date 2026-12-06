# croniter 中"第五个星期"与"最后一个星期"在短月中的语义差异

## 1. 问题概述

在 cron 表达式的 day-of-week 字段中，croniter 支持两种"月内第 N 个星期几"的写法：

| 表达式 | 含义 | 内部表示（`nth_weekday_of_month`） |
|---|---|---|
| `5#5` | 当月的**第五个**星期五（固定序数，quartz 风格 `#` 语法） | `{5: {5}}` |
| `L5`（等价小写 `l5`） | 当月的**最后一个**星期五（相对位置，`L` 语法） | `{5: {'l'}}` |

两者在含有 5 个星期五的月份里结果相同；但在短月中出现根本分歧：

- **`5#5` 在没有第五个星期五的月份没有对应日期，整个月被跳过**，调度直接推进到下一个含 5 个星期五的月份；
- **`L5` 在每个月都有结果**——"最后一个"是相对概念，当月只有 4 个星期五时它就是第 4 个。

实测（起点 `2025-01-01`，表达式 `0 0 * * <规则>`）：

```
== 5#5（第五个星期五）==          == L5（最后一个星期五）==
  2025-01-31  Fri                   2025-01-31  Fri
  2025-05-30  Fri  ← 跳过 2/3/4 月   2025-02-28  Fri  ← 短月仍触发
  2025-08-29  Fri                   2025-03-28  Fri
  2025-10-31  Fri                   2025-04-25  Fri
                                    2025-05-30  Fri
                                    2025-06-27  Fri
```

2025 年 2 月只有 4 个星期五（7、14、21、28 日），3 月、4 月同样只有 4 个，因此 `5#5` 连续跳过三个月，下一次触发落在 5 月 30 日；而 `L5` 每月 28 日（2 月）/28 日（3 月）/25 日（4 月）照常触发。

## 2. 解析阶段：两种语法如何进入同一张表

入口在 `_expand()`（`src/croniter/croniter.py:980`）。day-of-week 字段先经 `expr_format.lower()` 归一化（`croniter.py:994`），所以 `L5` 与 `l5` 完全等价。

解析由正则 `special_dow_re` 驱动（`croniter.py:118-122`）：

```python
special_dow_re = re.compile(
    rf"^(?P<pre>((?P<he>(({WEEKDAYS})(-({WEEKDAYS}))?)"
    rf"|(({MONTHS})(-({MONTHS}))?)|\w+)#)|l)(?P<last>\d+)$",
    re.ASCII,
)
```

匹配后分两条路径（`croniter.py:1044-1065`）：

- **`5#5` 路径**：`he` 组命中，`e = "5"`（星期几），`nth = int("5")`（序数）。序数有严格校验 `1 <= nth <= 5`，`5#0`、`5#6` 直接抛 `CroniterBadCronError`。
- **`L5` 路径**：`he` 为空而 `last` 命中，`e = "5"`，`nth = "l"`（字符串标记，而非数字）。

两条路径最终汇入同一段代码（`croniter.py:1268-1271`），把序数写入同一张字典：

```python
if field_index == DOW_FIELD and nth:
    nth_weekday_of_month.setdefault(t, set()).add(nth)
```

于是两种表达式在对象上的唯一区别就是集合里存的是整数 `5` 还是字符串 `"l"`。同时 DOW 字段的常规展开结果仍为 `[5]`，但运行时只要 `nth_weekday_of_month` 非空，主流程就选择 `proc_day_of_week_nth` 而非普通的 `proc_day_of_week`（`croniter.py:780`）。

## 3. 候选日的生成：`_get_nth_weekday_of_month`

每个 (年, 月, 星期几) 的候选日期由静态方法生成（`croniter.py:918-926`）：

```python
@staticmethod
def _get_nth_weekday_of_month(year, month, day_of_week) -> tuple[int, ...]:
    """For a given year/month return a list of days in nth-day-of-month order.
    The last weekday of the month is always [-1]."""
    w = (day_of_week + 6) % 7
    c = calendar.Calendar(w).monthdayscalendar(year, month)
    if c[0][0] == 0:
        c.pop(0)
    return tuple(i[0] for i in c)
```

它返回该星期几在当月**实际出现的所有日期**，按出现顺序排列。以 2025 年为例：

```
2025-01（31 天）星期五元组: (3, 10, 17, 24, 31)   len = 5
2025-02（28 天）星期五元组: (7, 14, 21, 28)       len = 4
2025-03（31 天）星期五元组: (7, 14, 21, 28)       len = 4
```

元组长度随月份在 4 与 5 之间变化（任何星期几在公历月中至少出现 4 次、至多 5 次）。这一分歧的全部根源就在于：**索引 `[n-1]` 可能越界，而索引 `[-1]` 永远合法。**

## 4. 运行期的月份推进与缺失处理

核心是 `proc_day_of_week_nth()`（`croniter.py:670-709`），每个被扫描的月份执行一次：

```python
for wday, nth in nth_weekday_of_month.items():
    c = self._get_nth_weekday_of_month(d.year, d.month, wday)
    for n in nth:
        if n == "l":
            candidate = c[-1]                       # L：总是存在
        elif len(c) < n:
            continue                                # #5：当月不足 5 个，放弃该候选
        else:
            candidate = c[n - 1]
        if (is_prev and candidate <= d.day) or (not is_prev and d.day <= candidate):
            candidates.append(candidate)

if not candidates:
    if is_prev:
        d += relativedelta(days=-d.day, hour=23, minute=59, second=59)
    else:
        days = _last_day_of_month(year, month)
        d += relativedelta(days=(days - d.day + 1), hour=0, minute=0, second=0)
    return True, d
```

### 4.1 `5#5`：缺失即整月跳过（前向）

1. `len(c) < 5` 成立（短月元组只有 4 个元素），执行 `continue`，**不产生任何候选**，也不报错；
2. `candidates` 为空，走 `if not candidates` 分支：把日期拨到**下月 1 日 00:00**（`days - d.day + 1` 天）；
3. 返回 `changed=True`，`_calc` 的主循环（`croniter.py:786-803`）检测到变化后 `break` 并 `continue`，用新月重新跑一遍整条处理器链（年 → 月 → 日 → 时 → 分 → 秒）；
4. 若新月仍不足 5 个星期五，重复上述过程，**逐月空转**直到遇到含 5 个星期五的月份。

以 2025 年的实际链路为例：1 月 31 日触发后，2 月（4 个）→ 3 月（4 个）→ 4 月（4 个）连续三次整月跳过，5 月元组为 `(2, 9, 16, 23, 30)`，`c[4] = 30` 成为候选，最终落在 **2025-05-30**。

### 4.2 `L5`：每月必有候选，不存在"缺失"

`n == "l"` 分支直接取 `c[-1]`。由于任何月份该星期几至少出现 4 次，元组必非空，`c[-1]` 永远合法：

- 2025-02：`c = (7, 14, 21, 28)`，`c[-1] = 28` → 2 月 28 日触发；
- 此时它在序数上其实是"第 4 个星期五"，但 `L` 语义只关心相对位置，不关心序号。

因此 `L5` 的节奏是严格的**每月一次**，从不跳月；只有当候选日早于/晚于当前扫描日（方向过滤，见 4.4）时才会推进月份，而不是因为"日期不存在"。

### 4.3 反向（`get_prev`）的对称行为

`is_prev=True` 时逻辑完全对称：

- `5#5` 在短月同样 `continue` 导致无候选，回调分支把日期拨到**上月最后一天 23:59:59**（`relativedelta(days=-d.day, ...)`），继续向更早的月份搜索。实测从 2025-04-01 反向取 4 次：`2025-01-31 → 2024-11-29 → 2024-08-30 → 2024-05-31`，2 月、3 月均被跳过。
- `L5` 反向则逐月命中：`2025-03-28 → 2025-02-28 → 2025-01-31 → 2024-12-27`。

### 4.4 候选的方向过滤与"同月推进"

即使月份含有目标日期，也还要通过方向过滤（`croniter.py:690`）：前向要求 `candidate >= d.day`，反向要求 `candidate <= d.day`。

例如从 `2025-02-20` 出发前向：

- `5#5`：2 月无候选 → 跳 3 月（无）→ 跳 4 月（无）→ 5 月 30 日；
- `L5`：2 月候选 28 日 ≥ 20 日，**同月内推进 8 天**即命中 2025-02-28，无需跳月。

多个候选排序后，前向取最早的 `candidates[0]`、反向取最晚的 `candidates[-1]`（`croniter.py:701-702`）。

### 4.5 终止保护

逐月空转不是无限循环：外层 `while abs(year - current_year) <= self._max_years_between_matches`（`croniter.py:786`）限定搜索窗口，超出仍未找到则抛 `CroniterBadDateError("failed to find next date")`（`croniter.py:853-855`）。对 `#5` 这类规则实际不会触达上限（一年中约有 4–5 个月份含 5 个指定星期几），但同一机制也保护着更稀有的组合表达式。

## 5. 两种语义在同一字段中的组合

由于两种标记都存入 `nth_weekday_of_month[t]` 这个集合，**它们可以合法混用**。README 给出的官方示例即 `0 0 * * 5#3,L5`（每月第三个和最后一个星期五）。实测 `0 0 * * L5,5#5` 从 2025-02-01 起：

```
2025-02-28   ← L5 命中（5#5 在 2 月缺席，由 L 侧补上）
2025-03-28   ← L5
2025-04-25   ← L5
2025-05-30   ← 两者指向同一天（第五个即最后一个），集合去重后只触发一次
```

在含 5 个星期五的月份，`c[4]` 与 `c[-1]` 是同一个日期，两条规则自然合并；在短月则只有 `L` 侧产生候选。这也直观说明二者是**互补而非等价**的语义。

## 6. 实务影响与选型建议

| 维度 | `5#5`（第五个） | `L5`（最后一个） |
|---|---|---|
| 短月（仅 4 个该星期几） | 无触发，静默跳月 | 正常触发（即第 4 个） |
| 年触发次数 | 不固定，约 4–5 次/年 | 固定 12 次/年 |
| 相邻触发间隔 | 可能长达 3–4 个月 | 最长约 1 个月 |
| 语义本质 | 绝对序数，可能不可满足 | 相对位置，恒可满足 |
| 适用场景 | 明确需要"第五次出现"、允许且预期跳月（如季度性任务） | 月末锚点任务（月结、月末报表、备份巡检） |

注意点：

1. **不要用 `5#5` 表达"每月最后一个星期五"**。短月静默跳月不会有任何异常或日志，调度看起来像"丢了几次"，排查成本高；月末语义应使用 `L5`。
2. **反向依赖触发次数的逻辑要留余量**：`5#5` 每年触发次数随历法浮动，按"每年 12 次"编写的计数/对账逻辑会失配。
3. **`#` 的序数上限是 5**：`#0`、`#6` 在解析期即被拒绝（`CroniterBadCronError`）；而 `L` 不占序数，没有此限制。
4. 大小写不敏感（表达式统一 `.lower()`），`L5` 与 `l5` 等效；星期几也支持名称写法，如 `fri#5`、`Lfri` 形式按同一正则解析。

## 7. 关键代码索引

| 位置 | 职责 |
|---|---|
| `src/croniter/croniter.py:118-122` | `special_dow_re`：同时识别 `dow#n` 与 `Ldow` 两种语法 |
| `src/croniter/croniter.py:1044-1065` | `_expand` 中的分流：`#` 产出整数序数（1–5 校验），`L` 产出字符串 `"l"` |
| `src/croniter/croniter.py:1268-1271` | 两种标记汇入同一张 `nth_weekday_of_month` 字典 |
| `src/croniter/croniter.py:918-926` | `_get_nth_weekday_of_month`：生成当月实际出现日期元组，注释明确 "The last weekday of the month is always [-1]" |
| `src/croniter/croniter.py:670-709` | `proc_day_of_week_nth`：`len(c) < n → continue`（缺失跳过）与 `c[-1]`（L 恒命中）的分叉；无候选时的跨月跳转 |
| `src/croniter/croniter.py:786-803` | 主循环：处理器返回 `changed` 后重跑整条链，实现逐月推进 |
| `src/croniter/croniter.py:853-855` | 超出 `max_years_between_matches` 仍无匹配时抛 `CroniterBadDateError` |
| `src/croniter/tests/test_croniter.py:196-208` | `wed#5` 跳月行为的既有测试（2010-01-25 后跳过无第五个周三的 2 月，直接到 3 月 31 日） |
| `src/croniter/tests/test_croniter.py:2038-2057` | `L5` 每月必触发的 12 个月连续断言 |

## 8. 结论

两种表达式共享同一套解析与候选生成机制，差异收敛到 `proc_day_of_week_nth` 中的一个分支判断：

- `5#5` 走**定长索引** `c[n-1]`，短月元组长度不足时该候选被 `continue` 丢弃，当月候选集为空，调度器把时钟拨到下月 1 日重新扫描——表现为**静默跳月、间隔不固定**；
- `L5` 走**尾索引** `c[-1]`，而元组在任何月份都非空，因此**每月必然产生一个候选**，表现为严格的月度节奏。

一句话概括：**"第五个"是可能落空的绝对序号，落空时推进月份而非报错；"最后一个"是永不错位的相对锚点，短月里它自动退化为第四个。**
