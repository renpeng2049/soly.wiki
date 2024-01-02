# dev环境安装mysql
## 添加MySQLYumRepository
RPM（Red Hat Package Manager）是一种常见的软件包管理工具，一般用于Red Hat系列的Linux发行版，如CentOS、Fedora等。RPM包是一种二进制安装包，其中包含了软件程序、配置文件、文档等等。RPM包可以通过命令行或图形界面进行安装、升级、卸载等操作。


````
sudo rpm -ivh package_name.rpm
````
其中，-i表示安装，-v表示显示详细信息，-h表示显示进度条。package_name.rpm为RPM包的文件名。（-U表示升级）


## 查看yum源与mysql包
上一步安装好了mysql yum源，可以在yum中查看源与包，
````
yum repolist all | grep mysql
````

````
yum install mysql-community-server
````

## 启动mysql
````
systemctl start mysqld.service
````

超级用户帐户'root'@'localhost'是被创造出来的。设置超级用户的密码并将其存储在错误日志文件中。若要显示它，请使用以下命令：
````
grep 'temporary password' /var/log/mysqld.log
````

通过使用生成的临时密码登录并为超级用户帐户设置自定义密码，尽快更改根密码：
````
mysql -uroot -p
````

````
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass4!';
````