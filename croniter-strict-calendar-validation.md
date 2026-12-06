# croniter 严格日历校验：录入拒绝、继续搜索与无结果的源码语义

> 分析对象：本工作区 `src/croniter/croniter.py`（包版本 `7.0.1.dev0`，见 `pyproject.toml:13`）。
> 相关特性来源：`strict` / `strict_year` 于 6.2.0 经 issue #199（提交 `0352d48`）加入（`CHANGELOG.rst:365`）；
> DOM 与 DOW 双受限且 DOM 侧在选定月份不可能存在时的 OR 单侧容错经 #243（提交 `b245ab6`）进入当前 7.0 开发线（`CHANGELOG.rst:148`）。
> 文中所有行为均在本机用 Python 3.12.3 对工作区源码实测，并跑通 `src/croniter/tests/` 全部 267 个测试。

## 0. 结论先行

"非法日期"在 croniter 里有**两个互相独立的边界**，回答的问题不同、异常类型不同、调用入口也不同：

| 边界 | 回答的问题 | 触发位置 | 失败/终止信号 | 用户可见结果 |
|---|---|---|---|---|
| **录入阶段（静态展开 + strict 跨字段校验）** | 表达式声明的"日 × 月（× 可选年）"集合里，**是否存在任何一个日历上合法的组合** | `croniter._expand()` 末尾的 `if strict:` 块（`croniter.py:1299-1332`），仅经 `croniter.expand(..., strict=True)` / `croniter.is_valid(..., strict=True)` 进入 | `CroniterBadCronError`（`expand` 直接抛）；`is_valid` 捕获 `CroniterError` 后返回 `False`（`croniter.py:1435-1439`） | **拒绝**该表达式 |
| **搜索阶段（逐时刻日历推演）** | 从给定起点、在时间窗内，能否走到一个真正匹配的时刻 | `croniter._calc()` 循环（`croniter.py:565-855`）与 `_calc_next()` 的 OR 分裂（`croniter.py:501-563`） | 单个不存在的日期值被算术跳过 → **继续搜索**；窗口/年集/OR 两侧全部穷尽 → `CroniterBadDateError`（`croniter.py:853-855`、`551-555`） | 继续产出后续时刻，或**无结果** |

三条核心判定：

1. **拒绝**只在调用方显式打开 `strict=True` 且静态谓词成立时发生：显式整数"日"的最小值大于显式整数"月"集合在闰年假设下的最大天数（`croniter.py:1326-1332`）。`croniter(...)` 构造器**没有 `strict` 参数**（`croniter.py:299-311`、`354-360`），直接构造迭代器永远走 `strict=False`，不会做这层跨字段拒绝。
2. **继续搜索**是搜索引擎的默认行为：某一天值在当前年月不存在时，`proc_day_of_month` 用该年月的真实天数（闰年感知）作为上界跳过它并把游标推进到下一个周期（`croniter.py:633-655`、`858-879`）；在 DOM/DOW 的 OR 联合中，不可落实的一侧抛出的 `CroniterBadDateError` 还会被 `_calc_next` 吞掉，由另一侧续命（`croniter.py:535-561`）。
3. **无结果**以 `CroniterBadDateError("failed to find next/prev date")` 表示，发生在三种穷尽条件之一：50 年（或 `max_years_between_matches` 指定的）时间窗耗尽（`croniter.py:786`、`853-855`）、显式年份集合在搜索方向上已穷尽（`proc_year` 返回 `None`，`croniter.py:597-599`）、OR 分裂的两侧都失败（`croniter.py:551-555`）。`match()` 把它翻译成 `False`，`croniter_range()` 把它翻译成生成器正常结束，`all_next()` 仅在 `max_years_between_matches` 被显式设置时静默结束。

---

## 1. 两个边界的源码结构

### 1.1 录入边界：`_expand` 与 strict 块

表达式从字符串到归一化结构的全部解析都在类方法 `croniter._expand()`（`croniter.py:980-1334`）中完成：

- 字段切分与列数校验（5/6/7 列，`croniter.py:1001-1006`）；
- 别名、`?`、`W`、`#n`/`l`、区间/步长/枚举转换、每字段越界检查（`croniter.py:1016-1284`）；
- `#` 语法与字面 DOW 混用的 `CroniterUnsupportedSyntaxError` 检查（`croniter.py:1287-1297`）；
- **最后**才是 strict 跨日历校验（`croniter.py:1299-1332`）；
- 返回 `(expanded, nth_weekday_of_month, expressions, nearest_weekday)`（`croniter.py:1334`）。

对外有两个类方法包装：

- `croniter.expand(..., strict=False, strict_year=None)`（`croniter.py:1336-1400`）：返回二元组 `(expanded, nth_weekday_of_month)`；strict 校验失败时 strict 块抛出的 `CroniterBadCronError` 是 `CroniterError` 子类，被 `except (ValueError,)` 捕获后原样重抛（`croniter.py:1396-1398`）。
- `croniter.is_valid(..., strict=False, strict_year=None)`（`croniter.py:1429-1439`）：调用 `expand`，任何 `CroniterError` → 返回 `False`，否则 `True`。

