***

###### Linux

***

* [ab test](LinuxAbTest)

* 恢复.swp文件
  * vim -r .xxx.swp 保存即可

* curl
  * get请求&指定编码
    * curl -H "Content-Type:text/html;charset=UTF-8" "http://test"
  * post 请求
    * curl -d "a=1&b=1" "http://test"
***

* 查看文件大小
  * 查看当前目录的文件夹及文件大小
    * du -sh *
  * 查看整个磁盘情况
    * df -h
***

* 按照文件名查找文件
  * find / - name filename
***

* 查找文件内容
  * grep "string" */*.pb
***

* 后台运行程序
  * nohup ping www.ibm.com &      
***
* nc 传输文件
  * 先启动接受文件的主机: nc -l 4444 >/path/filename.txt
  * 再传递文件的主机: nc hostname 4444 <filename.txt
***
* 
