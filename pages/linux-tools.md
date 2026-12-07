---
published: true
title: Linux工具箱
layout: page
order: 1
---
## 操作系统
* Debian 13非常适合做vps系统，内存、硬盘占用都较低。
  
## 终端
* 看内存和存储用 `df -h`和`free -h`
* 记得用vim代替vi，vi很容易方向键乱码。
* 网络较卡时，用mosh代替ssh，mosh专为丢包网络设计。
* 用tmux代替screen，尤其是用mosh后，tmux自动的缓冲浏览模式(Ctrl-B/PgUp)非常好用。
  
## 网络

* 修改tcp参数，抗丢包，提高带宽利用率，下面的命令是单次生效，重启后丢失（因为bbr作为默认拥塞控制还是不太合适）。
  
```
sysctl net.ipv4.tcp_congestion_control
sudo modprobe tcp_bbr
sudo sysctl -w net.core.default_qdisc=fq
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr
```
* Rclone 网盘助手，一键安装 `curl https://rclone.org/install.sh | sudo bash`

  
## 性能
* 基本参数测试 `wget -qO- bench.sh | bash`
* 三网线路测试 `curl https://raw.githubusercontent.com/zhanghanyun/backtrace/main/install.sh -sSf | sh`
* cpu性能: `sysbench cpu run`, EYPC单核可以到4000。
* ip纯净测试，可以用类似[itdog](https://www.itdog.cn)这样的工具

## Web Server
* 考虑Https的支持，Caddy比Nginx方便太多，解决了证书自动续签的问题，而且配置文件也简单。
  
## Java
* [adoptium](https://adoptium.net/temurin/releases) 维护了一份旧java版本，对于很多官方源已经升级到新版java的系统非常合适，比如java8下载后解压到/opt/jdk8即可使用，而且和系统java也不冲突。
