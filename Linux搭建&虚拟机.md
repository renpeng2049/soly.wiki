# 虚拟机网路配置
虚拟机提供四种主要的上网模式，其中NAT和host-only为我们用的较多的方式。NAT最简单，是搭建初期常用的上网方式。host-only功能强大，是虚拟机主要的应用场景。  
一般虚拟需要使用NAT + host-only 双网卡模式。

## 上网方式1 -- NAT网络
NAT网络，最简单的网络配置方式。只需在虚拟机全局配置中增加NAT网络(参数默认)，虚拟机实例设置网络模式为NAT网络，即可直接上网。  
NAT网络模式使虚拟机通过主机上网，但是虚拟机对所有网络拓扑皆不可见，这显然不是我们想要的。

## 上网方式2 -- host-only
虚拟机默认会在主机创建一个host-only网卡，虚拟机通过此网卡组建一个局域网，并且主机通过此网卡可以访问到虚拟机。  

增加一块网卡，配置mac地址、uuid、ipaddr、netmask。

# CentOS
## CentOS7 新特性
CentOS7 去掉了ifconfig和iptables,改用ip 和firewalld替代

### firewalld
+ 列出开放的端口，firewall-cmd --list-ports
+ 增加端口策略，firewall-cmd --zone=public --add-port=80/tcp --permanent
+ 刷新生效，firewall-cmd --reload

### samba
samba服务实现linux与windows间的文件共享

1. systemctl restart smb
2. 防火墙放行，firewall-cmd --permanent --zone=public --add-service=samba
1. smbclient -L localhost -U lxl