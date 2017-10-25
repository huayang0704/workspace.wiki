***

1. 符号含义
```
*kwargs表示多个参数
**kwargs表示字典参数

def p(*kwargs):
  print kwargs

p() #()
P(1) #(1)
p(1,2,3,4) #(1,2,3,4)

def p(**kwargs):
  print kwargs

p() #{}
p({'x':1,'y':2}) #{'x':1,'y':1}

```


***