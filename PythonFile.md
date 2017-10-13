***

* numpy 写文件
```
def save_parameters(file_name, datas):
	'''
	:param file_name:
	:param datas: numpy数组
	:return:
	'''
	np.savetxt(file_name, datas, fmt="%.3f", delimiter=" ")
```

* numpy 读取文件
```
def load_parameters(file_name):
	'''
	:param file_name:
	:return:返回numpy数组
	'''
	return np.loadtxt(file_name)
```

* 按行读取文件
```
def read_file(file_path):
	'''
    按行读取文本
    :param file_path:
    :return:按行,数组
    '''
	datas = list()
	with open(file_path, 'r') as f:
		datas = f.readlines()
	return datas
```

* 去一行数据，按照指定分隔符分割
```
def read_file_list(file_path, delimiter=","):
	'''
    按行读取文本
    :param file_path:
    :return:数组
    '''
	with open(file_path, 'r') as f:
		datas = f.readline()

	return datas.split(delimiter)
```

* 写文件
```
def write(file_path, datas):
	'''
	写文件
	:param file_path:
	:param datas: 字符串
	:return:
	'''
	with open(file_path, 'w+') as f:
		f.write(datas)
```

***