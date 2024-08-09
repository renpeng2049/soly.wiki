1. mysql授权
````
GRANT ALL PRIVILEGES ON *.* TO 'renpeng'@'192.168.56.1' IDENTIFIED BY 'uxin.com' WITH GRANT OPTION;

FLUSH PRIVILEGES;
````

创建用户
create user 'canal-rp'@'9.134.112.48' identified by 'canal';


grant SELECT, REPLICATION SLAVE, REPLICATION CLIENT ON *.* to 'canal-rp'@'9.134.112.48' with grant option;

2. mysqldump
````
./mysqldump -h localhost -uroot -ptest  --databases cmdb  > cmdb.sql
//参数-t no-create-info
//参数-d no-data

mysqldump -h localhost -uroot -pdevRoot1234 --set-gtid-purged=OFF  --databases wallet  > wallet.sql

mysql -h localhost -u root -p test < /home/cmdb.sql --default-character-set=utf8

````