1. 生成jks

```
./keytool -genkey -alias springboot1 -storetype PKCS12 -keyalg RSA -keysize 2048 -keystore keystore.p12 -validity 3650
```
p12文件放到工程目录resources目录

增加配置
```
server.ssl.enabled=true
server.ssl.key-store=./src/main/resources/keystore.p12
server.ssl.key-store-password=123456
server.ssl.keyStoreType=PKCS12
server.ssl.keyAlias=springboot1
```


2. 导出证书

```
./keytool -export -alias springboot1 -storepass 123456 -file casserver.cer -keystore keystore.p12
```



3. 导入trustcerts

到jre/lib/security目录
```
 ../../bin/keytool -import -trustcacerts -alias casclient -storepass changeit -file casserver.cer -keystore cacerts
```


4. openssl将key与证书转为p12
````
openssl pkcs12 -export -in local.fusionbank0813-base64.cer -inkey key.txt -out oftp.p12 -name  vb_fund_et
````

5. p12转keystore
````
keytool -importkeystore -srckeystore oftp.p12 -srcstoretype PKCS12 -deststoretype pkcs12 -srcstorepass 123456 -alias  vb_fund_et -deststorepass 123456 -destkeypass 123456 -destkeystore oftp.keystore
````