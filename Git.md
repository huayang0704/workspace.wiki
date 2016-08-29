***

* 添加忽略文件的方式


  * 方式一，全局设置排除文件，对所有的项目所有coder有效

```

1. 创建 .gitignore文件
2. 放到了Git默认的Home路径下
3. 使用命令方式可以配置全局排除文件 git config --global core.excludesfile ~/.gitignore

```

  * 方式二,对同一个项目的所有coder有效

```

1. 创建 .gitignore文件
2. 放到项目的根目录(src同目录)
3. 提交推送到远程仓库

```

  * 方式三，对自己有效

```

1. 将要排除的文件或者目录添加到 .git/info/exclude

```

***

* [高级命令](http://www.kuqin.com/shuoit/20160201/350402.html)

* 将项目推送到远程仓库
  * 

* fatal: Authentication failed for 'http://huayang:Huay0704@git.intra.weibo.com/datastrategy/weistreamng.git/'

* 用户名和密码不对，修改用户名和密码

* git config --list
* git config --global user.name "huayang"
 git config user.email huayang0704@gmail.com

 * git config --global remote.origin.url "http://@git.intra.weibo.com/datastrategy/weistreamng.git"
 * git config --global remote.origin.url "http://git.intra.weibo.com/datastrategy/weistreamng.git"

* git config --unset remote.origin.url
* 删除全局变量：git config --global --unset remote.origin.url

* 需要先pull才能push
 * git pull
 * git push origin feedback





