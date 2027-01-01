---
title: Python 循环：知识点与例题
aliases:
  - Iteration
  - Python 迭代
  - 循环
tags:
  - Python
  - 编程基础
  - 循环
source: Iteration.ipynb
---

# Python 循环：知识点与例题

> [!abstract] 本篇概要
> 循环（iteration）让同一段代码重复执行，适合处理集合中的每个元素、重复操作直到条件满足，以及执行固定次数的任务。Python 常用 `for` 处理可迭代对象，用 `while` 按条件重复；`break`、`continue` 和循环 `else` 可以改变循环控制流程。

## 目录

- [[#1 为什么使用循环]]
- [[#2 while 条件循环]]
- [[#3 for 遍历循环]]
- [[#4 while 与 for 如何选择]]
- [[#5 break、continue 与循环 else]]
- [[#6 例题与参考解答]]
- [[#7 常见错误与检查清单]]

## 1 为什么使用循环

循环适合以下重复任务：

1. **逐项处理集合**：求总和、找最大值、转换每个名字。
2. **重复直到条件满足**：反复询问用户，直到输入有效；持续等待事件。
3. **固定次数重复**：打印表格、运行多轮模拟、执行重复计算。

反复复制粘贴相同代码会造成重复逻辑，增加阅读、修改和排错成本；如果副本忘记同步更新，还可能产生不一致。循环把逻辑写一次，再让程序按数据或条件重复执行。

### 从重复代码到循环

若要打印 1 到用户输入的正整数 `n`，逐个写 `if n >= 1`、`if n >= 2` 等无法处理任意大的 `n`。适合用循环表示这个重复模式，见下文 `for` 示例。

## 2 `while` 条件循环

语法：

```python
while 条件:
    循环体
```

只要条件为真，循环体就会执行；每轮结束后重新检查条件。条件最终必须变假（或通过 `break` 离开），否则可能形成无限循环。

### 计数示例：打印 0 到 10

```python
x = 0
while x <= 10:
    print(x)
    x = x + 1
print(x)  # 11：循环结束时的 x
```

循环变量 `x` 从 0 开始，每轮加 1；当 `x` 变成 11 时，条件 `x <= 10` 为假，循环结束。

### 输入验证示例：直到输入非空

```python
message = input("请输入内容：")
while not message:
    message = input("输入不能为空，请重试：")
print("你输入了：", message)
```

空字符串 `''` 在条件判断中视为假，所以 `not message` 为真。把输入存入 `message` 很重要，否则无法在退出循环后使用该输入。

### 无限循环风险

下面的写法有缺陷：

```python
num = int(input(">"))
i = -1
while i != num:
    i += 1
    print(i)
```

当 `num >= 0` 时会在 `i` 到达 `num` 时停止；如果输入负数，`i` 从 -1 开始不断增大，永远不会等于这个负数，因此不会终止。若循环条件设计得无法满足，或循环变量没有按预期更新，也会导致无限循环。

> [!tip] 排查循环卡住
> 检查循环条件、循环变量的更新方式、是否存在能退出的分支。Jupyter 中可用停止按钮中断正在运行的单元格。

### 停机问题（概念补充）

停机问题指出：不存在一个通用算法，能对任意程序和输入都正确判断程序最终会不会停止。反证思路是假设有通用判定器 `halts(P, I)`，再构造一个程序在判定器说“会停止”时故意无限循环、说“会循环”时立即停止；把这个程序作为自己的输入，就会得到矛盾。这是理论上的不可判定性，不表示我们不能分析具体程序的终止条件。

## 3 `for` 遍历循环

`for` 逐个取出可迭代对象（iterable）中的元素，并为循环变量赋值后执行循环体：

```python
for 变量 in 可迭代对象:
    循环体
```

可迭代对象包括 `range`、列表、元组和字符串等。循环会在元素耗尽时自动结束。

### 使用 `range`

`range` 的常见形式：

```python
range(stop)
range(start, stop)
range(start, stop, step)
```

- `start` 包含在序列中，默认是 `0`。
- `stop` **不包含**在序列中。
- `step` 是步长，默认是 `1`，也可以是负数。

| 表达式 | 产生的整数 |
|---|---|
| `range(4)` | `0, 1, 2, 3` |
| `range(1, 5)` | `1, 2, 3, 4` |
| `range(0, 5, 2)` | `0, 2, 4` |
| `range(4, -1, -1)` | `4, 3, 2, 1, 0` |

打印 0 到用户输入的 `n`（含 `n`）：

```python
n = int(input(">"))
for i in range(n + 1):
    print(i)
```

加 1 是因为 `range` 不包含 `stop`。若要从 1 打印到 4：

```python
for i in range(1, 5):
    print(i)
```

### 遍历元组与 `enumerate`

元组可以保存成对的数据：

```python
pairs = ((0, "l"), (1, "o"), (2, "o"), (3, "p"))
for index, character in pairs:
    print(index, character)
```

若同时需要字符串字符及其下标，用 `enumerate`：

```python
for index, character in enumerate("loop"):
    print(index, character)
```

### 遍历字符串

字符串是由字符组成的序列，可以直接遍历：

```python
message = "loop"
for character in message:
    print(character)
```

也可以通过索引访问字符：`message[0]` 是第一个字符，`message[-1]` 是最后一个字符；`len(message)` 返回字符串长度。直接遍历通常更简洁：

```python
for i in range(len(message)):
    print(message[i])
```

## 4 `while` 与 `for` 如何选择

- **`for`：确定性循环**。迭代次数或待处理对象在开始时已知，例如遍历列表、打印 `range(10)`。
- **`while`：条件性循环**。循环次数事先未知，直到条件成立或状态变化才退出，例如等待有效输入、等待外部事件。

许多 `for` 循环可以改写为 `while`，但需要自行管理迭代器或计数变量，因此容易漏掉更新或终止条件。Python 的 `for` 背后会从 iterable 逐个取得值，元素耗尽时自然结束。

持续运行的服务或监听器也常用 `while True`，并通过退出条件或 `break` 停止。

### 质数示例：正确使用循环

原笔记中的示意代码把 `else` 放在内层 `if` 上，因此会在每个非因数处打印 `prime`，逻辑有误。应在遍历结束后再判断：

```python
def is_prime(n):
    if n < 2:
        return False
    for divisor in range(2, int(n ** 0.5) + 1):
        if n % divisor == 0:
            return False
    return True
```

只需试除到平方根：若 `n = a * b`，至少一个因数不大于 `sqrt(n)`。对于这个任务，`for` 遍历候选因数通常比手写 `while` 计数更清楚。

## 5 `break`、`continue` 与循环 `else`

### `break`：立即离开循环

```python
while True:
    message = input("请输入内容：")
    if message:
        break
print("你输入了：", message)
```

用户输入非空内容后，`break` 立即终止最近一层循环，程序继续执行循环之后的语句。

也可以不用 `break`，用布尔标记（flag）控制是否继续：

```python
has_no_input = True
while has_no_input:
    message = input("请输入内容：")
    if message:
        has_no_input = False
print("你输入了：", message)
```

标记变量常以 `is_...`、`has_...` 命名。对于简单情况，`break` 往往更直接；多个状态条件时，标记变量可能更易读。

### `continue`：跳过本轮余下部分

```python
while True:
    message = input("请输入内容：")
    if not message:
        continue
    print("你输入了：", message)
```

输入为空时，`continue` 直接开始下一轮；输入非空时才打印。由于这是 `while True`，此程序不会自行结束，需要中断程序或添加退出条件。

不用 `continue` 的等价写法：

```python
while True:
    message = input("请输入内容：")
    if message:
        print("你输入了：", message)
```

### 循环的 `else`

`for` 或 `while` 可以带 `else`。循环的 `else` **仅在循环正常结束、没有执行 `break` 时运行**。它不是与 `if` 配对的 `else`。

```python
for i in range(5):
    if i == 2:
        break
else:
    print("只有未执行 break 时才会打印")
```

常用于“搜索后未找到”的场景：

```python
for divisor in range(2, n):
    if n % divisor == 0:
        print("合数")
        break
else:
    print("没有找到因数")
```

## 6 例题与参考解答

### 例题 1：打印 1 到用户输入的整数

```python
n = int(input(">"))
for i in range(1, n + 1):
    print(i)
```

若改为从 0 开始，则用 `range(n + 1)`。

### 例题 2：从 4 倒数到 0，不使用加减法

```python
for i in range(4, -1, -1):
    print(i)
```

负步长使序列递减；`stop` 是 `-1` 且不包含，因此最后打印 0。

### 例题 3：每次增加 0.5 打印到用户输入值

`range` 只接受整数参数。把数值放大 2 倍，用整数循环，再除以 2：

```python
n = int(input(">"))
for i in range(2 * n + 1):
    print(i / 2)
```

输入 `2` 时输出 `0.0, 0.5, 1.0, 1.5, 2.0`。用整数步数可避免直接用浮点步长迭代带来的精度问题。

### 例题 4：打印 `m` 行、每行 `n` 个星号

```python
m = 3
n = 2
for _ in range(m):
    for _ in range(n):
        print("*", end="")
    print()
```

外层循环控制行数，内层循环控制每行字符数。`end=""` 让星号留在同一行；内层循环结束后 `print()` 换行。

### 例题 5：将字符串反向打印

```python
message = "loop"
for i in range(len(message)):
    print(message[-i - 1], end="")
print()
```

输出 `pool`。也可用切片：`print(message[::-1])`。

### 例题 6：将学生分数归类

```python
scores = [85, 42, 93, 67, 55, 78, 30, 91]
for score in scores:
    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    else:
        grade = "F"
    print(score, grade)
```

这里要遍历已有列表，`for` 直接表达意图，比手动维护索引的 `while` 更简洁。

### 例题 7：用 `while` 检查质数

```python
def is_prime_while(n):
    if n < 2:
        return False
    divisor = 2
    while divisor * divisor <= n:
        if n % divisor == 0:
            return False
        divisor += 1
    return True
```

边界结果：`0`、`1`、负数为 `False`；`2` 为 `True`；大质数仍可正确检查。只检查到平方根，避免不必要的计算。该算法用 `for` 写也很自然；在已知候选范围时，`for` 常更 Pythonic。

### 例题 8：判断输入正整数是否为合数（循环 `else`）

```python
def is_composite_text(text):
    if not text.isdigit():
        return "不是正整数"
    n = int(text)
    if n < 2:
        return "不是合数"

    for divisor in range(2, n):
        if n % divisor == 0:
            return "是合数"
    else:
        return "不是合数"
```

`range(2, n)` 不包含 1，因为 1 能整除所有正整数，却不是“两个严格小于自身的正整数之积”中的有效分解因数。对于 1、2、3，循环没有找到因数（或没有候选因数），循环 `else` 执行；对于 4，找到因数 2 后退出，报告合数。

更有效率的 `while` 版本：

```python
def is_composite(n):
    if n < 4:
        return False
    divisor = 2
    while divisor * divisor <= n:
        if n % divisor == 0:
            return True
        divisor += 1
    return False
```

## 7 常见错误与检查清单

- `range(stop)` 不包含 `stop`；想包含用户输入的上界，通常要写 `n + 1`。
- `while` 循环要确认状态会朝终止条件推进；否则可能无限循环。
- 空字符串等“假值”可用于输入验证，但应保存用户输入以便后续使用。
- `break` 退出最近一层循环；`continue` 只跳过本轮剩余语句。
- 循环的 `else` 在循环未被 `break` 打断时执行；缩进位置决定它属于循环还是内部条件。
- 遍历集合时优先考虑直接 `for item in collection`；需要索引时再用 `enumerate`。
- `range` 不接受浮点步长；可缩放为整数计算。

## 相关概念

- [[Python 基础]]
- [[条件判断]]
- [[可迭代对象与迭代器]]