而实例构造器 `croniter.__init__`（`croniter.py:299-362`）调用 `self._expand(...)` 时**没有传 `strict` / `strict_year`**（`croniter.py:354-360`），因此默认 `strict=False`。实测：

```text
>>> croniter("0 0 31 2 *", datetime(2026, 1, 1), strict=True)
TypeError: croniter.__init__() got an unexpected keyword argument 'strict'
>>> c = croniter("0 0 31 2 *", datetime(2026, 1, 1))
>>> c.expanded[2], c.expanded[3]      # DAY=[31], MONTH=[2]，构造成功
([31], [2])
>>> c._max_years_between_matches      # 默认 50
50
```

即：**strict 日历校验是一个挂在展开 API 上的可选录入门禁，不是迭代器运行时模式**。

### 1.2 搜索边界：`_calc_next` 与 `_calc`

实例每次取时刻走 `_get_next`（`croniter.py:431-450`）→ `_calc_next(is_prev)`（`croniter.py:501-563`）→ `_calc(now, expanded, nth_weekday_of_month, is_prev)`（`croniter.py:565-855`）。

`_calc` 内部按固定顺序执行一组字段推进闭包（`croniter.py:776-784`）：

```text
proc_year → proc_month → proc_day_of_month（或 proc_nearest_weekday）
          → proc_day_of_week（或 proc_day_of_week_nth）
          → proc_hour → proc_minute → proc_second
```

每个 proc 返回 `(changed, d)`：`changed=True` 表示游标被移动、本轮需要从最高优先级字段重试；`changed=False` 表示该字段已对齐；`changed is None` 仅用于年份字段，表示"年份集合在搜索方向上已无解"，直接 `stop`（`croniter.py:793-801`）。外层 `while abs(year - current_year) <= self._max_years_between_matches`（`croniter.py:786`）是搜索的时间窗硬边界，退出后在 `croniter.py:853-855` 抛出方向化的 `CroniterBadDateError`。

### 1.3 异常体系（`croniter.py:246-271`）

```text
CroniterError(ValueError)
├── CroniterBadCronError            # 语法、未知值、范围、strict 跨字段拒绝
│   ├── CroniterUnsupportedSyntaxError  # 如 # 与字面 DOW 混用
│   └── CroniterNotAlphaError
└── CroniterBadDateError            # 搜索窗口内找不到下一个/上一个匹配时刻
```

两条边界的失败是**兄弟异常类型**：录入拒绝抓 `CroniterBadCronError`，搜索无结果抓 `CroniterBadDateError`，互不会误捕。

---

## 2. 拒绝：录入阶段何时发生

### 2.1 strict 谓词的精确语义

`croniter.py:1299-1332` 的完整判定可改写为：

```python
if strict:
    days   = expanded[DAY_FIELD]     # 第 2 字段，归一化后的值列表
    months = expanded[MONTH_FIELD]    # 第 3 字段

    # 条件 1：日、月都必须是"显式整数集合"，且日不能是纯 'l'（月末）
    if days != ["*"] and days != ["l"] and months != ["*"]:
        int_days   = [d for d in days   if isinstance(d, int)]
        int_months = [m for m in months if isinstance(m, int)]
        if int_days and int_months:
            days_in_month = dict(cls.DAYS_IN_MONTH)   # {1:31, 2:28, ...}（L977）

            # 条件 2：只要声明了 2 月，就推断 2 月的最大天数
            if 2 in int_months:
                has_leap_year = True                  # 默认：乐观假设存在闰年（L1311）
                if strict_year is not None:           # 优先级最高：调用方显式给的年
                    if isinstance(strict_year, int):
                        has_leap_year = calendar.isleap(strict_year)
                    else:                             # list/tuple 等：任一是闰年即可
                        has_leap_year = any(calendar.isleap(y) for y in strict_year)
                elif len(expanded) > YEAR_FIELD:      # 其次：7 字段表达式自带的年字段
                    years = expanded[YEAR_FIELD]
                    if years != ["*"]:
                        int_years = [y for y in years if isinstance(y, int)]
                        if int_years:
                            has_leap_year = any(calendar.isleap(y) for y in int_years)
                if has_leap_year:
                    days_in_month[2] = 29

            # 条件 3：存在性极值比较
            min_day      = min(int_days)
            max_possible = max(days_in_month[m] for m in int_months)
            if min_day > max_possible:
                raise CroniterBadCronError(
                    f"[{expr_format}] is not acceptable. Day(s) {int_days}"
                    f" can never occur in month(s) {int_months}"
                )
```

因此"拒绝"的充要条件是：

