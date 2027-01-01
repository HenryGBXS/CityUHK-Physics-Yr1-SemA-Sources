- key-value pairs
```python
student = {'name': 'John', 'age': 25, 'courses':['Math', 'CompSci']}

print(student)
print(student['name'])
print(student['courses']) #[]内是key的值

```
Dictionary 中的Data type很自由

- `get()`method
```python
print(student.get('name'))

print(student.get('phone', 'Not Found'))
```

- 修改dic或在dic中添加键值对
```python
#增加phone
student['phone'] = '555- 5555'
#修改name
student['name'] = 'Henry'
```

- Update multiple values in one operation -- `update method`
```python
student.update({'name': 'Jane', 'age': 26, 'phone': '555-5555'})
```

- Delete a specific key
```python
del student['age']
```

```python
age = student.pop('age')
print(age)
```

- 打印key和value
```python
print(student.keys())

print(student.values())

print(student.items())
```

- loop
```python
for key in student:
	print(key)
	
	
for key, value in student.items(): #同时loop 不要忘记.items方法
	print(key, value)
```