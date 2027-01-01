## 23A
### Q5
![](../assets/678e8fb4d6c59dbae7d3e63f.png)
```python
def logsumexp(*args):
	alpha = max(args)
	return alpha + log(sum(exp(x - alpha)for x in args))
```
题目要求函数能够接收 variable number of positional arguments，因此使用 `*args`
那么函数内部的 `args` 就是一个 tuple：

```python
args = (1, 2, 3, 4)
```
其中：

```python
(exp(x - alpha) for x in args)
```

是一个**生成器表达式（generator expression）**
`sum()` 会不断从生成器中获取下一个元素，直到生成器耗尽，并将所有元素相加

==记住求和的通用结构==
```python
sum(expression for x in iterable)
```
### Q5
![](../assets/fc2f352d9e6c6a9127309a12.png)
```python
def chebyshev_distance(A, B):
	return max(abs(a - b) for (a, b) in zip(A, B))
```
![](../assets/720d455796ef1f217abb2c6e.png)

### Q7
![](../assets/cecff180115f87fe364736cd.png)

**题目的意思是F里的集合任意组合 其交集和并集都要∈F -> 想到写两个循环，以完成所有组合**
```python
def is_lattice(F):
	for A in F:
		for B in F:
			if A.intersection(B) not in F or A.union(B) not in F:
				return False #这里存在着一种思想 先找出False的情况
	return True
```
![](../assets/4ace5e3ce2f617a26715ac66.png)
还可以这么写(换一种符号）：
```python
def is_lattice(F):
    for A in F:
        for B in F:
            if A | B not in F or A & B not in F:
                return False
    return True
```

### Q10
![](../assets/cf3a2bdc6596abc9a232e2ac.png)
```python
def count_2_grams(text):
	words = text.split()
	dic = {}
	
	for i in range(len(words) - 1):
		word1 = words[i]
		word2 = words[i + 1]
		
		if word1 not in dic:
			dic[word1] = {}
		
		if word2 not in dic[word1]:
			dic[word1][word2] = 0
			
		dic[word1][word2] += 1
	
	return dic
	 
```

### Q12
![](../assets/c309ad18b83dbaec00e5afc0.png)
- **分析题意：** 接收一组指定参数（args和kwargs），然后**return一个装饰器**，这个装饰器可以统计这个函数在调用过程中，**有多少次使用了我们指定的参数**
- **如果牵扯到递归函数** 每一次递归都要统计 但只有在**递归结束**后才把次数打印出来

**先看下大致结构是怎样的**
```python
def count_calls_with(*args, **kwargs): #接受我们想要指定的参数
	
	def decorator(f):
		#在这一层应该完成：保存原函数、初始化计数器	
		def wrapper(*args, **kwargs):
		
		pass
		
		return wrapper
	
	return decorator
```

#### **第二层** 我们接下来应该这么写
```python
def decorator(f):
	count =0
	depth = 0
```
- count: 统计符合条件的调用次数 **要放在wrapper外面 不然每次调用wrapper时它都会重新初始化
- depth:**记录当前递归调用的深度**
	看一个简单的例子![](../assets/5121ee30efe7328e48ad5512.png)![](../assets/d1ce737585320cdd3c692a66.png)
	所以
	- depth +=1:每进入一层函数调用，深度加一
	- depth -=1 每退出一层函数调用，深度减一
	- depth == 0 所有调用都已经结束

#### 第三层 wrapper
```python
@wraps(f)
def wrpaaer(*args_, **kwargs_) #注意这里的args_不是第一层的args 它们是不同的变量！！！
```
可以把wrapper理解成一个监视器
以后没调用一次f 实际上都会先经过wrapper
它需要完成：
1. 记录一次函数调用
2. 判断这次调用的参数是否符合要求
3. 执行原函数
4. 判断递归是否结束 结束就打印

- 第一步：**使用`nonlocal`**
	因为要修改外层的`count`和`depth`
	```python
	nonlocal count, depth
	```
- 第二步：进入函数时，depth加一
- 第三步：判断参数是否符合要求
	```python
	if args_ == args and kwargs_ = kwargs:
		count += 1
	```
- 第四步：执行原函数
```python
values = f(*args_, **kwargs_) #之前学过 这样写最保险 不要忘了args_不是args
```
- 第五步：如何保证只打印一次？
```python
depth -= 1

if depth < 1:
	print(count)
```

**完整代码**
```python
from functools import wraps
def count_calls_with_args(*args, **kwargs):
	def decorator(f):
		count = 0
		depth = 0
		
		@wraps(f)
		def wrapper(*args_, **kwargs_):
			nonlocal count, depth
			
			depth += 1
			if args_ == args and kwargs_ == kwargs:
				count += 1 
			values = f(*args_, **kwargs_)
			
			depth -= 1
			
			if depth < 1:
				print(count)
				
			return values
		return wrapper
	return decorator
```

## 22A

### Q10
![](../assets/38bbec79c14f710f67ea4155.png)
```python
from math import log2
from math import inf
def divergence(p, q):
	total = 0
	for k in p:
		
		pk = p[k]
		qk = q[k]
		
		if pk == 0:
			result =  0
		elif qk == 0: #
			result = float('inf')
		else:
			result = pk * log2(pk / qk)
			
		total += result
	return total
```
注意十二行的elif不要写成if 不然定义域还是会有问题

### Q11
![](../assets/0deafba5204265c2a495ebd7.png)

```Python
def logistic_map(r, x0):
	x = x0
	
	while True:
		yield x
		x = r * x * (1 - x)
```

## 25A
### ==🟡Q9==
![](../assets/3535fd90a5fb65361627136d.png)
```python
def minimal_subsets(sets):
	result = set()
	for element in sets:
		if not any(element > other for other in sets):#判断这个集合不是其他集合的超真集 有一个是都不行
			result.append(frozenset(element))
	return result
```

### Q10
![](../assets/2a6bfd2a7c7971cfcdc3c4e3.png)
![](../assets/ae081184e5b6aea619291c40.png)
```python
def pprint_file_size(size):
	units = [(2**50, 'P'), (2**40, 'T'), (2**30, 'G'), (2**20, 'M'), (2**10, 'K')]
	
	for value, unit in units:
		if size >= value:
			
			number = size // value
			
			return f'{number}{unit}'
	
	return str(size)
```

### Q11
![](../assets/aa3037542bad89d56c1a614e.png)
```python
def flatten(d):
	output = {}
	for k, v in d.items():
		if isinstance(v, dict):
			after = flatten(v)
			for kk, vv in after:
				output[f'{k}.{kk}'] = vv #注意 每一次flatten都会创建一个单独的result
		
		else:
			output[k] = v
	return output
```

### ==Q12==
![](../assets/2b6043fafe42bd042893f910.png)
```python
from functools import wraps

def cumulate(f):
	@wraps(f)
	def wrapper(*args, **kwargs):
		result = []
		
		for item in f(*args, **kwargs):
			result.insert(0, item)
			yield result.copy()
	return wrapper
```

==顺带复习下之前做过的一题 flatten list==
```python
def flat_list(lst):  
    result = []  
    def flat(l):  
       nonlocal result  
       for i in l:  
          if isinstance(i, list):  
             flat(i)  
          else:  
             result.append(i)  
    flat(lst)  
    return result
```

## 24A
### Q10
![](../assets/ced6667d24d765e8313b58b0.png)
**注意看一开始题目给的公式 要用的！！！**
这里题目让我们找一个字符串p 使得原字符串可以表示为若干次重复的p 再加上一个p的某个前面的片段
观察到s可以写成`p ** i + u[:j]`
这告诉我们**p一定是s头部的某个部分**
```python
def encode(s):
	for k in range(1, len(s) + 1):
		p = s[:k]
		i, j = divmod(len(s), k)
		if s == p * i + p[:j]:
			return p, i, j
	
```

### Q11
![](../assets/49b0d66a0fa2f16af0345fed.png)
**学不会，给了**



## 21A
### Q14
![](../assets/caf6d5ea6919b70da3b12a43.png)
```python
def hea_recursive_call(f):
	depth = 0
	recursive = False
	def wrapper(*args, **kwargs):
		nonlocal depth
		if depth == 0:
			False
		else:
			
```
## Exercise on Selected Topics
### Q1
![](../assets/069d1d5b2c75e8b884d13f7f.png)
```python
def input_types(*types):
	def decorator(f):
		def wrapper(*args, **kwargs):
			for a, t in zip(args, types):
				if not isinstance(a, t):
					raise TypeError()
			return f(*args, **kwargs)
		return wrapper
	return decorator
	
```

### Q2
![](../assets/18bce6b725139b08c6d0905d.png)
```python
def arithmetic_geometric_mean_sequence(x, y):
	a = x
	g = y
	while True:
		yield(a, g)
		a, g = (a + g) / 2, (a * g) ** 0.5
```
```