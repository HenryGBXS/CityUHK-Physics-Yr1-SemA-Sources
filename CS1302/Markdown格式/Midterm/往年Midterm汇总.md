# 23A
## Q1
整除//
除/
**注意**：使用整除运算符时 如果所有操作数都为整数 结果就是整数
       只要有一个操作数是浮点数 结果就是浮点数
`10 // 3 # 结果为3(int) `
`10 / 3 #结果为3.0(float)`

## Q4 判断整数
- **Q: 如何判断一个分式是整数？
  **A: 用分子取余（%）分母，结果为0**
```python
import math
def isicosikaioctagonal(n):
	a, b, c = 13, -12, -n
	return math.isclose((-b + (b**2 - 4 * a * c) ** 0.5) % (2 * a), 0)
```

## Q6 找最大位数
- 涉及到位数的题目 怎么做最简便？
- **使用变量类型转换：整数or浮点数 -> 字符串-> 整数or浮点数**
![](../assets/e123553d5b6e7a0a9ae6d282.png)
```python
def largest_digit(n):
	largest = 0
	for digit in str(n):
		if int(digit) > largest:
			largest = int(digit)
	
	return largest
```

# 25B

# Q5 嵌套函数

![](../assets/852942b48d575bc03f48cf9c.png)

```python
from math import exp
def elu(a):
	def f(x):
		if x >= 0:
			return x
		else:
			return a * (exp(x) - 1)
	return f
	
# 实际调用时 先将elu(某个你想让a成为的数)赋给一个变量
# 此时这个变量就执行elu()，并且得到返回值f，也就是说这个变量在外层函数执行完毕之后变成了函数f 因此，我们对这个变量进行二次赋值，就相当于对f(x)中的x赋值

g = elu(1.0)
print(f"{g(-1.0):.3f}") 
```
==**注意理解嵌套函数**==

## Q7 涉及位数的另一道考题

![](../assets/617db9934c605a17c6448b71.png)

```python
from math import factorial
def is_strong(n):
	total = 0
	for digit in str(n):
		total = total + factorial(int(digit))
	
	if total == n:
		return True
	return False
```

```python
from math import factorial
def is_strong(n):
	total = 0
	for d in str(n):
		d = int(n)
		total += facotrial(d)
	if total == n:
		return True
	else:
		return False
```
答案里的写法
```python
from math import factorial
def is_strong(n):
	s = 0
	m = n
	while m > 0:
		m, d = divmod(m, 10)
		s += factorial(d)
	return s == n
```

## Q6 输出输入一串数中第三大的数
![](../assets/8697d752a2965b6e552a4247.png)

```python
largest = second = third = float('-inf')

while True:
	x = input()
	
	if x == "":
		break
	
	x = float(x)
	
	if x > largest:
		largest, second, third = x, largest, second
	elif second < x < largest:
		second, third = x, second
	elif third < x < second:
		third = x

print(third)
```

- **顺带复习一下CE-QUIZ4中的Q4--找第二大数**
<img src="../assets/5fabb1764ef2f5b84e84c676.png" alt="" width="700">

```python
largest = second = float('-inf')
while True:
	x = input()
	if x == "":
		break
	x = float(x)
	
	if x > largest:
		largest, second = x, largest
	
	elif second < x < largest:
		second = x
	
print(second)
```

==总的来说 牢记字符串转换这个技巧==
# 25A
## Q6 数字游戏

![](../assets/5a5b44ab82896d19e0118324.png)

```python
def sum_factor(n):
	total = 0
	for i in range (2, n):
		if n % i == 0:
			total += i
	return total

def factor_fight(a, b):
	if sum_factor(a) > sum_factor(b):
		return 1
	elif sum_factor(a) < sum_factor(b):
		return 2
	else:
		return 0

```
**注意：第一个sum_factor函数的total = 0一定要放在for循环外面 这是写for循环时经常出错的点**


## Q7 找出最大偶数位数

