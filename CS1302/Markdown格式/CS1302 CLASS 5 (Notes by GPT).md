 我读完了这份 `Functions.ipynb`。它主要讲四件事：**怎样写函数、怎样复用代码、怎样使用模块、怎样为函数写说明文档**。

下面按初学者更容易理解的顺序整理，包含原笔记的例题、练习答案和需要纠正的地方。原文中的 `%%hermes` 提问等内容，我将它们作为笔记材料分析。

**阅读建议：先掌握第 1～5、7～12 部分；第 6、13 部分属于拓展，可以以后再深入。**

---

**1．函数是什么？为什么要用函数？**

函数是一段可以重复调用的代码。你可以给它输入，它执行某项任务，再把结果返回给你。

例如：

```
def increment(x):
    return x + 1
```

调用它：

```
increment(3)   # 结果是 4
increment(10)  # 结果是 11
```

你只写了一次“加 1”的逻辑，就可以处理不同的输入。

需要分清以下术语：

|术语|含义|上面的例子|
|---|---|---|
|定义函数|告诉 Python 函数怎样工作|`def increment(x): ...`|
|调用函数|让函数开始执行|`increment(3)`|
|形参 parameter|定义函数时使用的参数名称|`x`|
|实参 argument|调用时实际传入的对象|`3`|
|返回值 return value|函数交回的结果|`4`|

**定义函数不会立即执行函数体，调用时才会执行。**

原笔记用 `callable()` 判断对象能否被调用：

```
callable(callable), callable(1)
```

结果是：

```
(True, False)
```

原因：

- `callable` 本身是函数，可以写成 `callable(...)`。
- 整数 `1` 不能像函数一样调用。

这里的逗号把两个结果组成一个元组。

