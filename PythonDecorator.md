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


2.装饰器示例
```
def logger(func):
  def inner(*args, **kwargs):
    print "Arguments were: %s, %s" % (args, kwargs)
    return func(*args, **kwargs)
  return inner

@logger
def foo1(x, y=1):
  return x * y
foo1(5, 4) #Arguments were: (5, 4), {}  20

@logger
def foo2():
  return 3
foo2() #Arguments were: (){} 3

```


***