1. 调用方传入 `strict=True`（`is_valid` / `expand`）；
2. 日字段展开后不是 `["*"]`、不是纯 `["l"]`，且至少含一个整数日值；
3. 月字段不是 `["*"]`，且至少含一个整数月值（枚举名 `jan`…`dec` 已在前面转成 1…12）；
4. 在给定年份假设下，**最小的声明日**仍大于**所有声明月中最大的合法天数**（2 月按上述三级闰年推断取 28 或 29）。

注意这是一个**静态的"是否存在任何合法 (日, 月, 年) 组合"检查**，不是对每个声明值逐组合校验：

- 它只比较 `min(int_days)` 与 `max(月长)`。`0 0 29,31 2 *` 中 `min_day=29 ≤ 29`（默认假设闰年）→ 通过，但其中的 31 永远不可能落在 2 月；不可落实的部分留给搜索跳过。
- 它**完全不看 DOW 字段**，所以 `0 0 31 2 0`（DOM=31 二月、DOW=周日）在 strict 下照样被拒——尽管按默认 OR 语义该表达式运行时确实能命中"二月的周日"（见 §4.3、§6）。
- 纯月末 `l`（`0 0 l 2 *`）被显式豁免，因为 `l` 的语义就是"该月最后一天"，天然闰年/小月感知（`_last_day_of_month`，`croniter.py:158-163`）。但 `l` 与整数混写时（`0 0 31,l 2 *`）外层守卫不再豁免，整数 31 触发拒绝（实测 `is_valid(..., strict=True)` → `False`）。

### 2.2 闰年信息的三级优先级

| 优先级 | 来源 | 对 `29 2` 的判定 |
|---|---|---|
| 1 | `strict_year=` 标量或列表（仅 5/6 字段表达式的辅助参数；7 字段也可传，但会覆盖年字段推断） | `strict_year=2023` → 28，拒绝；`=2024` → 29，通过；`[2023,2025]` 全无闰 → 拒绝；`[2023,2024]` 有闰 → 通过 |
| 2 | 7 字段表达式第 7 列年字段展开后的整数集合（`2023`、`2023-2025`→`[2023,2024,2025]`、`2023,2024`） | 集合中**任一**年份为闰年即按 29；`2025-2027` 全非闰（2028 不在内）→ 拒绝 |
| 3 | 都没有（5/6 字段且未给 `strict_year`，或年字段为 `*`） | 乐观假设"闰年存在"，2 月按 29，故 `0 0 29 2 *` 通过 |

实测矩阵（工作区源码）：

```text
表达式                          strict=False   strict=True
0 0 31 2 *                      True           False
0 0 30 2 *                      True           False
0 0 31 4 *                      True           False
0 0 31 6 *                      True           False
0 0 29 2 *                      True           True   (闰年存在)
0 0 31 1,2 *                    True           True   (1 月有 31)
0 0 30 2,4 *                    True           True   (4 月有 30)
0 0 29,31 2 *                   True           True   (极值 29≤29，存在合法组合)
0 0 31 2,4 *                    True           False  (max(29,30)=30 < 31)
0 0 31 * *                      True           True   (月字段为 *)
0 0 * 2 *                       True           True   (日字段为 *)
0 0 l * * /  0 0 l 2 *          True           True   (l 豁免)
0 0 32 2 *                      False          False  (普通越界，与 strict 无关)
0 0 31 13 *                     False          False  (普通越界)

0 0 29 2 * 0 2023               —              False  (唯一年非闰)
0 0 29 2 * 0 2024               —              True
0 0 29 2 * 0 2023-2025          —              True   (含 2024)
0 0 29 2 * 0 2025-2027          —              False  (三年均非闰)
0 0 29 2 * 0 *                  —              True   (年通配 → 乐观)
0 0 31 2 * 0 2024               —              False  (31 连闰月也不存在)
0 0 31 2 *  strict_year=2024    —              False
0 0 31 2 *  strict_year 省略 strict            True   (strict_year 单独使用无效，向后兼容)
```

`expand("0 0 31 2 *", strict=True)` 抛出的异常原文：

```text
CroniterBadCronError: [0 0 31 2 *] is not acceptable. Day(s) [31] can never occur in month(s) [2]
```

### 2.3 与普通语法拒绝的关系

strict 块位于所有解析与范围检查、以及 `#` 混用检查**之后**，所以：

- 语法/范围类非法（列数不对、`32` 日、`13` 月、`step=0`、负数、非法缩写、`?` 滥用、`W` 带列表等）在 `strict=False` 时就会抛 `CroniterBadCronError`，构造 `croniter(...)` 时同样会抛（构造器必然经过 `_expand`）。
- 当多个问题同时存在时，先触发的是解析/特殊语法检查。例如 `0 0 31 2 mon,2#3` 同时命中 strict 日历问题与 `#` 混用问题，实测抛出的是 `CroniterUnsupportedSyntaxError`（`croniter.py:1293-1297` 先于 `1299`）。
- `is_valid(..., strict=True)` 把**所有** `CroniterError`（含语法错误、strict 拒绝、UnsupportedSyntax）统一折叠为 `False`。若业务需要区分"严格日历拒绝"与"语法错误"，应直接调用 `croniter.expand(..., strict=True)` 并捕获 `CroniterBadCronError`，或在门禁通过后再构造迭代器。

