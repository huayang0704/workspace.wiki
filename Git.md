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






