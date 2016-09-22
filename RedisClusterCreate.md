***


* 下载redis3.2.3
  * [http://download.redis.io/releases/redis-3.2.3.tar.gz](http://download.redis.io/releases/redis-3.2.3.tar.gz)

* 解压
  * gunzip redis-3.2.3.tar.gz 
  * tar -xvf redis-3.2.3.tar

* 编译
  * make
  * 如果出现 "致命错误：jemalloc/jemalloc.h：没有那个文件或目录"错误，用make MALLOC=libc
  * make install 将命令放到/usr/local/bin/下面

* 创建多个实例目录，如
  * mkdir 6379
  * mkdir 6380

* 复制配置文件到实例目录
  * cp redis-3.2.3/redis.conf 6379/
  * cp redis-3.2.3/redis.conf 6380/

* 修改redis.conf文件
  * vim redis-3.2.3/redis.conf 6379/

```
port 7000
daemonize yes
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
append only yes
bind 127.0.0.1 注释掉#bind 127.0.0.1，允许远程连接，也可以指定固定ip连接
将protected-mode yes修改为protected-mode no

```

  * 同理修改6380文件下的内容，注意端口

* 启动reads实例
  * cd 6379
  * nohup redis-server redis.conf &
  * cd 6380
  * nohup redis-server redis.conf &
  * ps -ef | grep redis 查看进程是否存在

