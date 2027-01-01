# Closures

first-class function allows us to treat function like other objects
- assign functions to variable
- return a function
- ...
```python
def outer_function():
	message = 'Hi'
	
	def inner_function():
		print(message)
	
	return inner_function()

outer_function()
```
`输出结果为：Hi`

对比
```python
def outer_function():
	message = 'Hi'
	
	def inner_function():
		print(message)
	
	return inner_function

outer_function()
```
`输出结果为： ` （即没有输出）
过程：运行了outer_function后 外层函数return了一个内层函数（即inner_function）

```python
def outer_function():
	message = 'Hi'
	
	def inner_function():
		print(message)
	
	return inner_function

my_function = outer_function()
my_function()
```
在这里 python先执行outer_function()
接下来outer_function()返回了一个函数（即inner_function)
接下来又将inner_function赋给了my_function 
所以此时my_function成为了一个函数 这个函数就是inner_function

```python
def outer_function(msg):
	message = msg
	
	def inner_function():
		print(message)
	
	return inner_function

hi_function = outer_function('Hi')
hello_function = outer_function('Hello')

hi_function()
hello_function()
```

- 我们还可将函数作为参数传给另外一个函数
```python
def hi():
	return "hi Henry"

def dosomethingbeforehi(func):
	print("I am doing something before excuting hi")
	print(func())

dosomethingbeforehi(hi)
```

==关于nonlocal在什么时候用==

- 如果只是==读取==外层函数变量，不需要nonlocal
- 如果要在内部函数中==修改==外部变量，需要nonlocal（或在合适的时候使用global）
# Generator

```python
def square_numbers(nums):
	result = []
	for i in nums:
		result.append(i**2)
	
	return result

my_nums = square_numbers([1, 2, 3, 4, 5])
print(my_nums)
```
这是不使用Generator的写法

如果使用Generator 就要使用==yield==关键字
**yield的作用就是把一个函数变成一个generator，带有yield的函数不再是一个普通函数，Python会将其解释为一个generator**
具体如下
```python
def square_numbers(nums):
	for i in nums:
		yield i**2
	
my_nums = square_numbers([1, 2, 3, 4, 5])

print (next(my_nums)) #注意这里的next！yield之后
print (next(my_nums))
print (next(my_nums))
print (next(my_nums))
print (next(my_nums))
```

or

```python
def square_numbers(nums):
	for i in nums:
		yield i**2
	
my_nums = square_numbers([1, 2, 3, 4, 5])

for num in my_nums:
	print(num)
```

or(另一种generator写法)

```python
my_nums = (x*x for x in [1, 2, 3, 4, 5]) #这里的括号就创建了一个生成器

print(list(my_nums))
```

# Decorator

https://www.bilibili.com/video/BV12ukRYCEz9/?spm_id_from=333.788.videopod.episodes&vd_source=8926d313af56b3e88f88b8d70ba933ee



**A decorator is just a function that takes another function as an argument, adds some kind of functionality, and then returns another function**

```python
def decorator_function(original_function): #takes a function as an argument
	def wrapper_function():
		return original_function() #注意这边应该有一个括号，python中函数名f代表函数对象，而f()才代表调用函数
	return wrapper_function

def display():
	print('display function ran')

decorated_display = decorator_function(display)

decorated_display()

```

**Why do this?
Decorating functions allows as to easily ==add functionality to our existing function by adding that functionality in our wrapper==.**

比如说 在上面的装饰器例子中 我们可以在wrpper函数中添加我们想要的任何代码
like this：
```python
def decorator_function(original_function): 
	def wrapper_function():
		print('wrpper executed this before{}'.format(original_function.__name__))
		# 这里我们在wrapper中插入了一个print代码 使其显示即将execute的函数名称
		return original_function() 
	return wrapper_function

def display():
	print('display function ran')

decorated_display = decorator_function(display)

decorated_display()
```

**关于@decorator_function的使用

```python
def decorator_function(original_function): 
	def wrapper_function():
		print('wrpper executed this before{}'.format(original_function.__name__))
		# 这里我们在wrapper中插入了一个print代码 使其显示即将execute的函数名称
		return original_function() 
	return wrapper_function

@decorator_function
def display():
	print('display function ran')

display()
#这里的@ 等价于以下代码：
#display = decorated_function(display)
#在此之后 display就成了wrapper_function 但是wrpper_function中的original_function还是一开始没有变成wrapper的display
```

**如果display函数有两个变量呢？**
比如：
```python
@decorator_function
def display(a, b):
	print(a)
	print(b)
```
如果这样 最终会报错

这时候 我们需要改动原来的装饰器代码
加上`*args`和`**kwargs`

```python
def decorator(func):
	def wrapper(*args, **kwargs):
		#add some functionality
		return func(*args, **kwargs)
	return wrapper
```

**Example**:
```python
def decorator(func):
	def wrapper(*args, **kwargs):
		print("wrapeer working")
		func(*args, **kwargs)
		print("wrapper done")
	return wrapper
	
@decorator
def send_wechat(message, body):
	print("send {} to {}".format(message, body))
	
send_wechat("1", "2")
```

**对于上面的example，有一个问题，如果原函数有返回值呢？**
如有返回值 则需要在wrapper中return原函数的值
```python
def decorator(func):
	def wrapper(*args, **kwargs):
		#add some functionality
		return func(*args, **args)
	return wrapper
		
@decorator
def send_wechat(message):
	print(message)
	return 100
	
print(send_wechat("Hello"))
```
结果为
```
hello
100
```
这时候返回值会被打印出来
其实这里的
```python
return func(*args, **kwargs)
```
等价于
```python
value = func(*args, **kwargs)
return value #这种写法其实更好 可以在func执行后添加更多functionality 但是直接return func的话在func执行结束过后就不能再执行后边的wrapper代码了
```

在return func时 已经将func执行了一次

最后总结一下

==**最完整的装饰器结构**==
```python
def decorator(func):
	def wrapper(*args, **kwargs):
	
		#add some functionality before executing func
		
		values = func(*args, **kwargs)
		
		#add some functionality after executing func
		
		return values
		
	return wrapper
```
**注意（易写错！）：return values一定要在你add的functionality后面 因为一旦触发了return 剩余部分就==不执行==了！**