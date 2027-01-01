下面按课程顺序整理，覆盖 **全部知识点、代码示例、11 道正式 exercise、课堂讨论和额外挑战**。练习会附参考答案；原文件中有错误或容易误解的地方，我也会指出。

---

**1．为什么需要循环：自动完成重复工作**

循环的作用是：**把某段代码写一次，让程序重复执行。**

Notebook 提到的应用包括：

- 找出一串数字中的最大值。
- 计算一组商品价格的总和。
- 逐个处理学生成绩。
- 把一组名字全部转换为大写。
- 不断要求用户重新输入，直到输入符合要求。
- 反复检查服务器是否已有响应。
- 运行 1,000 次模拟。
- 逐行打印表格。
- 在性能测试前重复执行一些操作，进行预热。

这些例子可以归为三类：

|类型|例子|
|---|---|
|逐个处理集合中的元素|处理每个学生的成绩|
|重复到某个条件满足|输入有效内容后停止|
|重复固定次数|运行 1,000 次模拟|

原文件还推荐了《Automate the Boring Stuff with Python》和 LinkedIn Learning 的 Python 自动化课程，作为延伸学习资料。

**课堂讨论：复制粘贴代码是否合适？**

假设要处理 100 位学生的成绩，如果复制 100 次相同代码：

- 修改计算方法时，要修改很多地方。
- 容易漏改某一份。
- 代码很长，不容易阅读。
- 学生人数变化时，还要增删代码。

循环可以把共同操作集中在一个地方。

Notebook 还讨论了一个反对意见：“每份复制的代码都能独立修改，是否更灵活？”

这里需要区分：**真正不同的操作可以分别写；相同的重复逻辑应尽量复用。** 如果只是部分参数不同，可以用不同数据或条件控制处理方式，不必复制整段代码。

文件也提到：除了循环，后续还可以通过**函数和递归**复用代码，但本章没有展开递归。

---

**2．练习 1：从 1 打印到用户输入的整数**

原始代码是：

```
n = int(input())
```

另一个单元格给出了尚未完成的版本：

```
num = int(input(">"))

if 1 <= num:
    print(1)
if 2 <= num:
    print(2)
if 3 <= num:
    print(3)
```

例如输入 `10`，这段代码也只能打印：

```
1
2
3
```

如果继续复制 `if`，无法支持任意大的输入。这正是引入循环的动机。

先认识这里的基础语法：

|语法|含义|
|---|---|
|`input(">")`|显示提示，并读取用户输入|
|`int(...)`|把适合转换的内容转换为整数|
|`num = ...`|把结果保存到变量 `num`|
|`<=`|小于或等于|
|`print(...)`|输出内容|

**`input()` 返回的是字符串。** 输入 `10` 时，得到的是 `"10"`；经过 `int()` 才变成整数 `10`。

参考答案：

```
num = int(input(">"))
i = 1

while i <= num:
    print(i)
    i += 1
```

也可以使用本章后面讲的 `for`：

```
num = int(input(">"))

for i in range(1, num + 1):
    print(i)
```

这两种写法在输入小于 `1` 时都不会打印数字。如果输入 `"hello"` 等无法转换为整数的内容，`int()` 会产生 `ValueError`。

---

**3．`while` 循环：条件成立就继续**

基本形式：

```
while 条件:
    循环体
```

运行顺序是：

```
检查条件 → 成立则执行循环体 → 再检查条件
         → 不成立则结束循环
```

因此：

- 条件在**每轮开始前**检查。
- 条件第一次就不成立时，循环体一次也不执行。
- 循环体通常需要改变某些状态，使循环最终能够停止。

原文件中的 `assignment_expression` 可以先理解为“用于判断的表达式”，`suite` 可以先理解为“缩进的代码块”。这些是语法描述中的术语，不需要原样写进程序。

**冒号和缩进是语法的一部分。** 常见写法是每层缩进四个空格。

**原文件示例：计数**

```
x = 0

while x <= 10:
    print(x)
    x = x + 1

print(x)
```

逐步解释：

1. `x` 从 `0` 开始。
2. `x <= 10` 时，打印当前值。
3. 把 `x` 增加 `1`。
4. 当 `x` 变成 `11` 时，条件不成立。
5. 最后一个 `print(x)` 没有缩进，属于循环外，因此打印 `11`。