---

## 3. 继续搜索：非法日期如何被跳过而不是终止

strict 关闭（或表达式通过了 strict）之后，运行时引擎面对"声明的日值在当前年月不存在"时的默认策略是**跳过具体不存在的日历实例，继续推进搜索**。这是搜索边界与录入边界最本质的语义差异。

### 3.1 字段内：月天数作为上界的最近值搜索

`proc_day_of_month`（`croniter.py:633-655`）在日字段不是 `*` 时：

```python
days = _last_day_of_month(year, month)     # L637，闰年感知：2 月 28 或 29
...
diff_day = nearest_diff_method(d.day, expanded[DAY_FIELD], days)  # 向前用 _get_next_...
```

`_get_next_nearest_diff`（`croniter.py:858-879`）遍历声明的日值：

```python
for d in to_check:
    if range_val is not None:
        if d == "l":
            d = range_val               # 'l' 解析为当月最后一天
        elif d > range_val:
            continue                    # L871-872：该日值超出本月天数 → 跳过
    if d >= x:
        return d - x
# 本月没有可落的值 → 回绕到下一个周期：
return to_check[0] - x + range_val      # L879（产生跨月推进量）
```

即：`31` 在 2 月（`range_val=28/29`）会被 `d > range_val` 跳过；列表里没有任何候选能落在本月时，返回一个把游标推到**下一个月周期**的差值。`proc_month` 随后把游标对齐到下一个声明月（`croniter.py:612-631`），`proc_year` 在需要时推进年份（`croniter.py:591-610`）。外层循环只要还在时间窗内就 `continue`（`croniter.py:802-803`）。

实测（工作区源码）：

```text
croniter("0 0 29 2 *", datetime(2026, 1, 1)).get_next(datetime)
  → 2028-02-29 00:00:00      # 2026、2027 的 2 月只有 28 天，被跳过；2028 是闰年

croniter("0 0 l 2 *", datetime(2023, 1, 1)).get_next(datetime)
  → 2023-02-28 00:00:00      # l 按真实月末落实
croniter("0 0 l 2 *", datetime(2024, 1, 1)).get_next(datetime)
  → 2024-02-29 00:00:00
```

反向搜索对称地使用 `_get_prev_nearest_diff`（`croniter.py:882-915`）与 `_last_day_of_month(prev_year, prev_month)`（`croniter.py:642-645`）；回归测试 `test_bug_62_leap` 钉住了 `15 22 29 2 *` 从 `2024-02-29` 取 prev 回到 `2020-02-29 22:15`（`test_croniter.py:2636-2638`）。

### 3.2 DOM × DOW 的 OR 联合：单侧无解由另一侧续命（#243）

POSIX cron 在 DOM 与 DOW **都受限**时默认是 OR（`day_or=True`）。`_calc_next` 为此做了分裂搜索（`croniter.py:506-561`），源码注释（`croniter.py:520-530`）把语义讲得很明确：

> Under OR semantics an unsatisfiable side -- the 31st in a month that has no 31st, say -- contributes no dates rather than ruling out the expression, so the other side must still be able to match. Only both sides failing means there is no such date.

执行过程：

1. 判定两个字段首元素都不是 `*`（`croniter.py:507`），且未启用 `implement_cron_bug` 的交集分支；
2. `clean_split = not nth_weekday_of_month and not self.nearest_weekday`（`croniter.py:531`）——只有普通整数/区间列表才允许"屏蔽另一侧"的干净分裂；
3. **DOM 侧搜索**：把 `expanded[DOW_FIELD]` 临时换成 `["*"]`，调 `_calc`（`croniter.py:533-536`）。若它抛出 `CroniterBadDateError` 且 `clean_split`，则吞掉异常、`t1 = None`（`croniter.py:537-540`）；
4. **DOW 侧搜索**：恢复 DOW、把 `expanded[DAY_FIELD]` 换成 `["*"]`，调 `_calc`（`croniter.py:542-545`），同样吞错为 `t2 = None`（`croniter.py:546-549`）；
5. 合并：任一为空就返回另一侧；都非空时按方向取更早/更晚者（`croniter.py:551-561`）；**两侧都空才抛 `CroniterBadDateError`**（`croniter.py:551-555`）。

实测 `0 0 31 2 0`（"2 月 31 日" OR "周日"，从 2026-01-01 起）：

