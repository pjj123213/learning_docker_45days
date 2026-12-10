1.docker分为client 和 host，client发送命令，host来响应

2.run命令运行在容器中，一个个容器可以看作一个个独立的运行环境，隔离冲突，即一个应用程序崩溃了也不会影响其他的，各个容器共享os内核，因此十分轻量，高密度，快速，跨平台

![截屏2026-12-08 19.12.18](/Users/paojiaoji/Library/Application Support/typora-user-images/截屏2026-12-08 19.12.18.png)

3.命令

docker pub就是镜像的集合

```terminal
docker pull docker.io/library/nginx:latest
						registry:仓库地址/namespace命命空间（作者名）/镜像:版本
```

```
docker images //查看所有的镜像
docker rmi //删除镜像
docker rm -f ... //强制删除某容器
```

```
docker ps //查看容器状态
```

```
docker run -p 80:80 //让容器内的网络环境与宿主机的网络环境一致，：前是宿主机，后是容器
docker run -v 宿主机目录：容器内目录 //让宿主机与容器的目录相互挂载，修改会影响彼此
```

```
//每次run都是开一个新的容器，如果只想对同一个容器进行启停，那么：
docker stop id或名字
docker start id或名字
docker create //只创建容器而不启动
```

4.容器内部表现的就像一个独立完整的操作系统，可以通过linux 命令查看进程

```
docker exec id ps -ef 查看容器内进程情况
```

5.dockerfile是制作image的图纸

6.在同一个子网里的容器可相互通信，通过名字即可，不需要ip地址（有，但不需要通过这个查找）

```
docker network create network1 //创建一个network1子网
docker run -d --network host nginx //创建并运行一个与宿主机网络连通的容器
```

7.多容器（容器编排技术）

docker compose 将多个docker run合并到了yaml文件里。同一个compose里的容器共享一个子网

```
docker compose up //将编写好的compose文件启动
docker compose stop
docker compose start
```