**按当前代码，正确输出应为 `0` 到 `11`，每个数字一行。**

Notebook 保存的输出是 `1` 到 `11`，缺少 `0`，与当前代码不一致，可能是修改代码后没有重新运行。

对于这里的整数变量：

```
x = x + 1
```

可以简写为：

```
x += 1
```

---

**4．真值判断、`not` 和 `pass`**

原文件示例：

```
while not input("Input something please:"):
    pass
```

它会一直要求输入，直到用户输入非空字符串。

这里涉及三个知识点：

- 空字符串 `""` 在条件判断中相当于 `False`。
- 非空字符串在条件判断中相当于 `True`。
- `not` 会反转真假结果。

|用户输入|`input()` 的结果|`not input(...)`|是否继续|
|---|---|---|---|
|直接按回车|`""`|`True`|继续|
|输入 `hello`|`"hello"`|`False`|停止|
|输入 `0`|`"0"`|`False`|停止|
|输入一个空格|`" "`|`False`|停止|

注意：**字符串 `"0"` 是非空字符串，所以为真。**

`pass` 表示“什么也不做”，用于占据语法上需要代码的位置。

这段程序的问题是：它没有把输入保存到变量，结束后无法直接使用用户刚才输入的内容。

另外，Notebook 保存了连续输入多个非空值的记录，与当前代码应在第一次非空输入后停止的行为不一致。

---

**5．练习 2：解释无限循环如何发生**

原文件给出的代码：

```
num = int(input(">"))
i = -1

while i != num:
    i += 1
    print(i)
```

`!=` 表示“不等于”。

输入 `3` 时，过程如下：

|检查时的 `i`|是否进入循环|增加后的 `i`／打印值|
|---|---|---|
|-1|是|0|
|0|是|1|
|1|是|2|
|2|是|3|
|3|否|停止|

所以它打印的是 `0、1、2、3`，不是最初练习要求的 `1、2、3`。

**为什么可能无限循环？**

如果输入 `-2`：

- `i` 从 `-1` 开始。
- 此后只会增加：`0、1、2、3……`。
- 永远不会等于 `-2`。
- `i != num` 永远为真。

准确区分：

|输入|行为|
|---|---|
|`num < -1`|无限循环|
|`num == -1`|循环一次也不执行|
|`num >= 0`|打印 `0` 到 `num` 后停止|

如果要打印 `0` 到 `num`，可以改为：

```
num = int(input(">"))
i = 0

while i <= num:
    print(i)
    i += 1
```

对于负数，循环直接不执行，不会不断增加。

遇到意外无限循环时，可以使用 Jupyter 的 **■ 停止按钮**中断内核执行。

---

**6．拓展知识：停机问题和对角线论证**

Notebook 在这里加入了两组理论讨论。

**课堂问题：能否写程序判断任何程序是否最终停止？**

结论是：

**不存在一个对所有程序和所有输入都能保证正确、并且自己总能结束的通用判定算法。**

这称为**停机问题**。它并不表示“任何具体程序都无法判断是否停止”。例如，我们可以判断一个普通的有限 `range` 循环会结束。

原文件提供了两次相近的反证法解释，核心如下：

假设存在万能判断器：

```
halts(program, input)
```

再构造一个“专门与预测相反”的程序：

```
def paradox(program):
    if halts(program, program):
        while True:
            pass
    else:
        return
```

让它处理自己：

```
paradox(paradox)
```

- 如果判断器预测它会停止，它就无限循环。
- 如果判断器预测它不会停止，它就立即返回。

两种预测都矛盾，因此这样的万能判断器不可能存在。

这里的 `halts()` 是**假设存在的工具**，不是 Python 内置函数。这段代码用于说明思想。

Notebook 还附有停机问题的视频，作为辅助材料。

**课堂问题：为什么实数不可数？**

“可数”可以理解为：能够按第 1、第 2、第 3……这样排列成一个完整列表。

对角线论证：

1. 假设能列出 `0` 到 `1` 之间所有实数。
2. 看第 1 个数的第 1 位小数、第 2 个数的第 2 位小数，以此类推。
3. 构造一个新数，使它的第 `n` 位不同于列表中第 `n` 个数的第 `n` 位。
4. 新数与列表中的每个数都不同。
5. 所以原列表没有列出所有实数，产生矛盾。

