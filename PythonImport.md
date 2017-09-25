***

1，python搜索路径顺序
```
a,首先在当前目录下选择是否有导入的module
b,然后在环境变量PYTHONPATH中选择，PYTHONPATH可以视为系统的PATH变量一类的东西，其中包含若干个目录，PYTHONPATH可能没有设定
c,python安装的相关的默认路径，通常为/usr/bin/python

```

2,示例,在目录下添加__init__.py空文件
```
-packageA
-__init__.py
-a.py
-a1.python
--packageB
--__init__.py
--b.py
--b1.py
--packageC
--__init__.py
--c.py
```

* a.py引用packageB的b.py
```
from packageB.b import funA
from packageB.b import *
from packageB.b import className
from packageB import b as b
```

* c.py引用packageB的b.py
```
sys.path.append('../') -- 将上一级目录加入到系统路径中
from packageB.b import *

```


***