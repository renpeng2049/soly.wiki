# 类型关键字
1. host(缺省类型): 指明一台主机，如：host 210.27.48.2
2. net: 指明一个网络地址，如：net 202.0.0.0
3. port: 指明端口号，如：port 23

# 确定方向关键字
1. src: src 210.27.48.2, IP包源地址是210.27.48.2
2. dst: dst net 202.0.0.0, 目标网络地址是202.0.0.0
3. dst or src(缺省值)
4. dst and src

# 协议的关键字：缺省值是监听所有协议的信息包
fddi,ip,arp,rarp,tcp,udp

# 其他关键字
gateway,broadcast,less,greater