原文建议把每位数字“加 1 后对 10 取余”。更严谨的简单规则是：**原数字为 `1` 就改成 `2`，否则改成 `1`**，避免 `0.4999… = 0.5000…` 这类小数表示不唯一的问题。

这部分是计算理论拓展，不是写基础循环的前置要求。

---

**7．`for` 循环：逐个取出元素**

基本形式：

```
for 变量 in 可迭代对象:
    循环体
```

**可迭代对象**可以先理解为：“能够让程序逐个取出其中元素的对象”。

本章提到：

- 列表 `list`
- 元组 `tuple`
- 字符串 `str`
- `range`
- 生成器 `generator`

**原文件示例：遍历四个数字**

```
for i in 1, 2, 3, 4:
    print(i)
```

输出：

```
1
2
3
4
```

这里 `1, 2, 3, 4` 是一个元组，也可以写成：

```
for i in (1, 2, 3, 4):
    print(i)
```

每一轮，`i` 自动获得下一个元素，不需要自己写 `i += 1`。

如果之前已经定义了 `i`，每轮赋值会覆盖它。这个例子结束后，`i` 的值是最后一个元素 `4`。

**原文件中的 C 语言对比**

Notebook 展示了 C 的计数循环：

```
for (int i = 1; i <= 4; ++i) {
    printf("%d\n", i);
}
```

C 的这个写法明确包含初始化、条件和更新。Python 的 `for` 则主要表达：**从某个可迭代对象中逐个取得元素。**

---

**8．`range()`：整数范围和步长**

这是本章最重要的工具之一。

|写法|含义|例子中的值|
|---|---|---|
|`range(stop)`|从 `0` 开始，步长为 `1`|`range(5)` → `0,1,2,3,4`|
|`range(start, stop)`|指定起点|`range(1,5)` → `1,2,3,4`|
|`range(start, stop, step)`|指定起点和步长|`range(0,5,2)` → `0,2,4`|

**必须记住：包含起点，不包含终点。**

`range` 是表示整数序列的对象，无须先建立一个保存所有数字的列表。

**原文件提问：如何打印 0 到 4？**

```
for i in range(5):
    print(i)
```

**原文件示例：打印到用户指定的数字**

```
for i in range(int(input(">")) + 1):
    print(i)
```

文件随后将它拆开：

```
stop = int(input(">")) + 1

for i in range(stop):
    print(i)
```

输入 `4` 时，打印 `0、1、2、3、4`。

加 `1` 是因为终点不包含在范围内。

注意：**这两个示例从 `0` 开始**。如果题目要求从 `1` 开始，应使用：

```
for i in range(1, num + 1):
    print(i)
```

**原文件示例：改变起点**

```
for i in range(1, 5):
    print(i)
```

打印 `1、2、3、4`。

**原文件示例：改变步长**

```
for i in range(0, 5, 2):
    print(i)
```

打印 `0、2、4`。

为什么需要写起点 `0`？因为两个位置参数被解释为 `start、stop`；指定第三个参数 `step` 时，必须同时提供前两个参数。

另外：

- `range` 的这些参数需要是整数，不能直接使用 `0.5`。
- 步长不能是 `0`。
- 正步长适合向上数，负步长适合向下数。
- 起点、终点与步长方向不匹配时，范围可能为空。

---

**9．练习 3：按成绩划分等级**

题目中的成绩：

```
[85, 42, 93, 67, 55, 78, 30, 91]
```

规则：

|成绩|等级|
|---|---|
|90 及以上|A|
|80～89|B|
|70～79|C|
|低于 70|F|

参考答案：

```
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

输出：

```
85 B
42 F
93 A
67 F
55 F
78 C
30 F
91 A
```

新语法 `elif` 表示“前面的条件不成立时，再检查这个条件”。

必须先检查高分段；否则 `93` 也满足 `>= 70`，可能提前被归为 C。

这道练习要求评价 AI 给出的代码。这里使用 `for` 很自然，因为任务就是“逐个处理成绩”，不用额外维护索引和更新计数器。

---

**10．练习 4：从 4 倒数到 0**

题目要求：尽量不用加减运算实现倒数。

参考答案：

```
for i in range(4, -1, -1):
    print(i)