补充：**函数属于可调用对象，但可调用对象不一定是函数**，例如类也可以被调用。[Python 官方说明](https://docs.python.org/3/library/functions.html#callable)

---

**2．定义和调用函数的基本语法**

原笔记的第一个函数：

```
def say_hello():
    print("Hello, World!")
```

逐项解释：

|写法|含义|
|---|---|
|`def`|开始定义函数|
|`say_hello`|函数名称|
|`()`|参数列表，这里没有参数|
|`:`|后面开始函数体|
|缩进后的代码|函数要执行的操作|

调用：

```
say_hello()
```

输出：

```
Hello, World!
```

注意两点：

```
say_hello    # 指向函数本身
say_hello()  # 调用函数
```

Í即使函数没有参数，调用时也要写括号。

函数体必须缩进，通常使用四个空格：

```
def say_hello():
    print("Hello")
```

下面这样会产生缩进错误：

```
def say_hello():
print("Hello")
```

原笔记列出的正式语法还包含装饰器、类型参数等可选部分。现阶段先记住：

```
def 函数名(参数):
    函数体
```

---

**3．`print()` 和 `return` 有什么区别？**

这是整份笔记里最需要掌握的内容之一。

|对比|`print()`|`return`|
|---|---|---|
|作用|把内容显示出来|把结果交给调用者|
|能否方便地继续计算|打印的内容本身不能|返回值可以|
|是否结束当前函数|不会|会|

比较：

```
def show_increment(x):
    print(x + 1)

def get_increment(x):
    return x + 1
```

调用：

```
a = show_increment(3)
b = get_increment(3)

print(a)
print(b)
```

输出：

```
4
None
4
```

执行过程：

1. `show_increment(3)` 打印 `4`。
2. 它没有显式返回结果，所以 `a` 得到 `None`。
3. `get_increment(3)` 返回 `4`，所以 `b` 得到 `4`。

`None` 表示没有具体的结果，**不是数字 `0`，也不是字符串 `"None"`**。

普通函数正常执行到末尾时，如果没有 `return`，会返回 `None`；单独写 `return` 也会返回 `None`。[Python 官方教程](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)

原笔记的例题：

```
print(f"The return value is {say_hello()}.")
```

输出：

```
Hello, World!
The return value is None.
```

为什么有两行？

1. Python 先计算 f-string 中的 `say_hello()`。
2. `say_hello()` 自己打印第一行。
3. ==它返回 `None`==。
4. 外层 `print()` 再打印第二行。

其中：

```
f"结果是 {表达式}"
```

叫 **f-string**，会把花括号里表达式的结果放进字符串。

另外，`return` 会立即结束当前函数：

```
def example():
    return 5
    print("这里不会执行")
```

原文说“函数必须有返回值”略显绝对。更准确的理解是：**普通函数正常完成时会返回一个对象，但也可能抛出异常或者一直不结束。**

---

**4．多个参数、求值顺序和副作用**

原笔记用函数计算直角三角形斜边：

```
def length_of_hypotenuse(a, b):
    return (a ** 2 + b ** 2) ** 0.5
```

对应勾股定理：

\[ c=\sqrt{a^2+b^2} \]

语法：

- `** 2`：平方。
- `** 0.5`：开平方。
- 括号：先计算括号内部。

调用：

```
length_of_hypotenuse(1, 2)  # 约 2.236
length_of_hypotenuse(3, 4)  # 5.0
```

第二个结果是浮点数 `5.0`，因为这里使用了浮点指数。

原笔记还有：

```
print("1st input:", input(), "\n2nd input:", input())
```

假设先输入 `apple`，再输入 `banana`，最终输出：

```
1st input: apple
2nd input: banana
```

注意：**两次 `input()` 都会先完成，外层 `print()` 才开始打印。**

因此，`"1st input:"` 不会提前充当第一次输入的提示。更清楚的写法是：

```
first = input("请输入第一个内容：")
second = input("请输入第二个内容：")

print("第一个内容：", first)
print("第二个内容：", second)
```

`\n` 表示换行。

笔记还提到 **副作用 side effect**：函数除了返回值，还可能打印内容、修改列表、写文件等。

例如：

```
def say_hello():
    print("Hello")
```

这个函数的返回值是 `None`，但它产生了打印的副作用。

---

**5．作用域与参数传递：为什么函数里的 `x += 1` 没改掉外面的 `x`？**

原笔记例题：

```
def increment(x):
    x += 1

x = 3
increment(x)
print(x)
```

**结果是 `3`，不是 `4`。**

==可以把两个 `x` 理解为不同范围内的名称：==

```
函数外：x 指向整数 3
函数内：局部参数 x 最初也指向整数 3
```

执行：

```
x += 1
```

因为整数不能原地修改，这一步算出整数 `4`，再让**函数内部的名称 `x`** 指向它。外面的名称依然指向 `3`。

如果要更新外面的变量，应该返回新值，再接住它：

```
def increment(x):
    return x + 1

x = 3
x = increment(x)

print(x)  # 4
```

最值得记住的是：

> **重新给局部参数赋值，和修改参数所指对象的内容，是两回事。**

用原笔记的列表例子说明：

```
def f(lst):
    lst.append(1)
    lst = []

my_list = [0]
f(my_list)

print(my_list)
```

输出：

```
[0, 1]
```

逐步分析：

|操作|实际发生的事|外部是否看得到|
|---|---|---|
|`lst.append(1)`|修改同一个列表的内容|看得到|
|`lst = []`|让局部名称指向另一个列表|外部变量不受影响|

常见对象的区别：

|不可变对象|可变对象|
|---|---|
|整数 `int`|列表 `list`|
|浮点数 `float`|字典 `dict`|
|字符串 `str`|集合 `set`|
|元组 `tuple`||

注意：元组不可变指的是它自身的元素引用不能替换；如果元素是列表，列表内部仍然可以修改。

**练习：修复平均分函数**

原代码：

```
def calculate_average(scores):
    total = sum(scores)
    average = total / count
    return average
```

问题是：`count` 没有定义。如果外部也没有这个名称，会产生：

```
NameError
```

原笔记把它解释为“局部变量定义前被使用”，不够准确：这段代码根本没有给 `count` 赋值。

修正：

```
def calculate_average(scores):
    count = len(scores)

    if count == 0:
        raise ValueError("成绩列表不能为空")

    total = sum(scores)
    return total / count
```

例子：

```
calculate_average([80, 90, 100])  # 90.0
```

涉及的知识点：

- `sum(scores)`：计算总和。
- `len(scores)`：计算元素数量。
- `raise ValueError(...)`：主动报告输入值不合适。
- 空列表需要明确处理，否则会出现除以零的问题。

这里假设 `scores` 是列表等支持 `len()` 的序列。

**拓展：Python、C、C++、Java 的参数传递**

|语言/方式|初学者可以怎样理解|
|---|---|
|C 的普通参数|传入值的副本|
|C 的指针参数|指针本身按值传递，可以通过指针修改所指数据|
|C++ 的引用参数 `&`|参数可以成为调用者对象的别名|
|Python|局部参数绑定到传入的对象，常称为对象共享传递|
|Java|始终按值传递；对象参数传递的是引用值的副本|

原笔记的 C++ 例子：

```
void increment(auto &x) {
    x += 1;
}
```

这里的 `&` 使函数能修改调用者的整数。

对于 Java，不能简单说“对象按引用传递”；官方说明明确区分了修改对象内容和重新给参数赋值。[Oracle 官方说明](https://docs.oracle.com/javase/tutorial/java/javaOO/arguments.html)

---

**6．函数也是对象：一等公民、`lambda` 和函数式例题**

“一等公民”听起来复杂，实际就是：**函数也可以像其他对象一样，被赋值、被传入、被返回。**

① 把函数赋给变量：

```
def increment(x):
    return x + 1

f = increment

print(f(3))  # 4
```

这里没有写 `increment()`，因为我们要保存函数本身。

② 把函数传给另一个函数：

```
def apply(func, value):
    return func(value)

print(apply(increment, 3))  # 4
```

③ 返回一个函数：

```
def get_function():
    return increment

f = get_function()
print(f(3))  # 4
```

接受函数或返回函数的函数，通常叫 **高阶函数**。

**原笔记例题：恒等函数**

```
def i(x):
    return x

i(i) == i and i.__name__ == "i"
```

结果是：

```
True
```

分析：

- `i(x)` 返回传入的对象。
- `i(i)` 把函数 `i` 自己传进去，所以又返回函数 `i`。
- `i.__name__` 是函数的名称，即 `"i"`。
- `and` 要求左右两个判断都为真。

这个例子也说明：函数的输入和返回值不局限于数字。

**`lambda`：简短的匿名函数**

```
lambda x: x + 1
```

可以理解为：

```
def 某个函数(x):
    return x + 1
```

例如：

```
f = lambda x: x + 1
print(f(3))  # 4
```

基本形式：

```
lambda 参数: 表达式
```

它只能包含一个表达式，并自动返回该表达式的结果。复杂逻辑通常用 `def` 更清楚。

原笔记：

```
(i := lambda x: x)(i) == i and i.__name__ == "<lambda>"
```

结果也是 `True`。

拆开后更容易懂：

```
i = lambda x: x

print(i(i) == i)              # True
print(i.__name__ == "<lambda>")  # True
```

其中：

- `:=` 是赋值表达式，也叫海象运算符。
- 它在表达式内部完成赋值，并产生被赋的值。
- `lambda` 创建的函数，其 `__name__` 通常是 `"<lambda>"`。
- 给它赋一个变量名，不会改变这个属性。

原笔记说冒号后“不能换行”过于绝对。真正限制是：**冒号后必须是表达式，不能像 `def` 那样接一个缩进语句块**；在括号等允许续行的环境中，表达式可以跨行。

**原笔记例题：用函数表示真假**

```
def true(x, y):
    return x

def false(x, y):
    return y

def ifthenelse(b, x, y):
    return b(x, y)

print(ifthenelse(true, "A", "B"))
print(ifthenelse(false, "A", "B"))
```

输出：

```
A
B
```

这里：

- `true` 是“选第一个”的函数。
- `false` 是“选第二个”的函数。
- `ifthenelse` 根据传入的函数完成选择。

它们不是 Python 内置的 `True` 和 `False`，只是作者命名的函数。

还有一个重要区别：调用这个函数前，`x`、`y` 两个实参都会求值。它没有普通 `if` 只执行一个分支的效果。

---

**7．代码复用与完全平方数：这份笔记的核心综合例题**

完全平方数是某个整数的平方，例如：

```
0、1、4、9、16、25……
```

原笔记：

```
for i in range(10):
    print(i ** 2)
```

输出：

```
0
1
4
9
16
25
36
49
64
81
```

`range(10)` 产生 `0` 到 `9`，**不包含 `10`**。

练习要求编写：

```
is_perfect_square(n)
```

如果 `n` 是完全平方数，返回 `True`，否则返回 `False`。

原测试：

```
assert is_perfect_square(10**2)
assert not is_perfect_square(10**2 + 1)

assert is_perfect_square(10**10)
assert not is_perfect_square(10**10 + 1)

assert is_perfect_square(10**100)
assert not is_perfect_square(10**100 + 1)
```

它们检查两件事：

1. 大整数的平方必须判断正确。
2. 平方数加 `1`，不能被误判。

`assert` 的意思是“检查这个条件应该成立”：

```
assert 条件
```

- 条件为真：继续执行。
- 条件为假：抛出 `AssertionError`。

`assert not ...` 则要求后面的结果为假。

原练习中的：

```
raise NotImplementedError
```

只是“尚未实现”的占位代码，需要替换成实际逻辑。

**方案一：暴力枚举**

原代码：

```
def is_perfect_square(n):
    for i in range(n):
        if i ** 2 == n:
            return True
```

思路是依次尝试：

```
0²、1²、2²、3²……
```

但它有三个问题：

1. `0`、`1` 都是完全平方数，这段代码却返回 `None`。
2. 没找到时没有 `return False`，也会返回 `None`。
3. 处理大整数非常慢。

虽然 `None` 在条件判断中是假值，某些测试仍可能通过，但函数没有满足“返回布尔值”的清楚约定。

更完整的枚举版：

```
def is_perfect_square(n):
    if n < 0:
        return False

    i = 0

    while i * i <= n:
        if i * i == n:
            return True
        i += 1

    return False
```

它只需要搜索到平方根附近，但面对 `10**100`，依然慢得无法实用。

原文说检查 `10**10` 要遍历 `10**10` 个数，也不准确：这是一个平方数，原循环会在 `i = 10**5` 时返回。**对于找不到答案的输入，原循环才会一直检查到接近 `n`。**

**方案二：浮点开平方**

原代码：

```
def is_perfect_square(n):
    return n == int(n ** 0.5) ** 2
```
**关键：int取整**
数学依据是：对非负整数 `n`，

$[ n\text{ 是完全平方数} \iff \left\lfloor\sqrt n\right\rfloor^2=n \]$

例如：

```
n = 16 → 平方根 4 → 4² = 16 → True
n = 17 → 平方根约 4.123 → 取整数 4 → 4² ≠ 17 → False
```

问题是：

> **`n ** 0.5` 使用浮点计算，大整数（如10*1000可能损失精度。**

对于：

```
n = 10 ** 100
```

正确平方根是：

```
10 ** 50
```

但浮点开平方再转整数，不一定得到这个精确结果。

`int()` 只是把已经算出的值转成整数，不能恢复丢失的精度。更大的输入还可能遇到浮点范围限制。

**方案三：用 `math.isclose()`**

原代码：

```
def is_perfect_square(n):
    return math.isclose(n, int(n ** 0.5) ** 2)
```

`isclose()` 判断两个数是否足够接近，而完全平方数要求的是精确相等。

例如：

```
math.isclose(10**10 + 1, 10**10)
```

结果是：

```
True
```

但：

```
10**10 + 1
```

不是完全平方数。

所以，不能用近似相等修复这个精确整数判断。

**方案四：使用 `math.isqrt()`——推荐答案**

```
import math

def is_perfect_square(n):
    if n < 0:
        return False

    root = math.isqrt(n)
    return root * root == n
```

`math.isqrt(n)` 精确返回非负整数的平方根向下取整值：

```
math.isqrt(16)  # 4
math.isqrt(17)  # 4
math.isqrt(24)  # 4
math.isqrt(25)  # 5
```

它使用整数计算，避免浮点开平方的精度问题。[Python 官方说明](https://docs.python.org/3/library/math.html#math.isqrt)

补充边界测试：

```
assert is_perfect_square(0)
assert is_perfect_square(1)
assert is_perfect_square(4)
assert not is_perfect_square(2)
assert not is_perfect_square(-1)
```

这里假设输入 `n` 是整数。

我运行了这个修正版：**它通过了原笔记的六个测试，以及以上边界测试。**

这道例题真正想说明的是：

> 编程既要选择正确的计算方法，也要懂得复用可靠的现成工具。

---

**8．二分查找、超时和装饰器**

**二分查找整数平方根**

原笔记给出的算法：

```
def integer_sqrt(n):
    if n < 0:
        raise ValueError("n 必须是非负整数")

    lo, hi = 0, n

    while lo <= hi:
        mid = (lo + hi) // 2

        if mid * mid <= n:
            lo = mid + 1
        else:
            hi = mid - 1

    return hi
```

目标是找最大的整数 `r`，使：

\[ r^2 \le n \]

变量含义：

|变量|含义|
|---|---|
|`lo`|搜索区间下界|
|`hi`|搜索区间上界|
|`mid`|区间中间的整数|
|`//`|向下取整的除法|

以 `n = 17` 为例：

|`lo`|`hi`|`mid`|判断|更新|
|---|---|---|---|---|
|0|17|8|`64 > 17`|`hi = 7`|
|0|7|3|`9 <= 17`|`lo = 4`|
|4|7|5|`25 > 17`|`hi = 4`|
|4|4|4|`16 <= 17`|`lo = 5`|

此时 `lo > hi`，结束，返回 `hi = 4`。

为什么比枚举快？因为每一步都会排除大约一半的候选范围。

我把这个实现与 `math.isqrt()` 对照检查了 `0～999`，结果一致。

**超时 timeout**

笔记用第三方包：

```
from wrapt_timeout_decorator import timeout
```

然后：

```
duration = 5

@timeout(duration)
def test():
    ...
```

想表达的是：给测试设置 5 秒时间限制，避免慢算法一直运行。

需要注意：

- 超时只是限制等待时间，不会让算法变快。
- 笔记把 `input()` 放在被计时的函数内部，等待用户输入也可能占用时间。
- 第三方超时工具的实际行为还与平台和配置有关。

**装饰器 decorator**

```
@timeout(5)
def test():
    ...
```

可以近似理解为：

```
def test():
    ...

test = timeout(5)(test)
```

也就是：把原函数交给另一个工具处理，再得到一个增加了功能的函数。

现在先理解“给函数添加额外行为”即可，后面再学习怎样自己写装饰器。

---

**9．模块、包、安装工具：这些词有什么区别？**

|名词|初学者理解|
|---|---|
|模块 module|可以导入的一组 Python 代码；常见形式是 `.py` 文件|
|包 package|可以组织子模块、子包的模块|
|标准库|Python 随附的工具，如 `math`、`sys`|
|第三方包|额外安装的工具，如 `matplotlib`、`cowsay`|
|PyPI|发布和查找 Python 分发包的平台|
|pip|安装和管理 Python 分发包的工具|

例如：

```
import math
```

`math` 是标准库模块，通常不需要另行安装。

而：

```
import cowsay
```

如果没有安装对应包，就会产生导入错误。

**`pip list`**

Notebook 中：

```
%pip list
```

查看当前环境中已安装的分发包及版本。

原笔记说它能列出“所有可用模块”，不准确。它不会完整列出标准库、本地 `.py` 文件等所有可导入模块。

**`pip show`**

```
%pip show jupyter-ai-hermes
```

查看指定分发包的版本、安装位置、依赖等信息。

注意：安装时使用的分发包名称，不一定等于 `import` 时使用的名称。

**`sys.path`**

```
import sys
print(sys.path)
```

它是模块搜索路径列表，影响 Python 去哪里寻找模块。

如果某个自定义模块不在相关搜索位置，导入就可能失败。[Python 模块教程](https://docs.python.org/3/tutorial/modules.html)

**安装和使用 `cowsay`**

原笔记：

```
if not input("Execute? [Y/n]").lower() == "n":
    %pip install cowsay
```

更直观的理解是：

```
answer = input("Execute? [Y/n]").lower()

if answer != "n":
    # 执行安装
    ...
```

`.lower()` 把字符串转成小写。因此输入 `"N"` 和 `"n"` 都表示不执行；原代码中其他输入都会执行安装。

安装后：

```
import cowsay

cowsay.cow("Hello, Python!")
```

它会用文字画出一头说话的牛。

`pip` 常被解释为递归缩写 **Pip Installs Packages**。

**Conda 和 uv**

笔记还介绍了：

- Conda 可以管理环境，并安装 Python 包及其他软件。
- uv 是一个与 Python 项目、依赖和环境管理有关的工具。
- 不同环境可以使用不同的包和版本。

原文说重启 Jupyter 后安装内容会消失，这是其特定容器环境的情况，**不是所有 Jupyter 都会这样**。

是否保留取决于安装位置和存储是否持久化；仅创建环境，不保证它一定保存在持久存储上。

---

**10．导入模块的四种方式与名称冲突**

**方式一：导入模块**

```
import math

print(math.sqrt(16))  # 4.0
```

优点是能清楚看出函数来源。

**方式二：只导入需要的名称**

```
from math import ceil, log10

print(ceil(2.3))    # 3
print(log10(100))   # 2.0
```

其中：

- `ceil()`：向上取整。
- `log10()`：以 10 为底的对数。

**原笔记例题：计算整数位数——公式需要纠正**

原代码：

```
x = 1234
print(ceil(log10(x)))
```

这个例子得到 `4`，但不能作为通用公式：

|`x`|`ceil(log10(x))`|实际位数|
|---|---|---|
|1|0|1|
|10|1|2|
|100|2|3|
|1234|4|4|

对正整数，数学公式应为：

\[ \lfloor\log_{10}(x)\rfloor+1 \]

但用浮点对数实现时，仍需考虑精度。

对普通大小的整数，初学者用下面的写法更直接：

```
x = 1234
digits = len(str(x))

print(digits)  # 4
```

如果把负号排除、把 `0` 视为一位：

```
digits = len(str(abs(x)))
```

处理极端大整数时，还需考虑 Python 对十进制字符串转换的长度限制。

**方式三：使用别名**

```
import math as m

print(m.sqrt(16))
```

或者：

```
from math import pow as fpow

print(fpow(2, 2))  # 4.0
print(pow(2, 2))   # 4
```

别名只是换一个名称，不会改变函数本身。

**方式四：通配符导入**

```
from math import *
```

它把很多名称直接放进当前命名空间，容易覆盖已有名称。

一般来说，`*` 导入哪些名称还受模块的 `__all__` 控制；没有 `__all__` 时，通常排除下划线开头的名称。

**原笔记例题：两个 `pow` 的冲突**

Python 内置：

```
pow(-1, 2)      # 1
pow(-1, 0.5)    # 约为 1j，即复数
```

`math` 模块中的：

```
math.pow(-1, 2)    # 1.0
math.pow(-1, 0.5)  # ValueError
```

因此：

```
from math import *
```

会让当前名称 `pow` 指向 `math.pow`，改变后续代码的行为。

原笔记相应代码在干净环境中的输出依次是：

```
1
0.00+1.00j
1.0
```

随后在最后一次开平方时报错。

更清楚的写法：

```
import math
import builtins

print(math.pow(2, 2))      # 4.0
print(builtins.pow(2, 2))  # 4
```

**练习：模块别名被循环变量覆盖**

原代码：

```
import math as m

for m in range(5):
    m.pow(m, 2)
```

问题：进入循环后，`m` 被赋值为整数 `0`，不再指向 `math` 模块。

因此第一轮就会出现：

```
AttributeError: 'int' object has no attribute 'pow'
```

修正：

```
import math as m

for number in range(5):
    print(m.pow(number, 2))
```

输出：

```
0.0
1.0
4.0
9.0
16.0
```

不要让循环变量或普通变量与模块、函数使用同一个名称。

---

**11．内置函数、`dir()`、`help()` 与绘图例题**

**内置函数来自哪里？**

常见内置工具：

```
print()
len()
sum()
input()
dir()
help()
```

可以直接使用。

需要明确访问内置模块时，推荐：

```
import builtins

builtins.print("Hello")
```

原笔记使用了：

```
__builtins__.print(...)
```

但 `__builtins__` 是实现细节，在某些环境里可能是字典。明确导入 `builtins` 更稳妥。[Python 官方说明](https://docs.python.org/3/library/builtins.html)

原文还需要修正：

- 模块名称是 `builtins`，不是 `buildins`。
- `__builtin__` 是 Python 2 的名称，不应当作 Python 3 的通用写法。
- 用户自己定义的函数也有所属模块，交互环境中通常是 `__main__`；不代表所有函数都来自 `builtins`。

函数属性：

```
print.__name__    # 'print'
print.__module__  # 'builtins'
```

**`dir()`**

```
dir(math)
```

列出 `math` 对象的属性名称，方便查看它提供哪些工具。

查看内置名称：

```
import builtins
print(dir(builtins))
```

原练习问：

```
print(dir())
```

答案：**不传参数时，`dir()` 返回当前局部作用域中的名称列表。**

在 notebook 顶层，会看到此前定义的变量、函数、导入的模块，以及一些交互环境名称。因此输出取决于你之前运行了什么。

严格地说，是 `dir()` 返回列表，外层 `print()` 把列表显示出来。[Python 官方说明](https://docs.python.org/3/library/functions.html#dir)

**`help()`**

```
help(math.isqrt)
help(increment)
help(help)
```

用于查看对象的帮助信息，包括函数的调用形式和文档字符串等。

Notebook 中还可以写：

```
dir?
```

这是 IPython 的帮助语法，不能直接当作普通 `.py` 文件代码使用。

**原笔记绘图例题**

```
import matplotlib.pyplot as plt

plt.stem([4, 3, 2, 1])
plt.ylabel(r"$x_n$")
plt.xlabel(r"$n$")
plt.title("A sequence of numbers")
plt.show()
```

含义：

|代码|作用|
|---|---|
|`import matplotlib.pyplot as plt`|导入绘图子模块并设置简称|
|`plt.stem(...)`|画离散序列的茎状图|
|`ylabel(...)`|设置纵轴标签|
|`xlabel(...)`|设置横轴标签|
|`title(...)`|设置标题|
|`show()`|显示图像|

图中的序列是：

```
n:    0  1  2  3
x_n:  4  3  2  1
```

其中：

- `r"..."` 是原始字符串，方便书写含反斜杠的数学表达式。
- `$...$` 让 Matplotlib 按数学公式方式显示文字。
- `x_n` 中的 `_n` 表示下标。

原笔记先写完整名称 `matplotlib.pyplot`，再改成 `plt`，就是在展示别名如何减少重复书写。

---

**12．文档字符串、注释和类型提示**

**文档字符串 docstring**

```
def increment(x):
    """Return x increased by 1."""
    return x + 1
```

函数体开头的字符串会成为函数的文档字符串：

```
help(increment)
print(increment.__doc__)
```

通常用三引号，方便写多行。

例如：

```
def increment(x):
    """Return x increased by 1.

    Parameters
    ----------
    x : int or float
        The input number.

    Returns
    -------
    int or float
        The input number plus one.
    """
    return x + 1
```

好的文档应告诉使用者：

- 函数做什么。
- 参数是什么、有什么要求。
- 返回什么。
- 哪些情况下会报错。

原笔记的 NumPy 风格使用 `Parameters`、`Returns` 等部分；Google 风格常用 `Args:`、`Returns:`。它们都是组织说明文字的方式。

PEP 257 提供文档字符串的通用约定。

**注释 `#`**

```
# 检查整数平方根的平方，避免浮点误差
return root * root == n
```

注释主要帮助阅读和维护源代码。`help()` 不会把这些注释当作函数说明显示出来。

可以这样区分：

|写法|主要回答|
|---|---|
|docstring|“这个函数怎样使用？”|
|注释|“这段代码为什么这样实现？”|

**类型提示 type hints**

原笔记：

```
def increment(x: float) -> float:
    return x + 1
```

含义：

- `x: float`：提示参数预期是浮点数。
- `-> float`：提示返回值预期是浮点数。

**类型提示不会自动转换数据，也不会由 Python 解释器自动强制检查。**[Python 官方说明](https://docs.python.org/3/library/typing.html)

例如：

```
increment(3)      # 得到整数 4
increment(3.5)    # 得到浮点数 4.5
increment("3")    # TypeError
```

原笔记例题：

```
def increment_user_input():
    return increment(input())
```

定义这个函数时不会报错，因为函数体尚未执行。

但是调用：

```
increment_user_input()
```

即使输入 `3`，`input()` 得到的仍是字符串 `"3"`。接下来：

```
"3" + 1
```

会产生 `TypeError`。

所以原代码注释中的“不会报错”容易误导。准确说法是：**不会因为类型提示本身报错，但函数体的操作会报错。**

正确写法：

```
def increment_user_input():
    text = input("请输入一个数字：")
    number = float(text)
    return increment(number)
```

如果只接受整数：

```
number = int(text)
```

输入不能转换的文字，如 `"hello"`，则转换时会产生 `ValueError`。

笔记提到的工具也要区分：

- **mypy**：主要做静态类型检查。
- **Pydantic**：主要做运行时数据验证，也可能按规则转换数据。

它们的工作方式不同。

---

**13．剩余拓展：回文、lambda 演算、牛顿法、发布包和文档工具**

这些内容也出现在笔记里，但难度超过函数入门。

**练习：判断回文字符串**

回文是正着读、反着读都相同的字符串：

```
level
radar
```

原题要求关注空字符串、单字符和 `"Racecar"`。

因为题目没有明确大小写规则，这里采用：**忽略大小写，但保留空格和标点。**

```
def is_palindrome(s):
    normalized = s.casefold()
    return normalized == normalized[::-1]
```

测试：

```
assert is_palindrome("")
assert is_palindrome("a")
assert is_palindrome("Racecar")
assert is_palindrome("level")
assert not is_palindrome("python")
```

解释：

- `.casefold()`：适合做不区分大小写的字符串比较。
- `s[::-1]`：把字符串反转。
- `==`：检查正向和反向是否相同。

空字符串在这一定义下是回文。

如果题目还要求忽略标点和空格，就需要再清洗字符串；那属于额外规则，不能默认添加。

**lambda 演算与“用函数表示计算”**

原笔记介绍了 Alonzo Church 和 lambda 演算。

现在只需理解：

- `lambda` 的名称来自数学中的函数抽象记号。
- 函数可以作为输入、输出，也可以表达选择和递归。
- 图灵完备表示一种计算系统具有表达一般可计算过程的能力。

笔记关于 Church 为什么选择 `λ` 的部分列出了不同历史解释。这不影响 Python 的使用，不必把某个故事当作必须记忆的结论。

**用 lambda 产生不断递归**

原笔记给出 Z 组合子：

```
Z = lambda f: (
    lambda x: f(lambda *args: x(x)(*args))
)(
    lambda x: f(lambda *args: x(x)(*args))
)
```

再调用：

```
Z(lambda f: lambda: f())()
```

它通过自我应用产生递归调用，其中 `*args` 用于接收并转交位置参数。

需要纠正：**这在普通 Python 中不会永远运行，通常会达到递归深度限制并产生 `RecursionError`。**

因此，这是递归和函数式表达的理论演示，不是实际编写无限循环的推荐方式。也不必为了学习而执行它。

另外，“lambda 没有名字，所以不能递归”不完全准确。把它绑定到一个名称之后，也可以通过那个名称递归；组合子展示的是更特别的构造方法。

**其他语言的一等函数**

原笔记这一部分的表述比较武断：

- C 有函数指针，可以用它们保存、传入和返回可调用目标。
- 支持一等函数，不必然要求堆分配或垃圾回收。
- 没有闭包，不等于无法传递函数。
- MATLAB 的函数句柄可以存入变量、作为参数传递，也支持匿名函数。[MathWorks 官方说明](https://www.mathworks.com/help/matlab/matlab_prog/creating-a-function-handle.html)

对于 COBOL、Fortran 等语言，还需要区分版本和具体功能。现阶段记住 Python 的三种用法即可：**赋值、传入、返回。**

**`math.isqrt()` 与牛顿法**

平方根的牛顿迭代形式是：

$x_{\text{new}}=\frac{x+n/x}{2}$

纯整数版本可以使用：

```
new_x = (x + n // x) // 2
```

CPython 的实现采用更精细的自适应精度方法：先利用较少的位获得近似，再逐步增加所处理的位数，最后得到精确整数结果。[CPython 源码](https://raw.githubusercontent.com/python/cpython/main/Modules/mathmodule.c)

原笔记有两处不能直接照记：

1. “降到真实平方根以下后仍单调下降”不正确。
2. 不能仅凭牛顿法就断言“从 `n` 开始，所有情况都只需 `O(log log n)` 次迭代”；初始估计和具体实现很重要。

入门阶段掌握 `math.isqrt()` 的用途，比记住内部算法更有价值。

**标准库与底层实现**

原笔记还说：`math` 中许多函数是平台 C 数学库的包装。

这说明代码复用可以有多层：

```
你的程序 → Python 模块 → 底层实现
```

但不能因此认为每个 `math` 函数都用同一种算法。笔记提到的 CORDIC 属于额外算法背景，不是判断 Python 所有数学函数实现方式的依据。

是否可以在作业中用标准库，**以题目要求为准**：

- 题目要求实现二分查找：自己写算法。
- 题目要求判断完全平方数且允许标准库：可以使用 `math.isqrt()`。

原文“几乎所有作业都鼓励标准库”过于笼统。

**发布 Python 包到 PyPI**

笔记给出的主流程可以整理为：

```
组织代码
→ 编写项目配置
→ 构建分发文件
→ 先测试发布
→ 正式发布
```

关键文件和产物：

|名称|用途|
|---|---|
|`pyproject.toml`|构建配置及项目元数据|
|`README.md`|项目说明|
|`LICENSE`|许可说明|
|`.whl`|wheel 分发文件|
|`.tar.gz`|源码分发文件|

常见命令：

```
python -m pip install build twine
python -m build
python -m twine check dist/*
python -m twine upload --repository testpypi dist/*
```

正式上传对应：

```
python -m twine upload dist/*
```

原笔记的 TestPyPI 命令写成 `dist/`，应指定其中的分发文件，例如 `dist/*`。认证应按 PyPI 当前流程使用 API token 或适用的可信发布机制，不能照着普通账户密码的旧描述操作。[官方打包教程](https://packaging.python.org/en/latest/tutorials/packaging-projects/)

这里只是在解释笔记，没有进行安装或发布。

**Sphinx、JupyterLite 和 nbdev**

|工具|用途|
|---|---|
|Sphinx|把说明页面和 docstring 构建为文档网站|
|JupyterLite|在浏览器中提供 notebook 环境|
|nbdev|围绕 notebook 开发代码并生成文档|

Sphinx 的主要步骤：

1. 创建文档项目。
2. 配置扩展和模块搜索路径。
3. 编写页面。
4. 构建 HTML。

笔记提到的扩展：

- `autodoc`：从对象的 docstring 生成 API 文档。
- `napoleon`：处理 NumPy、Google 风格的 docstring。
- `myst_parser`：支持 MyST Markdown。

JupyterLite 可以用于可交互的网页演示，但其内核、扩展和可用包需要相应配置，**不是任意 notebook 都能原样放进去运行**。[JupyterLite 官方入门](https://jupyterlite.readthedocs.io/en/stable/quickstart/deploy.html)

---

**14．怎样在自己的环境中读和运行这份 notebook？**

这份笔记混用了普通 Python、IPython 语法和特定扩展。

|写法|含义|
|---|---|
|`%pip ...`|IPython 的包管理命令|
|`%matplotlib widget`|选择交互绘图后端，需要相应支持|
|`%%pytutor`|特定扩展提供的代码可视化|
|`%%cpptutor`|特定扩展提供的 C++ 演示|
|`%%hermes`|特定扩展提供的 AI 提问功能|
|`dir?`|IPython 的帮助查询语法|

这些不能直接复制进普通 `.py` 文件运行。

开头还有：

```
import ROOT
```

`ROOT` 不是 Python 标准库。后面列出的主要函数例题没有直接使用它；如果没有安装，它可能让开头那个单元格提前报错。

另外，notebook 会保留运行状态。例如本笔记反复重新定义：

```
increment
is_perfect_square
```

**后运行的定义会覆盖前面的同名定义。**

之前运行过：

```
from math import *
```

也会影响后面的 `pow`。

所以，如果运行结果与你预想的不同，需要检查：

- 哪些单元格已经执行。
- 哪个函数定义目前有效。
- 某个名称是否被覆盖。
- 是否需要重启内核，按顺序重新运行。

---

**15．复习时用这张表检查自己**

|你应该能回答的问题|关键答案|
|---|---|
|`f` 与 `f()` 有什么区别？|函数本身与调用函数|
|`print()` 与 `return` 有什么区别？|显示内容与交回结果|
|没有显式 `return` 会怎样？|普通函数正常结束时返回 `None`|
|参数 `x` 与外面的 `x` 是同一个名称吗？|属于不同作用域|
|修改列表为什么能影响外部？|参数与外部名称指向同一个列表|
|`lambda` 能写什么？|一个表达式，并返回它的结果|
|为什么大整数开平方可能失败？|浮点精度有限|
|怎样精确判断完全平方数？|`math.isqrt(n)` 后再平方比较|
|`dir()` 不带参数返回什么？|当前局部作用域中的名称列表|
|`input()` 返回什么？|字符串|
|类型提示会把字符串转成数字吗？|不会|
|为什么少用 `from ... import *`？|容易发生名称覆盖|
|`help()` 展示哪些函数说明？|docstring 等帮助信息|

建议你先亲手完成四个练习：**写一个返回结果的函数、修复平均分函数、预测列表参数的修改结果、实现完全平方数判断**。这四题能把笔记最重要的知识串起来。