## 真值与假值
```
q = a / b if b else "undefined"
```
**if b的意思是？**
- Python中0, False, None, 空字符串""等都会被当作假
- 非零数字（包括负数）会被当作真

## format()的作用
- **作用：把值填入字符串里的{}占位符，生成一个新的字符串**
  （可以理解为”填空“）
例如：

```
"我叫{}，今年{}岁".format("小明", 18)
```

得到：

```
我叫小明，今年18岁
```

你选中的代码里：

```
"a:{}, b:{}, a*b:{}, a/b:{}".format(a, b, a * b, a / b)
```

四个 `{}` 会**按顺序**填入 `a`、`b`、`a * b` 和 `a / b` 的值。当 `a = 1`、`b = 2` 时，生成：

```
a:1, b:2, a*b:2, a/b:0.5
```

这里字符串中的 `a*b:` 只是显示的文字；真正的乘法由 `.format(...)` 括号里的 `a * b` 计算。

**`format()` 负责生成字符串，外面的 `print()` 负责把它打印出来。**
## 运算符优先级
https://docs.python.org/3/reference/expressions.html#operator-precedence

## True False在Python中可被当作？
- true可被视作1
- false可被视作0
**理解下面的代码，它的结果应该是？**
```
2.0 == 2 > 1, (2.0 == 2) > 1, 2.0 == (2 > 1)
```

```
1 <= 2 < 3 != 4, (1 <= 2) < (3 != 4)
```

## 字母在python中可被视作？
- 参考ASCII对照表
- e.g. A被视作65
     而
     a被视作97

**e.g.理解下面的代码：
```
 '"aBcd" < "abd"'
```
输出是：

```
True
```

字符串会从左到右逐个字符比较：

```
"aBcd" < "abd"
```

第一个字符都是 `"a"`，继续比较第二个字符：

```
"B" < "b"  # True
```

因为在 Python 的字符编码顺序中，大写字母 `B` 排在小写字母 `b` 前面，所以整个比较结果是 `True`。

## 科学计数法
`1e-9` 是科学计数法，表示：

\[ 1 \times 10^{-9}=0.000000001 \]

其中：

- `e` 表示“乘以 10 的幂”
- `-9` 表示小数点向左移动 9 位

在选中的代码里：

```
abs_tol = 1e-9
```

意思是把允许的绝对误差设为 `0.000000001`。

因此：

```
y - abs_tol <= x <= y + abs_tol
```

是在检查 `x` 是否处于 `y ± 0.000000001` 的范围内。也可以写成：

```
abs(x - y) <= 1e-9
```

类似地：

```
1e3   # 1000
1e-2  # 0.01
2.5e4 # 25000
```

## 绝对值函数
abs()
...

## 如何比较三个数的大小？
```
def sort_three_values(x, y, z):
    if x <= y <= z:
        print(x, y, z)
    elif x <= z <= y:
        print(x, z, y)
    elif y <= x <= z:
        print(y, x, z)
    elif y <= z <= x:
        print(y, z, x)
    elif z <= x <= y:
        print(z, x, y)
    else:
        print(z, y, x)


test_sort_three_values()
```
or：
```
def sort_three_values(x, y, z):
    if x > y:
        x, y = y, x
```

## and / or / not
....
- **not**的意思是“非”，等于一个反义词
  例如
```
not True  #输出结果为False
not False #输出结果为True
```

- **and**的意思是“和”，要求左右两边条件都必须为真，才可以是真
  只要其中有一个为假 那么它的输出就是假
- **or**的意思是“与”，左右两边只要有一个为真就为真

**三个逻辑运算符的优先级分别为
==not  > and > or==**

==例如==
```
not True and True or False
#以上相当于
#((not True) and True) or False = (False and True) or False = False
```



<img src="assets/69272cb41175dbd19e7ab3b3.png" alt="" width="700">

***注意：
`a or b`
并不一定返回 `True` 或 `False`。
它的规则更准确地说是：
> 如果 `A` 是 True，返回 `A`；  
> 如果 `A` 是 False，返回 `B`。***

![](assets/9579d0dc451b604d9fe7455a.png)

![](assets/0e4b7a41510ef9b0e95b5f4d.png)