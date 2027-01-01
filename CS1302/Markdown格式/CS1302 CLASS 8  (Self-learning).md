# Lists
Lists are used to store multiple items in a single variable
Lists中的item不需要具有相同的数据类型
### Create a List
```python
courses = ['History', 'Math', 'Physics','CompSci']

```

### Make changes to the list
- **Index**
	与字符串的索引差不多
	```python
	print(courses[0])
	print(courses[3])
	print(courses[-1])
	```
	注意：3在list长度改变后不一定指向最后一个element，但-1永远指向最后一个element
	```python
	print(courses[0:2])
	```
	注意“[]”是左闭右开
	
	还可以这么写
	```python
	print(courses[:2])#从第一个元素开始打印 一直到index为2-1 = 1的元素
	print(courses[2:])#从index为2的元素开始打印 一直到list的最后一位
	```


- Use `append()` method to add an item to ==the end of the list==
	```python
	courses.append('Art') #add an element
	print(courses)
	```
- Use `insert()` method to add an item to ==a specific position==
	```python
	courses.insert(0, 'Art')
	print(courses)
	
	courses_2 = ['Art', 'Education']
	
	courses.insert(0, courses_2)
	print(courses)
	```
- Use `extend()`method to add ==multiple== items to the end of the list
	```python
	courses_3 = ['Chem', 'Biology']
	
	courses.extend(courses_3) #会自动把courses_3解包
	
	print(courses)
	```
- Use `remove()`method to remove item from the list
	```python
	courses.remove('Math')
	
	print(courses)
	```
- ==Use `pop()` method to remove the last item of the list==
	```python
	courses.pop()
	print(courses)
	```
	Note: the `pop()` will return the item that was removed
	```python
	popped = courses.pop() #同时完成两个动作 先执行pop操作 再返回这个被pop掉的值
	
	print(popped)
	```

### Sorting Lists
- Use `reverse()`method to reverse the list
	```python
	courses = ['History', 'Math', 'Physics','CompSci']
	
	courses.reverse()
	
	print(courses)
	```
- Use `sort()`method to sort items(整理、排序items)
	e.g.
	```python
	nums = [1, 5, 2, 4, 3]  
	  
	nums.sort()  
	courses.sort()  
	  
	print(nums)  
	print(courses)
	```
	输出结果会将nums从小到大排序 courses按照字母排序
	- sort()的特殊用法
		`sort(reverse = True)`
		This could make a list be sorted in a descending order(倒序)
		```python
		nums.sort(reverse = True) #输出[5, 4, 3, 2, 1]
		```
	**以上的sort method都会修改原来的list（这一点与字符串method不同）
- How about sorting a list without altering the original list?
	Use `sorted()` function to get a sorted list ==without altering the original one==
	```python
	sorted(courses) 
	#this will return a sorted version without altering the original
	sorted_courses = sorted(courses) 
	print(courses)
	print(sorted_courses)
	```
- `min()` `max()` `sum()`
	```python
	print(max(nums))
	print(sum(nums))
	```

### Find the index of the item in a list and check if an item is in a list
Use`index('item_name')`method
```python
print(courses.index('CompSci'))
```

Use in to check(return a boolean value)
```python
print("Math" in courses) #will return True
```

### Looping values in a list
```python
courses = ['History', 'Math', 'Physics','CompSci']  
  
for course in courses:  
    print(course)
```

**==Using enumerate function to loop a list with both item and index==**
```python
for index, course in enumerate(courses): #for后面跟两样东西
	print(course)
```
输出
```
0 History
1 Math
2 Physics
3 CompSci
```

我们还可以决定index的起始值！
```python
for index, item in enumerate(courses, start = 1):
	print(index, item)
```

### Turn a list into a string separated by a certain value
Use `join()` (which is a string method)to do so
```python
course_str = ', '.join(courses)  
  
print(course_str)
```
or
```python
course_str = ' - '.join(courses)

print(course_str)
```

### Turn a string into a list
```python
new_list = course_str.split(' - ')  
  
print(new_list)
```

# Tuples
The major difference between lists and tuples is that lists are mutable while tuples are immutable

### Create a tuple
```python
tuple_1 = ('History', 'Math', 'Physics','CompSci')
```

**Tuples的其余特性与操作（比如loop）都和lists基本一致，除了不可变性**

# Set
### Create a set
```python
cs_courses = {'History', 'Math', 'Physics','CompSci'}

print(cs_courses)
```
性质和数学里的集合一样
- 无序性
- 互异性（不能有相同的元素）
- 确定性

```python
print('Math' in cs_courses)
```

### 集合关系
```python
cs_courses = {'History', 'Math', 'Physics','CompSci'}
art_courses = {'History', 'Math', 'Art', 'Design'}
```

**求交集**
```python
print(cs_courses.intersection(art_courses))
```

**求差集**
```python
print(cs_courses.difference(art_courses))
```

**求并集**
```python
print(cs_courses.union(art_courses))
```

# How to create empty lists / tuples / sets
```python
# Empty Lists  
empty_list = []   
empty_list = list()  
  
#Empty Tuples  
empty_tuples = ()  
empty_tuples = tuple()  
  
#Empty Sets  
empty_sets = set()
```

**注意 empty sets的使用方法 不能写`empty_sets = {}` 因为这创建的是一个新字典

