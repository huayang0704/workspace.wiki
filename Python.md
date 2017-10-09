***

* 安装第库
```
安装matplotilib  http://matplotlib.org/faq/installing_faq.html#install-osx-binaries
安装gcc brew install gcc
安装scipy pip install spicy
安装sklearn pip install -U numpy scipy scikit-learn,#安装sklearn，我理解这个安装必须在pandas之前
安装pandas pip install pandas
```

* 查看版本信息
```
python -V 查看python版本
python -c "import sys;print sys.executable" 或者 which python  查看python安装位置 
python -c "import numpy; print numpy.version.version" 查看bumpy版本
python -c "import scipy; print scipy.version.version" 查看scipy版本
```

* [语法点](PythonSyntax)

* [导包,引用文件](PythonImport)

* 同时遍历两个集合
```
for (id,content_dict) in zip(ids,content_list):
                d = {}
                if not content_dict.has_key('deleted'):
                    d = id
                    d['mid'] = content_dict['mid']
                    for key in keys_dict:
                        d[key] = get_contents_keys(content_dict, keys_dict[key])
                if d:  
                    list.append(d)

```

* 时间
```
start = time.strftime("%Y-%m-%d %H:%M:%S", time.localtime())
```