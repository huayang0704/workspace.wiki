***

###### Linux

***

* curl
  * get 制定编码
    * curl  -H "Content-Type: text/html; charset=UTF-8" "http://test"
  * post 
    * curl -d "a=1&b=1" "http://test"

***

* 查看文件大小
  * 查看当前目录的文件夹及文件大小
    * du -sh *

***

* 查找文件
  * find / - name filename

***

* 查找文件内容
  * grep "string" */*.pb

***

* 后台运行程序
  * nohup ping www.ibm.com &

***

***
* nc
  * 接受文件的主机: nc -l 4444 >/path/filename.txt
  * 传递文件的主机: nc hostname 4444 <filename.txt

***
 