```

输出：

```
4
3
2
1
0
```

三个参数分别是：

- `4`：起点。
- `-1`：不包含的终点。
- `-1`：每次向下移动一个单位。

为了包含 `0`，终点要设在 `0` 的后面，即 `-1`。这里代码没有使用加减运算来更新变量。

---

**11．练习 5：以 0.5 为步长打印**

题目要求：从 `0` 打印到用户指定的整数，以 `0.5` 为步长。

输入 `2`，应得到：

```
0.0
0.5
1.0
1.5
2.0
```

错误写法：

```
range(0, 2, 0.5)
```

因为 `range` 不接受浮点步长。

Notebook 已填写的答案是：

```
num = int(input(">"))

for i in range(0, 2 * num + 1, 1):
    print(i / 2)
```

它是正确的，也可以简化为：

```
num = int(input(">"))

for i in range(2 * num + 1):
    print(i / 2)
```

思路是先用整数计数，再除以 `2`：

|`i`|`i / 2`|
|---|---|
|0|0.0|
|1|0.5|
|2|1.0|
|3|1.5|
|4|2.0|

Python 中 `/` 是普通除法，这里会产生浮点数，因此输出包含 `.0`。

---

**12．练习 6：打印 m 行、n 列的星号矩形**

原文件提供了示例：

```
m = 3
n = 2

for i in range(m):
    for j in range(n):
        print("*", end="")
    print()
```

输出：

```
**
**
**
```

这是**嵌套循环**：

- 外层循环决定打印多少行。
- 内层循环决定每行打印多少个星号。
- 每轮外层循环都会完整执行一遍内层循环。

`print("*", end="")` **不在输出星号后换行**；默认的 `end` 是换行符。

`print()` 不输出文字，只输出一个换行，让下一行开始。

星号总数是 `m × n`。

原文件还要求完成交互函数：

```
@interact(m=(0, 10), n=(0, 10))
def draw_rectangle(m=5, n=5):
    for i in range(m):
        for j in range(n):
            print("*", end="")
        print()
```

其中：

- `def` 定义函数。
- `m=5, n=5` 是默认参数。
- interact(...) 为函数提供交互控件，修改数值时重新调用函数。
- 使用前需要运行 `from ipywidgets import interact`。

边界情况：

- `m=0`：不打印任何行。
- `n=0`、`m>0`：每行没有星号，但外层循环仍会打印换行。

---

**13．字符串也是可迭代对象**

原文件示例：

```
for character in "loop":
    print(character)
```

输出：

```
l
o
o
p
```

后面还有一个等价示例：

```
for i in "loop":
    print(i)
```

虽然变量叫 `i`，它在这里保存的是字符，不是数字。变量名不决定数据类型。

**字符串长度和索引**

```
message = "loop"

print("length:", len(message))
print("characters:",
      message[0], message[1], message[2], message[3])
print("characters:",
      message[-4], message[-3], message[-2], message[-1])
```

输出：

```
length: 4
characters: l o o p
characters: l o o p
```

|字符|正索引|负索引|
|---|---|---|
|`l`|0|-4|
|`o`|1|-3|
|`o`|2|-2|
|`p`|3|-1|

记住：

- 正索引从 `0` 开始。
- `-1` 表示最后一个字符。
- `len(message)` 返回长度。
- 对 `"loop"` 使用 `message[4]` 会超出范围，产生 `IndexError`。

**原文件中的索引遍历方式**

```
for i in range(len("loop")):
    print("loop"[i])
```

它同样输出四个字符。

如果只需要字符，直接遍历字符串更清楚；如果需要字符的位置，可以使用接下来的 `enumerate()`。

---

**14．元组解包和 `enumerate()`**

原文件示例一：

```
tuples = (0, "l"), (1, "o"), (2, "o"), (3, "p")

for i, c in tuples:
    print(i, c)
```

每个元素都包含两个值。例如：

```
(0, "l")
```

`for i, c in ...` 会把两个值分别赋给 `i` 和 `c`，称为**解包**。

输出：

```
0 l
1 o
2 o
3 p
```

原文件示例二：

```
for i, c in enumerate("loop"):
    print(i, c)
