# Motivation
- die rolling
```python
import random
dice_rolls = [random.randint(1, 6) for i in range(10)]
print(*dice_rolls)
```

但是这会有一个问题：
如果我们想统计出现点数的频率 会出现点数0
因为对于一个List而言 它必须从0开始索引
![](assets/f94448e1dbe7971a0ceb2f92.png)
因此我们必须额外设置index 0 对应的出现频率为0

- 如何解决这个问题？
  **使用dictionary**
```python
distribution = {
    1: 0.1,
    2: 0,
    3: 0.3,
    4: 0.1,
    5: 0.3,
    6: 0.2
}
```
![](assets/37150890334c4f967438cdef.png)

# 创建字典

```python
empty_dic = {}

a = {"a": 0, "b": 1}
```
- "a" "b"是Key
- 0、1是Value
- 冒号用来分隔Key和Value
- 逗号用来分隔不同的键值对