```text
get_next ×3 → 2026-02-01 00:00, 2026-02-08 00:00, 2026-02-15 00:00
get_prev ×3（起点 2026-03-01）→ 2026-02-22, 2026-02-15, 2026-02-08
croniter.match("0 0 31 2 0", datetime(2026, 2, 1)) → True   # 2026-02-01 是周日
croniter.match("0 0 31 2 0", datetime(2026, 2, 2)) → False
```

这与测试 `test_weekday_day_or_with_impossible_day_of_month` / `..._prev` / `test_impossible_day_of_month_still_matches` 完全一致（`test_croniter.py:210-243`），也是 `CHANGELOG.rst:148` 记录的 #243 修复：此前这种表达式会让 `get_next` 直接抛 `CroniterBadDateError`，并使 `match()`/`croniter_range()` 因吞异常而返回错误结果。

代价与边界（实测）：被吞掉的死侧并不会提前短路——DOM 侧仍会把整个 50 年窗口的算术扫描跑完才抛错（单次 `get_next` 在毫秒级；100 次连续调用约 0.075 s），然后 DOW 侧才快速命中。

### 3.3 哪些情形下"继续搜索"不成立

以下三种情况不会享受单侧容错，非法/不可能的约束会一路传播为无结果：

1. **`day_or=False`（AND 语义）**：`_calc_next` 跳过分裂，直接用完整的 DOM+DOW 表达式调一次 `_calc`（`croniter.py:563`）。DOM 不可能时 `proc_day_of_month` 每次都把游标推出当月，月份回绕、年份推进，但 DOW proc 永远轮不到对齐（每个循环在第一个 `changed=True` 的 proc 处 break），直到窗口耗尽。实测 `croniter("0 0 31 2 0", datetime(2026,1,1), day_or=False).get_next()` → `CroniterBadDateError: failed to find next date`。
2. **`#` 第 N 个星期或 `W` 最近工作日**：这两类语法不留在 DAY/DOW 主列表里，而由 `nth_weekday_of_month`（`croniter.py:670-709`）和 `self.nearest_weekday`（`croniter.py:711-735`）携带；屏蔽主字段并不能把它们摘出，`clean_split=False`，分裂中捕获到的 `CroniterBadDateError` 会**重新抛出**（`croniter.py:538-539`、`547-548`）。覆盖测试：`test_nth_weekday_with_restricted_day_of_month_still_raises`、`test_nearest_weekday_with_restricted_day_of_week_still_raises`（`test_croniter.py:245-260`），语义由 `test_issue_k33`（`test_croniter.py:2571-2633`）钉住。
3. **OR 两侧在时间窗内都无解**：见 §4。

---

## 4. 无结果：搜索何时以 `CroniterBadDateError` 终止

### 4.1 三个穷尽来源

**来源 A：时间窗耗尽（最常见）。** 外层循环条件 `abs(year - current_year) <= self._max_years_between_matches`（`croniter.py:786`）不再成立时，循环正常退出，执行 `croniter.py:853-855`：

```python
if is_prev:
    raise CroniterBadDateError("failed to find prev date")
raise CroniterBadDateError("failed to find next date")
```

`max_years_between_matches` 默认 50（`croniter.py:324-326`），必须是 `int >= 1` 或 `None`（bool/float/str 抛 `TypeError`，`<1` 抛 `ValueError`，`croniter.py:327-342`）。典型永久无解表达式：

```text
croniter("0 0 31 2 *", datetime(2026, 1, 1)).get_next()
  → CroniterBadDateError: failed to find next date
croniter("0 0 30 2 *", ...) 同样；反向从 2026-03-01 get_prev → "failed to find prev date"
```

`test_bug34` 用 `* * 31 2 *` 从 `2012-02-24` 钉住同一报错文案（`test_croniter.py:761-767`）；`test_impossible_day_of_month_alone_still_raises` 钉住 `0 0 31 2 *` / `0 0 30 2 *`（`test_croniter.py:231-236`）。

窗口是"从起点年份向搜索方向量 50 年"，所以**存在更晚的匹配但落在窗口外时也会报无结果**——这是"窗口内无解"而非"表达式永无解"：

```text
"0 0 29 2 *" 起点 2026-03-01，max_years_between_matches=1
  → CroniterBadDateError（下一个 2 月 29 是 2028，超出 ±1 年窗口）
同一表达式 max_years_between_matches=3
  → 2028-02-29 00:00:00
```

同类设计见 `test_issue145_getnext`：`0 13 8 1,4,7,10 wed`（AND）在 `max_years_between_matches=1` 下抛错，给 5 年窗口则命中 `2025-01-08 13:00`（`test_croniter.py:2459-2469`）。

**来源 B：显式年份集合在方向上穷尽。** 7 字段表达式的年字段是离散集合时，`proc_year` 调用 `_get_next_nearest_diff(..., range_val=None)`（`croniter.py:597`）；该辅助函数在 `range_val is None` 且集合中没有 `>= x` 的年份时返回 `None`（`croniter.py:877-878`；反向在 `croniter.py:898-899`）。`proc_year` 随即 `return None, d`（`croniter.py:598-599`），主循环把 `changed is None` 视为 `stop=True` 并 break（`croniter.py:793-801`），最终同样落到方向化 `CroniterBadDateError`。实测：

