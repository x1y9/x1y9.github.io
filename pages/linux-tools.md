---
published: true
title: Linux工具箱
layout: page
order: 1
---

## 终端
* 记得用vim代替vi，vi很容易方向键乱码。
* 用tmux代替screen，通过 echo "set -g mouse on" >> ~/.tmux.conf 配置tmux支持鼠标滚屏。
  
## 网络

* 修改tcp参数，抗丢包，提高带宽利用率，下面的命令是单次生效，重启后丢失（因为bbr作为默认拥塞控制还是不太合适）。
  
```
sysctl net.ipv4.tcp_congestion_control
sudo modprobe tcp_bbr
sudo sysctl -w net.core.default_qdisc=fq
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr
```
