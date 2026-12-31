## 1. Using Objects
### Class and Object
- Class / Type（这两个在python中是同义词）: 决定一类object具有哪些性质 支持哪些操作 例如字符串（str）
- Object: 程序中的具体实体 例如（“Hello")
- Instance：强调某个对象属于哪个类 例如”Hello“是str的instance

OOP的核心思想：将Data和操作Data的Functions组织在同一个Object之中

Object包含两个部分：
- Data
- Methods

Methods类似于Functions 但它们的调用方法不同
- Function Call: `function(object)`
- **Method Call**: `object.method()`

例如`len('hello')`是function call
而`"Hello".upper()`是method call

## 2. String Objects
### Method Call
`object.method_name(parameter_list)`

==**记得括号无论如何不能省略**

注意 在字符串method call时 method()会返回一个新的字符串
它不会改变原来的字符串对象
```python
name = "Rick"
name.upper()
print(name)
```
输出结果仍为Rick

### 带参数String Methods
以`.rjust()`为例

rjust是right justify的缩写 意思是右对齐

它可以把字符串放在指定宽度的区域中，并在左侧填充字符

基本语法
`string.rjust(width, fillchar)`
- width: 最终宽度
- fillchar: 填充字符

e.g.
```python
word = "ABCD"

print(word.rjust(10, "*"))
print(word.rjust(10))
```

### ==常用字符串methods汇总==

==**！在python中 可用help(str)查看所有字符串method说明！还可用help具体查看某个方法**==


**1. upper()**
全转换为大写
```python
s = "Hello python"
print(s.upper())
```

**2. lower()**
全转换为小写
```python
print("HENRY, hello".lower())
```

**3. rjust()**
右对齐，左侧填充长度
```python
name = "test"

print(name.rjust(10, ">"))
```
注意先写最终宽度 再写填充字符 填充字符不要忘记加引号

**4. ljust()**
左对齐，右侧填充长度
用法同上

**5. center()**
将字符串放在制定宽度的中央
```python
print("ABC".center(7, "*"))
```

==**6. strip()**==
去除字符串开头和结尾的空白字符
e.g.
```python
s = "     Python     "
print(s.strip())
```
输出
`Python`

**同时， strip()还可接受一个指定的字符串参数，在开头和结尾删掉它**

```python
s = 'xxxHelloxxxxx'
print(s.strip("x"))
```
输出
`Hello`

**7. startswith()**
==判断==字符串是否以指定的字符串开头

```python
s = 'Hello Python'
print(s.startswith("Hello"))
print(s.startswith("Python"))
```
输出True和False

**8. endswith()**
判断字符串是否以指定的字符串收尾
用法同上

**9. count()**
统计制定==字符串==出现次数
```python
s = 'banana'
print(s.count('a'))
print(s.count('na'))
```
输出3和2

*The count includes only non-overlapping occurrences.*(只统计不重叠的匹配结果)
e.g.
```python
s = 'aaaa'
print(s.count("aa"))
```
输出2

**10. find()**
查找指定字符串第一次出现的位置
返回值为最先出现的索引值
==如果没有查找到 则返回-1==
同时还可加beg和end
默认为
`.find(str, beg= 0, end = len(str))

```python
s = "test"
print(s.find(e, 1, 2))
```

**11. format()**
```python
s = "{} is {} years old."
print(s.format("Henry", "18"))
```

```python
print("{1} {0} {1}".format("hello", "world"))
```
this prints
`world hello world`

```python
print("The name:{name},The age:{age}".format(age = "18", name = "Henry"))
```

==**12. split()**==
```
str.split(str = '', num = string.count(str))
```
通过==指定分隔符（即上面的str）==对字符串进行切片，如果参数num有指定值，则分隔num + 1个子字符串
- str: 分隔符 默认为所有空字符 ==包括空格，换行（\n)，制表符（\t）==等
- num: 分隔次数，默认为-1，即分隔所有
- ==返回值是一个包含分隔后字符串的**列表！列表！列表！**==

Examples:
```python
s = "a b\nc"
print(s.split())#以所有空白字符（包括空格和\n \t等等）为分隔符
print(s.split(" ", 1)) #以空格为分隔符，分隔一次（分隔成两个）
```
输出
```
['a', 'b', 'c']
['a', 'b\nc']  #注意输出的是list
```

Examples:
```python
s = "Google#Taobao#Fcebook"
print(s.split("#"))
```

**13. join()**
将元素以指定的字符连接生成一个新的字符串
**语法**
`str.join(sequence)`
- sequence: 要连接的元素序列

Examples:
```python
symbol = "-"
seq = ("a", "b", "c")
print(symbol.join(seq))
```
输出
`a-b-c`


### Index
`s[0]`和`s.__getitem__(0)`功能等价
0 -> 字符串第一个字符
1 -> 字符串第二个字符
...（以此类推）

### len()
`len()`和`s.__len__()`功能等价

### 学完上面的method之后 不要忘记字符串怎么添加字符
```python
result = '' #创建一个新字符串
result += 'a'#向字符串末尾添加了a
```
### 遍历字符串的方法
- Method 1: Index-based Iteration
```python
for i in range(len(s)):
	print(s[i])