```text
"0 0 29 2 * 0 2023" 从 2020-01-01 get_next → CroniterBadDateError
  （年集只有 2023；2023 非闰，2 月无 29；游标被推到 2024 年后 proc_year 发现年集已过界 → stop）
"* * * * * * 2020" 从 2030-01-01 get_next → BadDate；从 2000 get_prev → BadDate
"* * 29 2 * * 2021-2023" 从 2000 get_next → BadDate（三年全非闰）
```

这些对应 `test_year_bad_date_error`（`test_croniter.py:2377-2386`）。注意它与 strict 年校验的呼应：`0 0 29 2 * 0 2023` 在录入 strict 下直接被拒（§2.2）；即使不经过 strict 门禁，搜索也会在年集边界处无结果。

**来源 C：OR 分裂两侧都失败。** `_calc_next` 中 `t1 is None and t2 is None` 时抛方向化错误（`croniter.py:551-555`）。最清晰的例子是年字段同时封死两侧：

```text
"0 0 31 2 0 0 2026"（7 字段；DOM=31/2 月不可能，DOW=周日，年=2026）
  起点 2027-06-01 get_next → CroniterBadDateError: failed to find next date
  起点 2025-06-01 get_prev → CroniterBadDateError: failed to find prev date
```

从 2027 向前找：DOM 侧与 DOW 侧的 `proc_year` 都因 `[2026]` 在方向上不可达而返回 `None`，两次 `_calc` 都快速终止并被分裂逻辑吞为 `None`，于是两侧皆空。该行为由 `test_both_union_sides_unsatisfiable_reports_direction` 钉住（`test_croniter.py:262-273`）。

### 4.2 不同 API 对"无结果"的呈现

| 调用方式 | 无结果时的行为 | 源码 |
|---|---|---|
| `croniter(expr, start).get_next()` / `.get_prev()` / `next(it)` | `CroniterBadDateError` 直接向调用方传播（`__next__ = next = _get_next`，`croniter.py:499`） | `croniter.py:444`、`853-855` |
| `croniter.match(expr, dt)` / `match_range(...)` | 内部 `get_prev()` 捕获 `CroniterBadDateError` → 返回 `False`；即"无解"被表达为"不匹配" | `croniter.py:1475-1478` |
| `croniter_range(start, stop, expr)` | 生成器主循环捕获 `CroniterBadDateError` 后 `return`，已产出的匹配照常 yield；区间长度决定 `max_years_between_matches=年跨度+1` 且属"显式设置" | `croniter.py:1528-1537`、`1551-1561` |
| `it.all_next()` / `it.all_prev()` 迭代 | 若构造时**显式传了** `max_years_between_matches`，捕获后 `return`（迭代正常结束，外部看到 `StopIteration`）；若用默认 50（`_max_years_btw_matches_explicitly_set=False`），重新抛出 | `croniter.py:472-475`、`488-491`；测试 `test_explicit_year_forward`（`test_croniter.py:2487-2511`） |

实测补充：

```text
croniter.match("0 0 31 2 *", datetime(2026, 2, 1))          → False
list(croniter_range(2026-01-01, 2026-12-31, "0 0 31 2 *")) → []
list(croniter_range(..., "0 0 31 2 0")) → [2026-02-01, 02-08, 02-15, 02-22]（4 个周日）

it = croniter("0 0 31 2 *", datetime(2026,1,1))
next(it.all_next())                       → 抛 CroniterBadDateError（默认窗口，显式感知）
it2 = croniter(..., max_years_between_matches=2)
next(it2.all_next())                      → StopIteration（显式窗口 → 静默结束）
```

---

## 5. 两个边界的接缝：为什么必须区分处理

### 5.1 strict 校验与运行时引擎不共享状态

- `strict` / `strict_year` 只存在于 `expand()` / `is_valid()` 的签名与 `_expand` 的 strict 块；`croniter.__init__` 不接收它们，构造出的实例其 `expanded` 与非 strict 展开完全相同。
- `strict_year` 纯粹是**录入校验时的年份假设**，不会写进表达式、不会传给搜索。实测：`croniter.is_valid("0 0 29 2 *", strict=True, strict_year=2023)` 返回 `False`；但绕过门禁直接 `croniter("0 0 29 2 *", datetime(2023,1,1)).get_next(datetime)` 仍返回 `2024-02-29`——引擎按真实日历搜索，不承认 `strict_year=2023` 这个假设。
- 因此 strict 是"录入期建议/门禁"，搜索语义由表达式本身和起点、`day_or`、`max_years_between_matches` 决定。

### 5.2 同一表达式在两个边界可能得到相反结论

最关键的张力是 DOM×MONTH 校验不建模 DOW 与 OR 联合：

