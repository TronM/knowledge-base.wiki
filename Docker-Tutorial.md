Docker相关技术的教程

## Docker

Java号称“一次编译，到处运行”。Docker则是：“一次封装，到处运行”。

常用命令：

* [docker run](#docker-run)
* [docker exec](#docker-exec)
* [docker start](#docker-start)
* [docker stop](#docker-stop)
* [docker restart](#docker-restart)
* [docker rm](#docker-rm)
* [docker stats](#docker-stats)
* [docker images](#docker-images)
* [docker pull](#docker-pull)

### docker run

创建新的容器，并执行命令

```
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

例子

```bash
$ docker run -v /doesnt/exist:/foo -w /foo -i -t ubuntu bash
```

### docker exec

在已经运行的容器中执行命令

```
docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
```

例子

```bash
# 首先，开启一个容器
$ docker run --name ubuntu_bash --rm -i -t ubuntu bash
# 在这个容器内，执行一条命令，命令会直接在后台执行
$ docker exec -d ubuntu_bash touch /tmp/execWorks
# 在这个容器内，执行交互的命令行
$ docker exec -it ubuntu_bash bash
```

### docker start

开启一个或多个停止的容器

```
docker start [OPTIONS] CONTAINER [CONTAINER...]
```

例子

```bash
$ docker start my_container
```

### docker stop

关闭一个或多个运行中的容器

```
docker stop [OPTIONS] CONTAINER [CONTAINER...]
```

例子

```bash
$ docker stop my_container
```

### docker restart

重启一个或多个容器

```
docker restart [OPTIONS] CONTAINER [CONTAINER...]
```

例子

```bash
$ docker restart my_container
```

### docker rm

删除一个或多个容器

```
docker rm [OPTIONS] CONTAINER [CONTAINER...]
```

例子

```bash
$ docker rm my_container
# 强制删除一个容器，多用于正在运行中的容器
$ docker rm --force my_container
# 删除所有已经停止的容器
$ docker rm $(docker ps -a -q)
```

### docker logs

查看一个容器的日志记录

```
docker logs [OPTIONS] CONTAINER
```

例子

```bash
$ docker logs my_container
# 显示最近500条日志记录
$ docker logs --tail=500 my_container
# 显示最近500条日志记录，并跟踪显示最新的日志
$ docker logs --tail=500 -f my_container
```

### docker stats

实时显示容器的资源使用状态

```
docker stats [OPTIONS] [CONTAINER...]
```

例子

```bash
$ docker stats
$ docker stats my_container
```

### docker images

列出本地镜像

```
docker images [OPTIONS] [REPOSITORY[:TAG]]
```

例子

```bash
$ docker images
$ docker images java:8
```

### docker pull

从镜像库中拉取一个镜像

```
docker pull [OPTIONS] NAME[:TAG|@DIGEST]
```

例子

```bash
docker pull debian:jessie
```

## Docker Compose

Docker Compose作为docker集群管理的基础, 实现了以代码来描述服务平台和框架。

### docker-compose.yml

Compose文件描述了一个服务中所有所需的容器，属性，及相互之间的依赖关系等。

例子

```
version: '3'
services:
  web:
    build: .
    depends_on:
      - db
      - redis
  redis:
    image: redis
  db:
    image: postgres
```

### 用法

在docker-compose.yml所在目录执行以下命令，可以创建，开启，删除此文件中定义的服务。

```
# 为一个服务构建，创建，开启，并载入容器
docker-compose up -d 
# 删除所有由up命令创建的镜像，容器，网络等
docker-compose down
# 为一个服务开启所有已经存在的相关容器
docker-compose start
# 关闭一个服务的所有已经存在的相关容器
docker-compose stop
# 重启服务
docker-compose restart
```

## Kubernetes

## OpenShift