```

- Method2: Direct Iteration
```python
for ch in s:
	print(ch)
```

### 字符串是Immutable（不可变）的
对于以上介绍的种种method 都没有改变字符串这个对象本身
而是需要重新对其赋值
比如
```python
s = "   abc   "
s.strip()
print(s)
```
输出结果仍是
`   abc   `

### 字符串的Boolean特性
- Empty String`''`被视为False
- 其他所有字符串都被视为True（这里容易混淆的是空格字符串）

应用：
```python
name = input('Please enter your name:')  
  
if name:  
    print("Hello", name)  
else:  
    print("You didn't enter a name")
```
还可以据此写while循环

## 3. File Object
### open()函数与文件打开模式
#### 1. open()基本语法
```python
#语法
file_object = open(filename, mode)
```
e.g.
```python
file_object = open('myfile.txt', 'r')
```

==记得mode也要加引号 即'r' 'w' 'a'==
#### 2. 三种基本打开模式
- 'r' : Read
- 'w': Write  如果文件不存在 python会创建它 如果已经存在 python会删去原来内容再写入新内容
- 'a': Append 在原有文件后追加新的数据

### write()方法
#### 1. 基本用法
如果有
```python
f = open('myfile.txt', 'w')
```
那么可以用
```python
f.write('data')
```
将字符串‘data’写入文件

#### 2. 连续调用
连续调用write 并不会自动换行
如果要换行 则须在要添加的字符串末尾添加`\n`
```python
f.write('data\n')
#注意换行符\n应该在引号里边
```
#### 3. 写入整数
写入整数时 要先把整数转换为字符串 再写入 不然会报错 比如：
```python
a = 2
f.write(str(a) + 'n')
```

### 读取文件：`read()`与for循环
#### 使用for循环逐行读取
File Object 支持 Iteration
语法
```python
for line in files:
```

很多时候读取文件时 会删去\n这类空白字符
```python
for line in files:
	print(line.rstrip('\n'))
```

#### 使用`read()`一次性读取整个文件
```python
contents = f.read()
```

#### 两者的使用情景
- 如果想逐行计算文件中的数字之和 使用逐行读取更自然
```python
for line in f:
	total += int(line)
```
- 想把整个文件作为一段文本处理
```python
contents = f.read()
```

### ==with语句==
==`with`代码块结束时会自动完成关闭文件的操作==
语法
```python
with open('file.txt', 'r') as f: #不要忘记冒号
	for line in f:
		print(line.rstrip())
```

### 嵌套：先读取，处理后写入另一个文件
假设有一个文件
我们希望：
- 读取源文件
- 将所有英文字母转换为大写
- 创建一个新的文件
- 将转换后的内容保存到新文件
- 保留原来文件 不对其进行修改

```python
def capitalize(filename):
	with open(filename, 'r') as rf:
		with open('upper_' + filename, 'w') as wf: #注意这里的文件名不能和上面一样
			for line in rf:
				line = line.upper()
				wf.write(line) #这里的等价写法是 print('Hello', file = wf)
```

### `seek()`
seek()拥有重新定向的作用

```python
with open('text.txt', 'r') as f:
	size_to_read = 10
	
	f_content = f.read(size_to_read)
	print(f_content, end = '')
	
	f.seek(0)
	
	f_content = f.read(saze_to_read)
	print(f_content)
```


## 4. Fraction Object

### 使用
```python
from fractions import Fraction

f1 = Fraction(3, 4)
f2 = Fraction(1, 8)

print(f1)
print(f1.numerator)
print(f1.denominator)
print(float(f1))

print(f1 + f2)
```