```

输出完全相同。

`enumerate()` 会在遍历时提供：

```
索引、元素
```

默认索引从 `0` 开始。如果同时需要位置和元素，它通常比手动建立索引更方便。

---

**15．练习 7：在同一行反向打印字符串**

题目：

```
loop → pool
```

Notebook 已填写的答案：

```
def reverse_print(message):
    for i in range(len(message)):
        print(message[-i - 1], end="")
    print("")

message = "loop"
reverse_print(message)
```

这是正确的。

`i` 依次为 `0、1、2、3`，对应索引：

```
-1、-2、-3、-4
```

于是取得：

```
p、o、o、l
```

`end=""` 让它们在同一行输出；最后的 `print("")` 换行。

也可以用倒序索引：

```
def reverse_print(message):
    for i in range(len(message) - 1, -1, -1):
        print(message[i], end="")
    print()
```

作为补充，Python 还支持：

```
print(message[::-1])
```

但切片不是这道题的主要训练目标。这道题主要练习循环、索引和输出控制。

---

**16．怎样选择 `while` 和 `for`？**

Notebook 给出的入门分类是：

|循环|常见用途|
|---|---|
|`for`|遍历集合，或者重复固定次数|
|`while`|根据条件重复，次数事先未知|

例如：

```
for score in scores:
    ...
```

适合逐个处理成绩。

```
while 输入不符合要求:
    ...
```

适合不断要求重新输入。

不过，**“for 必须事先知道循环次数”并不是严格规则**。`for` 也能遍历长度未知的对象；关键是它通过不断取得下一个元素来运行。

**原文件示例：把 `for` 改写成 `while`**

```
for i in range(5):
    print(i)
```

文件给出了理解其迭代机制的写法：

```
iterable = range(5)
iterator = iter(iterable)

try:
    while True:
        i = next(iterator)
        print(i)
except StopIteration:
    pass
```

新知识：

|名称|含义|
|---|---|
|iterable|可迭代对象|
|iterator|迭代器，记录遍历进度|
|`iter(...)`|创建迭代器|
|`next(...)`|取得下一个元素|
|`StopIteration`|表示元素已经取完|
|`try / except`|尝试执行代码，并处理指定异常|

当没有下一个元素时，`next()` 抛出 `StopIteration`，这里捕获它后结束。

这个示例帮助理解机制；一般不需要自己写这段代码来代替简单的 `for`。

**课堂提问：“while 是否总能改成 for？”**

Notebook 的 AI 回答说“不一定”，并列出等待按键、网络消息、文件释放、游戏状态、服务器监听等例子。但它把“写起来不自然”和“无法表达”混在了一起。

在 Python 中，可以构造无限迭代器，或者将条件逻辑封装进生成器，所以不能断言这些任务无法用 `for` 表达。日常写代码时，按条件重复通常仍用 `while` 更直观。

**原文件脚注中的额外挑战：用 `for` 表达无限循环**

下面的写法可以对应 `while True: pass`：

```
for _ in iter(lambda: True, False):
    pass
```

这里：

- `lambda: True` 是每次调用都返回 `True` 的小函数。
- 双参数 `iter(函数, 哨兵值)` 会反复调用函数，直到返回值等于哨兵值。
- 返回值始终为 `True`，永远不会等于 `False`，因此不断迭代。
- `_` 常用作“不需要使用的变量”的名称。

这是进阶示例，用于说明 `for` 也能无限循环。[Python 官方 `iter()` 文档](https://docs.python.org/3/library/functions.html#iter)

---

**17．循环性能比较：`%%timeit`**

原文件测试：

```
%%timeit
for i in range(5):
    cur_count = i
```

以及：

```
%%timeit
i = 0

while i < 5:
    cur_count = i
    i += 1
```

Notebook 保存的结果大约是：

|示例|平均耗时|
|---|---|
|`for`|97.4 ns|
|`while`|139 ns|

`ns` 是纳秒。输出中的 `±` 表示多次测量结果的波动，文件显示进行了 7 组测量。

这里第二段代码需要手动更新 `i`，两种写法的执行操作有所不同。

**这些数字只代表文件中那次测试，不能推出所有 `for` 都比所有 `while` 快。** 初学阶段优先选逻辑清楚、不易出错的写法。

`%%timeit` 是 IPython/Jupyter 的单元格魔法命令，用于重复计时，不是普通 `.py` 文件中的 Python 语句。

---

**18．`break`：提前结束循环**

原文件示例：

```
for i in range(5):
    if i == 2:
        break
    else:
        print(i)
