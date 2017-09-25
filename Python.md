***

* 安装matplotilib
```
http://matplotlib.org/faq/installing_faq.html#install-osx-binaries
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