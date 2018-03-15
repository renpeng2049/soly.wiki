1. 文件数和线程数不够
vim /etc/security/limits.conf
* soft nofile 65536
* hard nofile 131072
* soft nproc 2048
* hard nproc 4096

2. vm map count不够
vi /etc/sysctl.conf
vm.max_map_count=655360