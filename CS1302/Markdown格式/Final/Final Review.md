## Data types
记得字符串怎么转换

## Variables
- Rules for the name of the variables:
	- Must start with a **letter(not numbers)** or _ (an underscore) or followed by letters
	- Not be a keyword for python

## Input and output
**Mock Midterm 24A**
不能在函数内input()

- Use input() to receive user's input
  `input('Please input your name:')`

- Use print() to print out the output
  **留意一些print的用法 比如`sep = `; `end = `**
- Can be used together
  `print('my name is', input('pleases input your name:'))`

## Data type conversion
- int() float() str()

to check a data type: `type()`

## Operators
- 算数operator
- 判断/比较 operator
- 逻辑/波尔 operator
  ==not > and > or==

**别忘了math.isclose(a, b)怎么用的 记得复习**

**Truth table**
![](../assets/133f8bb38e0ac65fc2bc8d65.png)
or：找True
and：找False

## Conditional execution
- 别忘记冒号
- 别忘记缩进(indentation)

## Iteration
- While loop:
  不知道要循环几次，最好用while loop

- for loop
  知道要循环几次（但也不绝对）

## Nested loop（嵌套）
- 可用来画一些形状以及matrix

![](../assets/3e31776072ba9d3a3bf7413c.png)
## break / continue
- break
  ![](../assets/94cedbe66abdcc10d51720ed.png)
- continue: only terminate the current loop, go to next loop

## Functions
Use functions:
- To use functions defined by others, use`import`
- 寻求一些关于module的用法 `help(module)`
- 寻求一些关于module中具体函数的用法`help(module.function_name)

![](../assets/4deef2b49bee9a098497dcd7.png)

![](../assets/27f8d7e9c4603ea3692d3c66.png)
![](../assets/9a226e3ad30b515567a78368.png)

![](../assets/604832842d6d00dd9f35d3ae.png)

## Define functions
```python
def name():
	pass
```

## ==Many functions are introduced==
- random() ？
- enumerate() ?
- range()
- help()
- floor()
- ceil()
- log()
- ==max()/min()
- ...

## Some common operations
- Test even or odd
  ```python
  def is_even(n):
	  if n % 2 == 0:
		  return True
	return False
  ```

- Test prime number
  ```python
  def is_prime():
	  pass #记得复习
  ```
- ==Decide if a number is a factor of another number
- ==Decide a number can be divisible by another number

## Objects
- OOP
- ==**isinstance函数！**==
```python
isinstance(obj, class)

#Examples:
print(isinstance(2, int))
```

## ==！String objects==(复习复习)
- How to search for a substring in a string?
	- find()
- How to split strings?
	- split()
- How to join strings?
	- join()
- How to remove both the leading and the trailing characters?
	- strip()
- How to convert upper-case strings to lower case strings?
	- upper()
	- lower()

## List / Tuples / Dictionary / Sets
- 概念
	...
- ==分别怎么创建==
	- Constructors, such as tuple() list() stc.
	- Comprehensions
- How to access the element:
	- `x[0] x[-1]`
- ==**Operators**(这一部分重点复习）==
	- delete, clear, sort, pop, append etc.
	- set operator: union, intersection, difference, etc.
- Mutable or immutable

## More on functions
- Recursion
- Optional arguments
- Variable number of arguments
- Generator
- Decorator

#### Recursion
Recursion is a method of solving a problem where the solution depends on solutions to smaller instances of the same problem.

- Find out all the base case
- Find out the recursion fornula

#### Function arguments


#### Generator
- How to create
	- use(iterable object)
	- use **yield** expression
- How to obtain the elements in generator
	- use next()
	- use for loop
- How generator receive data from user?
	- use send()

**common mistake: if a question ask you to write a generator, you should use create a generator ==but not use print() to print the output on screen or return the output.==**


