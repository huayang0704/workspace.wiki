***

###### Mac information


***

##### 工具

* [屏幕画笔](http://jingyan.baidu.com/article/a3f121e4a65267fc9152bb4d.html)
* [玩转Mac](https://testerhome.com/topics/3045)
* [威锋网-mac软件](http://www.feng.com)

***

* 终端目录颜色设置
```
export CLICOLOR=1
export LSCOLORS=exfxaxdxcxegedabagacad
```
* [服务器空闲时保持连接](https://www.jianshu.com/p/31ea8c46487b)

* 语法高亮显示

```
mkdir -p ~/.vim/{ftdetect,indent,syntax} && for d in ftdetect indent syntax ; do curl -o ~/.vim/$d/scala.vim https://raw.githubusercontent.com/gchen/scala.vim/master/scala.vim; done
echo "syntax on" >>~/.vimrc 
```

* 卸载jdk

```
命令行运行：sudo rm -rf /Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk
其中jdk1.8.0_40.jdk是我的jdk版本；要想查看jdk版本可用：ls /Library/Java/JavaVirtualMachines/
```

* 查看内存
```
1、打开可视化应用"活动监视器"
2、top -> 0 -> size -> 回车
3、vm_stat

```

* 取消右下角的图标显示
偏好设置 -> dock(程序坞) -> 取消勾选 "在程序坞中显示最近使用的应用程序"

***