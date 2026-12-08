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
```