```

输出：

```
0
1
```

当 `i == 2` 时，`break` 立即结束循环。

**注意这里的 `else` 属于 `if`，不是属于 `for`。** 判断依据是缩进。

`break` 结束的是它所在的**最内层循环**；在嵌套循环中，它不会自动结束所有外层循环。

**原文件示例：不断输入，直到非空，并保存输入**

```
while True:
    message = input("Input something please:")
    if message:
        break

print("You entered:", message)
```

`while True` 的条件始终为真，但用户输入非空内容时，会通过 `break` 退出。

所以不能看到 `while True` 就认定它一定永远运行；还要检查是否存在可到达的退出路径。

这段代码比之前的 `while not input(...): pass` 多了一个作用：把输入保存在 `message` 中。

**原文件给出的替代方式：布尔标记**

```
has_no_input = True

while has_no_input:
    message = input("Input something please:")
    if message:
        has_no_input = False

print("You entered:", message)
```

`has_no_input` 是用于控制流程的布尔变量，也叫**标记变量，flag**。

常见名字包括：

```
is_valid
is_finished
has_no_input
```

含义明确的标记能帮助阅读，但简单任务不一定需要增加额外变量。

**原文件提及的另一种方式：赋值表达式 `:=`**

文件提到 Python 3.8 起支持赋值表达式，但未给出完整示例。对应写法可以是：

```
while not (message := input("Input something please:")):
    pass

print("You entered:", message)
```

`:=` 可以在表达式内部赋值：先保存输入，再判断它是否为空。初学时先掌握普通赋值和 `break` 即可。

---

**19．`continue`：跳过本轮剩余代码**

原文件示例：

```
while True:
    message = input("Input something please:")

    if not message:
        continue

    print("You entered:", message)
```

行为是：

- 输入为空：跳过后面的 `print`，开始下一轮。
- 输入非空：打印内容，再开始下一轮。
- 没有正常退出条件，所以它会持续要求输入，通常需要手动中断。

原文件用“电脑时钟不断更新时间”说明：持续运行的循环有时是有意设计的。

|语句|作用|
|---|---|
|`pass`|什么也不做，继续执行后面的代码|
|`continue`|跳过本轮剩余部分，开始下一轮|
|`break`|结束当前循环|

**练习 8：不使用 `continue` 改写**

参考答案：

```
while True:
    message = input("Input something please:")

    if message:
        print("You entered:", message)
```

它保留了原来的行为：空输入不打印，非空输入打印，然后继续要求输入。

---

**20．循环的 `else`**

循环也可以带 `else`：

```
for 元素 in 可迭代对象:
    循环体
else:
    循环正常结束后的代码
```

或者：

```
while 条件:
    循环体
else:
    循环正常结束后的代码
```

规则：

- `for` 的元素全部取完时，执行 `else`。
- `while` 的条件变为假时，执行 `else`。
- 执行 `break` 退出时，跳过 `else`。
- 循环一次都没有执行，也可能执行 `else`。
- `continue` 本身不会阻止循环最终执行 `else`。
- 如果通过 `return` 离开函数或因异常退出，也不会进入这个正常结束分支。

可以把循环的 `else` 理解为：**循环没有通过 break 提前退出，正常走到了结束。** [Python 官方循环控制说明](https://docs.python.org/3/tutorial/controlflow.html#else-clauses-on-loops)

---

**21．原文件示例：检查合数**

先区分数学概念：

|数字类型|含义|例子|
|---|---|---|
|质数|大于 1，正因数只有 1 和自身|2、3、5、7|
|合数|大于 1，存在 1 和自身以外的正因数|4、6、8、9|
|1|既不是质数，也不是合数|1|

`0` 和负整数也不属于质数或合数。

原文件代码：

```
@interact(num="1")
def check_composite(num):
    if num.isdigit():
        num = int(num)

        for divisor in range(2, num):
            if not num % divisor:
                print("It is composite.")
                break
        else:
            print("It is not composite.")
    else:
        print("Not a positive integer.")
