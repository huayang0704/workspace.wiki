***

* [代码规范](http://www.codeceo.com/google-python-guide.html)
* 安装第三库
```
安装pip:curl -O https://bootstrap.pypa.io/get-pip.py, sudo python get-pip.py
安装matplotilib:  sudo python -mpip install matplotlib (http://matplotlib.org/faq/installing_faq.html#install-osx-binaries)
安装gcc:  sudo brew install gcc
安装spicy: sudo pip install spicy
安装sklearn: sudo pip install -U numpy scipy scikit-learn,#安装sklearn，我理解这个安装必须在pandas之前
-- 如果出现错误执行：Operation not permitted: '/tmp/pip-KQOdq8-uninstall/System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python/numpy-1.8.0rc1-py2.7.egg-info'
  sudo pip install numpy --upgrade --ignore-installed
  sudo pip install scikit-learn --upgrade --ignore-installed
安装pandas: sudo pip install pandas
```

* 查看版本信息
```
python -V 查看python版本
python -c "import sys;print sys.executable" 或者 which python  查看python安装位置 
python -c "import numpy; print numpy.version.version" 查看bumpy版本
python -c "import scipy; print scipy.version.version" 查看scipy版本
```

* [语法点](PythonSyntax)
* [特殊语法filter,map,reduce](PythonSpeical)
* [文件操作](PythonFile)
* [导包,引用文件](PythonImport)
* [中文分词](PythonJieba)
* [numpy操作](PythonNumpy)
* [pandas操作](PythonPandas)
* [时间](PythonTime)

```
start = time.strftime("%Y-%m-%d %H:%M:%S", time.localtime())
```