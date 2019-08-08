***

#### Linux

* [Linux常用命令](LinuxTmp)
  * [ssh无密码验证](LinuxSSH)
  * [压缩&解压](LinuxCompress)
  * [sed](LinuxSed)
  * [目录](LinuxDirectory)
  * [权限](LinuxPermission)

* [Linux安装](LinuxInstall)
* [Linux Shell]()
  * [Shell脚本编程基础]()
  * [高级Shell脚本编程]()
  * [高级Shell脚本编程主题]()

* [awk](awk)
* [sed](sed)

* 添加用户&root权限

```
useradd huayang
passed huayang
1.运行visudo（或者vi /etc/sudoers）命令
2.在 root    ALL=(ALL)       ALL下面添加一行
     huayang ALL=(ALL)       NOPASSWD: ALL （注意空格）

```

* screen 用法
```
screen -S xName   //创建名为xName的session，同时进入该session
ctl + a, 再按 d  //退出session
screen -ls // 查看session状态,如果在session中状态为Attached,如果退出状态则为Detached
screen -r xName //进入session状态 (Detached状态)
screen -x xName //进入session状态 (Attached状态)
exit //在session中执行表示退出session
screen -wipe  //清除状态为Dead的session

//在session中执行
ctl + a, 再按c  //创建新窗口
ctl + a, 再按w  //左下角显示所有窗口, 带*符号的表示是当前窗口
ctl + a, 再按"  //列出所有窗口
ctl + a, 再按[0-9] //跳转到指定数字的窗口
ctl + a, 再按n   //跳转到下一个窗口
ctl + a, 再按p   //跳转到前一个窗口
ctl + a, 再按k   //kill掉当前窗口
ctr + a, 再按A(大写)  //修改当前窗口的名称

```

* tmux用法
```


```









```

