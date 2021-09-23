## 生成jks

```
./keytool -genkey -alias springboot1 -storetype PKCS12 -keyalg RSA -keysize 2048 -keystore keystore.p12 -validity 3650
```
p12文件放到工程目录resources目录

增加配置
````
server.ssl.enabled=true
server.ssl.key-store=./src/main/resources/keystore.p12
server.ssl.key-store-password=123456
server.ssl.keyStoreType=PKCS12
server.ssl.keyAlias=springboot1
```


### 导出证书

````
./keytool -export -alias springboot1 -storepass 123456 -file casserver.cer -keystore keystore.p12
````



### 导入trustcerts

到jre/lib/security目录
````
 ../../bin/keytool -import -trustcacerts -alias casclient -storepass changeit -file casserver.cer -keystore cacerts
````