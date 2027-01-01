# Ch01 Introduction to Computer Programming
## 输入与输出

- 输出: print()
- 输入: input()
- 输入整数: int(input())
- **f-string:** 
  ``` python
  name = input()
  print (f"My name is {name}")
  ```
  注意: 字母f要在print的括号内，想要替换的变量加上花括号
- **.format**:
  ``` python
  print("name:{},age:{}".format("Henry",18))
  ```
  注意：使用花括号作为占位符，通过.format(传入对应的值)
 - , end=
 - ```python
   print("HELLO", end = "")
   print("WORLD", end = "")
   ```
   上面代码输出为HELLOWORLD
   因为print函数默认end = “\n"
   意味着他会自动换行 而end =”“就能使print函数不换行


# Ch02 Values, Variables, Expressions, and Arithmetic
## 1. 字符串相加与数字相加
```python
num1 = input("input first")
num2 = input("input second")
print(num1 + num2)
```
依次输出12 ， 34 打印结果为1234
```python
num1 = float(input("input first"))
num2 = float(input("input second"))
print(num1 + num2)
```
依次输出12 ， 34 打印结果为46.0
注意：
**用加号连接默认没有空格**
如果字符串与数字之间用+号连接 会显示type error

## 2. print函数的一些其他用法

- **区分print()的输出和返回值**
```python
print("hello",print("world"))
```
输出结果为：
```
world
hello None
```
原理：
内层函数先打印world并换行
内层函数打印并换行结束后 ==返回值为None==
故在外层函数中会打印hello None

- **用三个双引号可以实现打印换行**
  ```python
  print("""1
  2
  3""")
  ```
输出
```
1
2
3
```

- **sep=**
  ```python
  print("a", "b")
  ```
输出
```
a b
```
因为`print()` 默认使用空格作为多个参数之间的分隔符，即 `sep=" "`
（逗号默认代表敲一格空格）

如果
```python
print("a", "b", sep="\n")
```
那么 这里的逗号则代表敲一格回车 即\n的作用

## 3. 变量赋值

变量赋值用=号
检查是否相等用==

==**交换变量**==
```python
x = 3
y = 5
x, y = y, x
print(x, y)
```
结果为
`5 3`

## 4. 字符串与转义字符
```python
print("Hello\nworld.")
```
结果为
```
Hello
world
```
而
```python
print("Hello\\nworld.")
```
多加了一个反斜杠
结果就为
```
Hello\nworld
```


## ==🟡5.七个算术运算符（不要记错）==

| 运算符  | 含义     | 示例        | 结果         |
| ---- | ------ | --------- | ---------- |
| `+`  | 加法     | `10 + 3`  | `13`       |
| `-`  | 减法     | `10 - 3`  | `7`        |
| `*`  | 乘法     | `10 * 3`  | `30`       |
| `/`  | 普通除法   | `10 / 3`  | `3.333...` |
| `//` | 向下取整除法 | `10 // 3` | `3`        |
| `%`  | 取模     | `10 % 3`  | `1`        |
| `**` | 乘方     | `10 ** 3` | `1000`     |
**注意:**
1. / 和 // 的数值可能相同 但是他们的类型可能不同
   比如
   8 / 2 输出4.0
   但是
   8//2 输出4
2. //是==**向下取整**== 而不只是剔除小数部分
   比如 -7//3结果为-3
3. %也适用于负数除法的余数
```
print(7 % 3)    # 1
print(-7 % 3)   # 2
```

## 6. round四舍五入

`round(某个值)`
这样默认情况下将这个值四舍五入为一个整数

`round(某个值, 位数)`
比如说
`round(2.382,2)`
则进行四舍五入到第二（逗号后面你填的位数）位

## 7.  :.nf保留n位
`{x:.2f}` 表示把 `x` 格式化为保留两位小数的==字符串==，并不会因此修改变量 `x` 的原始值
比如
```python
x = 10 / 3
print(f"{x:.3f}")
```
输出结果为3.333 保留三位小数

## 8. 一些错误类型
- SyntaxError: 代码不符合语法规则 如15=15
- TypeError: 对不兼容的数据类型进行操作 如 `"3" + 2`


# Ch03  Conditional Execution

## 1. 逻辑运算符优先级

- ==not > and >or==

## 2. isclose() 函数
```python
import math
math.isclose(a, b, rel_tol=你想输入的相对误差, abs_tol=你想输入的绝对误差)
```

or:

```python
from math import isclose
isclose(a, b, rel_tol=你想输入的相对误差, abs_tol=你想输入的绝对误差)
```

这里实现的结果是满足rel或abs的==较大者== 即可输出true

## 3. 比较三个数大小

```python
def sort_three_values(x, y, z):
    if x > y:
        x, y = y, x

    if x > z:
        x, z = z, x

    if y > z:
        y, z = z, y

    print(x, y, z)
```


# Ch04 Iteration
## 小专题1：如何判断质数？
- **判断质数函数**
```python
def is_prime(n):
	if n < 2:
		return False
		
	for i in range(2, n):
		if n % i == 0:
			return False
	
	return True
```
==🟠**注意点：**==
- **记得一开始排除0、1和负数
- **遍历因式时，记得从2开始，同时收尾数不能取到n，因为1乘以n恒等于n **
- **默认返回True**

## 小专题2：如何寻找最小公倍数？

```python
def f(a, b): #寻找a和b的最小公倍数
	if a > b:
		greater = a
	else:
		greater = b
		
	while True:
		if greater % a == 0 and greater % b == 0:
			return greater
		greater += 1
```

## 小专题3：如何寻找最大公约数？

==其实python本身就提供了这个功能 应该是不会考了 :D==
```python
import math

print(math.gcd(48, 18))
```

如果用for循环
```python
def gcd(a, b):
	for i in range(min(a, b), 0, -1):
		if a % i == 0 and b % i == 0:
		 return i
```
