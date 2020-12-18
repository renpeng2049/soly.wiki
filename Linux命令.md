## 文件
1. 查看文件夹大小：du -ah --max-depth=1
2. 查看当前目录下大于800M的文件：find . -type f -size +800M
3. 按时间删除文件夹：find /data/ftp_server/panshi_common/ -type d -mtime +5 -exec rm -rf {} \;
4. 查询软件
````
rpm -qa | grep ruby
dpkg -l | grep ruby
yum list installed | grep ruby
yum list docker-ce --showduplicates |sort -r
````
5. 文件夹查找，grep -wirn "eureka.client.serviceUrl.defaultZone" --include "*.properties" ./
6. tcpdump -vvv -i any host 9.134.47.89 and 9.134.112.48 and port 2181