```text
表达式 "0 0 31 2 0"
  录入边界：is_valid(strict=True) → False；expand(strict=True) 抛 CroniterBadCronError
  搜索边界：默认 day_or=True 下 get_next → 2026-02-01（周日），match(2026-02-01) → True
```

换言之，strict 拒绝的是"31 日落在 2 月"这个**操作数**的静态不可能性；而 OR 表达式作为整体在运行时可以靠 DOW 操作数成立。这不是 bug，而是两层粒度不同：

- strict 回答"这条表达式里有没有一个字段组合在日历上永远不成立"，适合在配置录入时把 `0 0 31 2 *`、`0 0 30 4 *` 这类笔误/坏配置挡在门外；
- 搜索回答"从这个起点、在这个窗口内，按 cron 的 OR/AND 组合语义，下一个触发时刻是什么"，它必须处理"某个操作数在某些月份落空"这一常态（`31` 日本身就只在 7 个月份存在）。

反过来，strict 通过也不保证搜索一定在默认窗口内命中：`0 0 29 2 *` 通过 strict（乐观假设闰年），但从 `2026-03-01` 配 `max_years_between_matches=1` 时搜索无结果——窗口策略是调用方的运行时决策。

### 5.3 建议的集成处理模式

```python
from croniter import croniter, CroniterBadCronError, CroniterBadDateError

# 1) 录入阶段：显式开启严格日历门禁（按需提供业务生效年份）
try:
    croniter.expand(expr, strict=True, strict_year=effective_years)
except CroniterBadCronError as exc:
    # 拒绝：语法/范围错误或 day×month(×year) 静态不可能。
    # 这里应提示用户修改表达式，而不是进入调度。
    raise InvalidSchedule(expr, str(exc)) from exc
# 仅需布尔门禁时：ok = croniter.is_valid(expr, strict=True, strict_year=...)
# 注意 is_valid 会把语法错误与 strict 日历拒绝都折叠成 False。

# 2) 调度阶段：构造迭代器（运行时不再做 strict 校验）
it = croniter(expr, start_time, ret_type=datetime.datetime,
              max_years_between_matches=horizon_years)

# 3) 搜索阶段：把"无结果"作为一种明确结果处理
try:
    nxt = it.get_next(datetime)
except CroniterBadDateError:
    # 窗口/年集内确无匹配：可能是表达式整体无解（如 "0 0 31 2 *"）、
    # AND/#/W 交集不可能、或窗口太短（如 max_years=1 时的 2 月 29）。
    schedule_has_no_future_match()
```

若业务使用 `croniter.match` 或 `croniter_range`，无结果已经被 API 自身吸收为 `False` / 空（或截断的）序列；若使用 `for dt in it:` / `all_next()`，注意默认 50 年窗口下 `CroniterBadDateError` 会从迭代器抛出，只有显式设置 `max_years_between_matches` 时才静默结束。

---

## 6. 判定速查表

| 情形 | 所处边界 | 条件 | 结果 |
|---|---|---|---|
| 语法/范围/特殊语法错误（列数、`32` 日、`13` 月、`step=0`、`#` 混用等） | 录入/构造 | 无论 strict；`_expand` 解析期命中 | **拒绝**：构造或 `expand` 抛 `CroniterBadCronError`；`is_valid` → `False` |
| `day/min` 与 `month/max` 跨字段不可能（`31 2`、`30 2`、`31 4`…） | 录入 | `strict=True` 且 `min(整数日) > max(声明月合法天数, 闰年假设)` | **拒绝**：`expand` 抛 `CroniterBadCronError("... can never occur ...")`；`is_valid(strict=True)` → `False` |
| `29 2` 且给定年集合全为非闰（`strict_year=2023`、年字段 `2023`、`2025-2027`） | 录入 | strict 闰年推断取 28 | **拒绝** |
| `29 2` 无年信息 / 年集含闰年 | 录入 | 闰年假设存在（2 月 29） | 校验通过，进入搜索 |
| 声明日在当前候选月不存在（如 2 月的 31/30、非闰年 2 月的 29） | 搜索 | `_calc` 内 `d > range_val` 跳过、proc 推进周期，窗口未耗尽 | **继续搜索**：跳到下一个可落实的年月（实测 `29 2` 自 2026 → 2028-02-29） |
| DOM 侧在 OR 联合中整侧无解，DOW 侧可行（`0 0 31 2 0`） | 搜索 | `day_or=True`、两字段均受限、`clean_split=True`（无 `#`/`W`） | **继续搜索**：死侧 `CroniterBadDateError` 被吞为 `None`，返回 DOW 侧日期（二月周日） |
| OR 表达式但带 `#`/`W`，或 `day_or=False` | 搜索 | 非 clean split / 无分裂 | 不兜底，约束传播至窗口穷尽 → **无结果** |
| 表达式整体永久不可能且无另一 OR 侧（`0 0 31 2 *`） | 搜索 | 50 年窗内循环耗尽 | **无结果**：`get_next/get_prev` 抛 `CroniterBadDateError` |
| 显式年集合在方向上穷尽（`... 2023` 从 2020 向前；`... 2026` 从 2027 向后） | 搜索 | `proc_year` 得 `None` → stop | **无结果**：同上，报错带方向 |
| OR 两侧均失败（年字段同时封死，如 `... 31 2 0 ... 2026`） | 搜索 | `_calc_next` 中 `t1 is None and t2 is None` | **无结果**：抛方向化 `CroniterBadDateError` |
| 匹配存在但超出 `max_years_between_matches` 窗口（`29 2` 自 2026-03 配窗口 1） | 搜索 | 循环边界提前失效 | **无结果（窗口性）**：调大窗口即命中 |
| 任意上述无结果经 `match` / `match_range` | API 适配 | 捕获 `CroniterBadDateError` | 返回 `False` |
| 任意上述无结果经 `croniter_range` | API 适配 | 生成器捕获并 `return` | 结束迭代；区间内已匹配项照常返回（`31 2 0` 在 2026 区间返回 4 个周日） |
| 无结果经 `all_next/all_prev` 且显式传 `max_years_between_matches` | API 适配 | 捕获后 `return` | 迭代静默结束（`StopIteration`） |
| 无结果经默认 `all_next/all_prev`（默认 50 年） | API 适配 | 显式设置标志为 False | `CroniterBadDateError` 继续抛出 |

