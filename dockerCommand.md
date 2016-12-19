***

* 启动&停止docker服务
```
sudo systemctl start docker
sudo systemctl stop docker
```

* dockerfile方式创建镜像
```
docker build -t imageName .
```

* 查看所有镜像
```
docker images
```

* 正在运行的镜像
```
docker ps
```

* 停止的镜像
```
docke ps -a(-l)
```

* 删除镜像
```
docker rmi imageId
```

* 删除停止的容器
```
docker rm containerId
```

* 启动&停止容器
```
docker run -d -p 8081:8080 repository:tag
docker stop containerId
```

* 进入停止的容器
```
docker run -it containerId(imageId) /bin/bash
```

* 进入运行的容器
```
docker exec -it -v /home/hadoop:/data containerId /bin/bash
```

* 提交docker
```
sudo docker commit 641b8af48c92 slave
```

* 批量删除运行和停止的容器
```
docker kill $(docker ps -a -q)
```

* 删除启动失败的容器
```
docker rm $(docker ps -a -q)
```

* 查看日志
```
docker logs containerId
```

***