![](../assets/3ca586f03d39aee3173bdabb.png)
```python      
def e_even(n):  
# 这里是想写一个检查n中各个位数存不存在偶数的函数 因为主函数中如果各个位数都不存在偶数，那么直接判为None
	for d in str(n):
		d = float(d)
		if d % 2 == 0:
			return True
		return False  #！！！这里务必务必重视return False的位置！！！不要写在前面写else！


def largest_even_digit(n):
	if n < 0:
		n = -n #写上这一步 避免字符串转换的时候n中含负号 那样会报错
		
	if e_even(n) == False:
		return None
	
	largest = 0	
	for digit in str(n):
		digit = int(digit)
		if digit % 2 == 0 and digit > largest:
			largest = digit
	
	return largest
		

```
**易错点：**
- ==🟡在写带for循环的函数时 一定要想明白return的位置==
  如果是像这道题一样 想要让它把所有位数都检查完 那么==🔴一定不要==写else再return
  因为return之后函数直接停止->检查程序中断->检查不完全！

- 遇到这种位数的题 前面我们总结的方法是先转成字符串 然后再转成数字
  因为这题可能会遇到负数 而负数中的负号不能从字符串转为数字
  所以最好把负数先换成正数


**参考答案的写法 感觉理解起来稍难**
```python
def base(d, m):#寻找最大偶数
	if d % 2 == 0 and (m is None or d > m): #这里有一个小细节 先写m is None 如果d一开始就是偶数但又把d > m 写在前面，就会执行d > None触发TypeError
		return d
	else:
		return m

def largest_even_digit(n):
	n, m = abs(n), None #这里取绝对值，避免了负数的情况
	while n >= 10:
		n, m = n // 10, base(n%10, m)
	return base(n%10, m)

```

## ==🟡Q8 判断emirp number==

==一个难点是如何实现所有位数的反转==
这里先讲解一下怎样完成这个操作
我们将完成这个操作的函数叫做reverse_digit

首先理解
`n % 10 #提取原数字的最后一位
`n // 10 #去除原数字的最后一位

```python
def reverse_digit(n):
	r = 0 #不要忘记初始化
	
	while n #即 while n!= 0 
		n, r = n // 10, r * 10 + n % 10
	return r
```

![](../assets/fa79513465534bd4c377b3f2.png)
完整答案
```python
def is_emirp(n):

    def is_prime(n):
        if n < 2:
            return False
        for i in range(2, n):
            if n % i == 0:
                return False
        return True
    def reverse_digit(n):
        r = 0
        while n:
            n, r = n // 10, r * 10 + n % 10
        return r
   
    r = reverse_digit(n)
    if is_prime(n) and is_prime(r) and n != r:
        return True
    return False
```

# 22A
## Q6 powertower

![](../assets/dcb0c43da3a1a3a74b682379.png)
```python
def power_tower(x, k):
	y = 1
	for _ in range (k):
		y = x ** y
	return y
```


## Q8 continued fraction
![](../assets/5b97a349f4e367c28e658065.png)

![](../assets/6fe5acb88cda46884b22ac58.png)
![](../assets/c2861568a45f25de30adec6d.png)
![](../assets/d6399f5f81eda58f9ee95437.png)
==！！从外往里算==
`result = 1 + (1 / result)`

```python
def continued_fraction(n, a):
	result = a(n)
	
	for i in range(n-1, -1, -1):
		result = a(i) + (1 / result)
	
	return result
```


# 24A

## Q7

![](../assets/41888d91da6e55a0226f9057.png)

由题中给出的费马定理:
`一个数是毕达哥拉斯素数 iff 这个数是素数 and 这个数可以表示为4m+1

```python
from math import isqrt
def is_pythagorean_prime(n:int) -> bool:
	def is_prime(n):
		if n < 2:
			return False
		for i in range(2, isqrt(n) + 1):
			if n % i == 0
			return False
		return True
	
	if is_prime(n) and (n - 1) % 4 == 0:
		return True
	return False
```


## Q8

![](../assets/9b2bece0df524977e4f32825.png)

**注：原题有笔误，第七行的`2**n - x`应该为`2**n + x`**
```python
def int_to_twos_complement(x: int, n: int) -> str:
	m = 2 ** (n-1)
	if x < -m or x >= m:
		return None
	if x < 0:
		x = 2**n + x
	return bin(x)[2:].zfill(n)
```