```

逐项解释：

- `num.isdigit()` 检查字符串是否非空且所有字符都是数字字符。
- `int(num)` 把输入转换为整数。
- `range(2, num)` 检查 `2` 到 `num - 1`。
- `%` 是取余运算。
- `num % divisor == 0` 表示整除。
- 余数 `0` 在条件中为假，因此 `not num % divisor` 在余数为 `0` 时为真。
- 找到一个因数就已经能判断为合数，不必继续，因此使用 `break`。

为什么从 `2` 开始？

因为任何整数都能被 `1` 整除，检查 `1` 无法区分质数和合数。

**练习 9：两个 `else` 分别属于谁？**

第一个：

```
        else:
            print("It is not composite.")
```

与 `for` 对齐，属于循环。没有找到因数、没有执行 `break` 时运行。

第二个：

```
    else:
        print("Not a positive integer.")
```

与外层 `if` 对齐，属于输入检查。`num.isdigit()` 为假时运行。

**原文件中的调用示例**

文件还定义了没有 `@interact` 的同名函数，然后调用：

```
check_composite("1")
check_composite("2")
check_composite("3")
check_composite("4")
```

按当前代码，正确结果依次为：

```
It is not composite.
It is not composite.
It is not composite.
It is composite.
```

`"1"` 和 `"2"` 对应的检查范围为空，但循环仍是正常结束，所以执行循环 `else`。

Notebook 保存的第一行却是 `Not a positive integer.`，这与当前 `"1".isdigit()` 的结果不一致。

**这个示例的输入检查有局限**

- `"0".isdigit()` 为真，但 `0` 不是正整数。
- `"-3".isdigit()` 为假，因为有负号。
- 某些 Unicode 数字字符能通过 `isdigit()`，却不一定能被 `int()` 转换。

因此，`isdigit()` 不能完整替代“能转换成正整数”的验证。

另外，**“不是合数”不等于“是质数”**，因为 `1` 也不是合数。

---

**22．练习 10：把合数检查改为高效的 `while`**

题目要求：改用 `while`，尽量减少计算和存储。

关键思想：

**只需要检查不超过平方根的候选因数。**

如果 `num = a × b`，且 `a、b` 都大于平方根，那么乘积就会大于 `num`。因此合数至少有一个非平凡因数不超过平方根。

可以用：

```
divisor * divisor <= num
```

表达这个边界，避免浮点平方根。

下面的参考答案保留函数形式，并补上输入验证：

```
def check_composite(num):
    try:
        num = int(num)
    except ValueError:
        print("Not a positive integer.")
        return

    if num <= 0:
        print("Not a positive integer.")
        return

    divisor = 2

    while divisor * divisor <= num:
        if num % divisor == 0:
            print("It is composite.")
            break

        divisor += 1
    else:
        print("It is not composite.")
```

示例：

```
check_composite("1")    # 不是合数
check_composite("4")    # 是合数
check_composite("9")    # 是合数
check_composite("13")   # 不是合数
check_composite("0")    # 不是正整数
check_composite("-3")   # 不是正整数
```

这里 `return` 表示立即结束函数。若想恢复交互界面，可以在定义前加上原来的 `@interact(num="1")`，并先导入 `interact`。

这种写法只使用少量变量；候选除数的检查次数从接近 `num` 减少到接近平方根。

---

**23．原文件中有错误的质数示例**

Notebook 中出现了：

```
n = 15

for i in range(2, n):
    if n % i == 0:
        print("not prime")
        break
    else:
        print("prime")
```

它会输出：

```
prime
not prime
```

原因是：

1. 检查 `i=2`：15 不能被 2 整除，于是打印 `prime`。
2. 检查 `i=3`：15 能被 3 整除，于是打印 `not prime` 并退出。

错误在于：**没有被一个数整除，不能证明它是质数。**

这里的 `else` 属于 `if`。要等所有候选除数检查完，再宣布是质数。

修正版：

```
n = 15

if n < 2:
    print("not prime")
else:
    for i in range(2, n):
        if n % i == 0:
            print("not prime")
            break
    else:
        print("prime")
```

最后一个 `else` 与 `for` 对齐，属于循环。

---

**24．练习 11：用 `while` 判断质数，并检查边界**

题目要求：

- 质数返回 `True`。
- 其他整数返回 `False`。
- 检查 `0、1、2、负数、大质数`。
- 比较 `for` 写法是否更清晰。

参考答案，输入约定为整数：

```
def is_prime(n):
    if n < 2:
        return False

    divisor = 2

    while divisor * divisor <= n:
        if n % divisor == 0:
            return False

        divisor += 1

    return True
