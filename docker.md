## 声明

thanks[@jianingy](http://weibo.com/jianingy)

## 简介

"docker, the Linux Container Runtime, runs Unix processes with strong
guarantees of isolation across servers. Your software runs repeatably
everywhere because its Container includes any dependencies."

-- docker.io

docker 是一个基于 LXC (Linux Container) 的虚拟化管理系统。在 LXC 的基础 上进行了很多产品化的封装。docker 的出现促使 LXC 成为了一个简单易用高效 的虚拟化方案。相比于 LXC 本身， docker 将一些常见操作封装成了易用的接口， 例如：

* 虚拟镜像管理
* 磁盘卷挂载
* 网络地址管理
* 端口映射

整个 docker 分为两大部分：后台的管理进程以及命令行工具。他们之间通过 HTTP 协议的 REST API 进行通信。也正因为使用了 REST API， docker 非常易 于被集成到其他的系统里面。


## 安装


### Ubuntu 12.10 和 12.04

在 Ubuntu 上可以通过 dotCloud Team 的 PPA 软件源[fn:1]来安装 docker，

```
sudo add-apt-repository ppa:dotcloud/lxc-docker
sudo add-apt-repository ppa:dotcloud/docker-golang
sudo apt-get update
sudo apt-get install lxc-docker
```

安装完成后，docker 的后台管理进程会自动启动。


### CentOS / Redhat

docker.io 官方虽然并未提供对 CentOS 和 Redhat 的支持，却有个叫 http://nareshv.blogspot.jp/][Naresh Kumar 的热心小哥帮忙制作了完整的 docker 安装源。

在 CentOS / Redhat 上安装 docker 首先请先通过 =sestatus= 命令确定 SELinux 处于关闭状态。

```
$ sestatus
SELinux status:                 disabled
```

如果 status 不是 /disabled/ 就请讲 =/etc/selinux/config= 修改成下面的 样子，然后重启系统：

```
$ sudo cat /etc/selinux/config
SELINUX=disabled
SELINUXTYPE=targeted
```

docker 依赖的部分软件包来源于 EPEL，请先参考 EPEL 使用说明设置好 EPEL 软件源。

然后将 Naresh 的 hop5.in 软件源加入，

```
cd /etc/yum.repos.d
sudo wget http://www.hop5.in/yum/el6/hop5.repo
```

最后直接通过 YUM 安装安装 docker 即可。

```
# yum install docker-io
```

目前这个软件包安装出来的 docker 不能自动启动后台管理进程，需要我们手工 启动，

```
# docker -d
```

### 其他系统

其他系统可以直接安装 docker 的二进制预编译版本。 dotCloud 团队为此制作 了一个自动化安装脚本。只需要执行下面的命令就可以安装了，

```
curl -k https://get.docker.io/ | sudo bash -x
```

## 基本使用


### 下载镜像

docker 官方提供了很多可供使用的镜像。完全不需要自己花时间制作。下面以 安装一个 archlinux 系统讲解 docker 的基本使用方法，

首先通过 =search= 命令找到相关的镜像。

```
$ docker search archlinux
Found 8 results matching your query ("archlinux")
NAME                             DESCRIPTION
schmidh/arch-base                Basic Archlinux installation with base, base-devel, yaourt, packer-color, bash-completion and emacs-nox.
schmidh/cassandra                Archlinux Cassandra installation using JDK 7.25 and Cassandra 1.2.8.
schmidh/immutant                 Archlinux Immutant 1.0.0 installtion with Torquebox overlay, JDK 7.25, Clojure 1.5.1, leiningen 2.
schmidh/clojure                  Archlinux with Clojure and ClojureScript under Oracle JDK 7.25.
schmidh/vertx-clj                Archlinux Vert.x 2.0.1 installation with mod-lang-clojure 0.1.
schmidh/redis                    Archlinux Redis 2.6.15 installation.
schmidh/vertx-base               Archlinux Vertx 2.0.1 base installation.
schmidh/vertx-mod-redis          Archlinux Vertx mod-redis installation.
```

然后再通过 pull 命令把镜像拉倒本地。默认情况下，本地镜像文件会存储在 =/var/lib/docker/= 。在下载镜像前，请确认这里有足够的磁盘空间。

```
$ docker pull schmidh/arch-base
```

当镜像下载完成后，用 =images= 命令可以看到镜像的状态，

```
jianingy@jianingy:~$ docker images
REPOSITORY          TAG                 ID                  CREATED             SIZE
schmidh/arch-base   latest              046668e92037        2 days ago          67.5 MB (virtual 2.559 GB)
```

### 创建容器

有了镜像之后，就可以使用 =run= 命令来创建容器了。 =run= 后面给出命令都 会在容器内部执行。当命令执行完后，容器就会自动被销毁。（注意：只是容器 被销毁了，镜像还在）

```
$ docker run schmidh/arch-base cat /etc/os-release
NAME="Arch Linux"
ID=arch
PRETTY_NAME="Arch Linux"
ANSI_COLOR="0;36"
HOME_URL="https://www.archlinux.org/"
SUPPORT_URL="https://bbs.archlinux.org/"
BUG_REPORT_URL="https://bugs.archlinux.org/"
```

可以通过 =ps= 命令来查看运行过的容器的状态，

```
$ docker ps -l
ID                  IMAGE                      COMMAND               CREATED             STATUS              PORTS
38d527af1c26        schmidh/arch-base:latest   cat /etc/os-release   41 seconds ago      Exit 0
```

要想像使用虚拟机那样在容器内部执行各种命令，需要通过 =run= 命令来运行一 个容器内部的 shell 。

```
$ docker run -t -i  schmidh/arch-base  bash
[root@21cd774b1ac2 /]#
```

shell 进入交互后容器会一直存在，除非使用 =exit= 退出。这时可以打开另一 个窗口通过 =ps= 命令查看当前正在运行的容器状态。

```
$ docker ps
ID                  IMAGE                      COMMAND                CREATED              STATUS              PORTS
21cd774b1ac2        schmidh/arch-base:latest   bash                   About a minute ago   Up About a minute
```

### 保存修改

需要注意，无论在容器内做何种操作，原始的镜像都是不会被改变的。只有通过 =commit= 命令进行提交，才能把对镜像的修改保存下来。这类似于对虚拟机磁盘 做 snapshot。例如：在刚才的 /arch-base/ 镜像中安装了一个 nginx ，然后进 行保存：

```
docker run schmidh/arch-base  pacman -S --noconfirm nginx
$ docker ps -l
ID                  IMAGE                      COMMAND                CREATED             STATUS              PORTS
80db3f125bc7        schmidh/arch-base:latest   pacman -S --noconfir   31 seconds ago      Exit 0
$ docker commit 80db3f jianingy/arch-nginx
$ docker images
jianingy@jianingy:~$ docker images
REPOSITORY            TAG                 ID                  CREATED             SIZE
schmidh/arch-base     latest              046668e92037        2 days ago          67.5 MB (virtual 2.559 GB)
jianingy/arch-nginx   latest              57f55608a7b9        3 seconds ago       5.001 MB (virtual 2.564 GB)
$ docker run jianingy/arch-nginx /sbin/nginx -v
nginx version: nginx/1.4.2
$ docker run schmidh/arch-base /sbin/nginx -v
2013/09/02 08:42:11 Unable to locate /sbin/nginx
```

## 排错

### 虚拟机容器无法连接外网

#### Ubuntu

如果使用了 Ubuntu 的 UFW 管理防火墙策略，请在 =/etc/ufw/before.rules= 中加入，然后通过 =sudo service ufw restart= 重启 UFW 。

```
-A ufw-before-forward -i docker+ -j ACCEPT
```

#### 其他 Linux

可以使用下列命令开启主机对 docker0 接口的转发，

```
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -I FORWARD 1 -i docker+ -j ACCEPT
```

## 备注

[fn:1] 截止到目前为止 docker 官方最新版本是 0.6 。然而，官方提供的http://docs.docker.io/en/latest/installation/ubuntulinux/][软件 源总是出现 404 错误。目前比较稳妥的方法是从 dotCloud Team 的 PPA 软件 源安装 0.5.3 版本。