---

## 7. 源码索引

| 语义点 | 位置 |
|---|---|
| 月天数表 / 闰年 / 月末天数 | `croniter.py:114`（`DAYS`）、`154-163`（`_is_leap`、`_last_day_of_month`）、`977`（`DAYS_IN_MONTH`） |
| 异常层级 | `croniter.py:246-271` |
| 构造器（无 strict 参数）与 `_expand` 调用 | `croniter.py:299-311`、`354-360` |
| `max_years_between_matches` 默认 50 与校验 | `croniter.py:324-342` |
| `all_next` / `all_prev` 的吞错策略 | `croniter.py:456-491` |
| OR 分裂与单侧容错 | `croniter.py:501-563`（关键：`507`、`531`、`535-549`、`551-561`） |
| `_calc` 主循环、proc 顺序、窗口边界、终抛 | `croniter.py:565-855`（`591-610` 年、`633-655` 日、`776-784` proc 表、`786` 窗口、`793-801` stop、`853-855` 抛出） |
| 最近值差值（越界跳过/回绕/年无环返回 None） | `croniter.py:858-915` |
| strict 跨字段校验块 | `croniter.py:1299-1332` |
| `expand` / `is_valid` 的 strict 暴露与异常折叠 | `croniter.py:1336-1400`、`1429-1439` |
| `match_range` 吞错为 False | `croniter.py:1455-1482`（`1475-1478`） |
| `croniter_range` 窗口设定与吞错结束 | `croniter.py:1485-1561`（`1528-1537`、`1559-1561`） |
| 文档：Strict validation | `README.rst:108-144` |
| 文档：DOM/DOW OR 语义 | `README.rst:187-211` |
| 变更记录：strict 引入（#199）/ OR 单侧修复（#243） | `CHANGELOG.rst:365`、`CHANGELOG.rst:148` |
| 测试：strict 矩阵 | `src/croniter/tests/test_croniter.py:1320-1387` |
| 测试：不可能 DOM 的 OR 容错 / 单独无解 / 方向 / `#`、`W` 不兜底 | `test_croniter.py:210-273`、`245-260` |
| 测试：Bug34、年份无解、窗口与 all_next 策略、issue_k33 | `test_croniter.py:761-767`、`2377-2386`、`2459-2511`、`2571-2633` |

## 8. 验证记录

- 测试套件：`python3 -m pytest src/croniter/tests/ -q` → **267 passed**（工作区源码经 pytest 的 `src` 前置导入生效；系统 Python 未安装 croniter）。
- 针对 strict / 日历边界的选择集：`-k "strict or impossible_day or union_sides or issue_k33 or year_bad_date or max_years or bug34 or step_from_field_max"` → **18 passed**。
- 语义实测脚本（临时目录 `/tmp/croniter242/verify*.py`，通过 `sys.path.insert(0, "<repo>/src")` 导入工作区代码）复现了第 2–4 节全部矩阵，关键输出已摘录在文中；核心复核包括：strict 拒绝的异常原文、构造器拒绝 `strict=` 关键字、`29 2` 跨非闰年命中 2028-02-29、`31 2 0` 的 OR 续命（next/prev/match/range 四种 API 一致）、`day_or=False` 与 `#`/`W` 路径的传播、年字段穷尽的方向化报错、`match`/`croniter_range`/`all_next` 的三种无结果呈现，以及 `strict_year` 不进入运行时搜索。