```

解释：

- `n < 2` 直接排除负数、`0` 和 `1`。
- 找到一个非平凡因数就返回 `False`。
- 检查完平方根范围仍没有因数，返回 `True`。
- `return` 返回结果，与只在屏幕上输出的 `print` 不同。

可以运行：

```
test_values = [-7, 0, 1, 2, 3, 4, 9, 97, 104729]

for n in test_values:
    print(n, is_prime(n))
```

预期结果：

```
-7 False
0 False
1 False
2 True
3 True
4 False
9 False
97 True
104729 True
```

与之对应的 `for` 版本：

```
import math

def is_prime_for(n):
    if n < 2:
        return False

    for divisor in range(2, math.isqrt(n) + 1):
        if n % divisor == 0:
            return False

    return True
```

`math.isqrt(n)` 返回整数平方根，避免浮点计算。

比较：

|`while` 版本|`for` 版本|
|---|---|
|需要初始化和更新除数|自动取得每个候选除数|
|平方边界直接写在条件中|用整数平方根确定范围|
|适合练习条件循环|在这个有限遍历任务中通常更简洁|

两者都只检查到平方根。这是入门试除法；数字极大时，仍可能耗时较长。

---

**25．Notebook 中的工具、占位代码和报错**

开头的准备代码：

```
import math
from ipywidgets import interact
%reload_ext divewidgets
```

|内容|用途|
|---|---|
|`import math`|导入数学模块；原文件导入了它，但主体示例未实际调用|
|`from ipywidgets import interact`|导入交互控件工具|
|`%reload_ext divewidgets`|重新加载课程使用的扩展|

文件中还出现：

|命令|在本文件中的作用|
|---|---|
|`%%hermes`|向课程环境中的 AI 工具提出问题|
|`%%flowchart`|用流程图描述循环执行过程|
|`%%pytutor`|可视化、逐步查看程序执行|
|`%%timeit`|重复测量代码耗时|

`%` 通常作用于一行，`%%` 通常作用于整个单元格。这些属于 IPython 或额外扩展；其中课程扩展命令不保证在普通 Jupyter 环境中可用。

文件中的：

```
# YOUR CODE HERE
```

是注释，表示应填写答案的位置。

```
raise NotImplementedError
```

是练习占位代码，意思是“这里尚未实现”。它会主动抛出异常，完成答案后应删除或替换。

文件还保存了两类报错：

- **`NameError: name 'interact' is not defined`**：运行交互函数时，当前内核没有定义 `interact`。先运行导入单元格；重启内核后需要重新导入。
- **`_IncompleteInputError`**：保存的错误显示当时只有 `for i in "loop":`，没有循环体。当前单元格已经为空，但旧错误仍然保留。

这也解释了为什么学习 Notebook 时，不能只看保存的输出：**代码可能修改过、单元格可能乱序执行，内核也可能重启过。应按顺序重新运行来确认。**

原文件“注意 AI 幻觉”的提醒同样适用于它自身：上面的循环转换解释和质数代码，都需要核对逻辑。

---

**26．全部练习核对表**

|编号|原文件练习|主要训练点|
|---|---|---|
|1|counting|从 1 打印到输入值，避免复制代码|
|2|infinite-loop|分析终止条件与变量变化方向|
|3|agentic loop design|遍历成绩，用条件划分等级|
|4|count down|`range` 的负步长|
|5|fractional steps|整数计数转换为 0.5 步长|
|6|star rectangle|嵌套循环、`print(end="")`|
|7|reverse string|负索引、倒序输出|
|8|continue|用条件结构替代 `continue`|
|9|else-for-loop|区分 `if` 的 `else` 与循环的 `else`|
|10|composite|改为 `while`，只检查到平方根|
|11|agentic prime checker|质数判断、返回值与边界测试|

额外内容也已覆盖：重复任务讨论、代码复制讨论、停机问题、实数不可数、C 语言循环对比、无限 `for` 挑战、迭代器机制、计时比较，以及 Notebook 的工具和保存输出问题。

建议先练熟 **计数 → `range` → 字符串遍历 → 嵌套循环 → `break/continue` → 循环 `else` → 质数判断**；迭代器机制和停机问题可以放在第二遍学习。