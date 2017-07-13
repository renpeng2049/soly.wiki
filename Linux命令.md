## 文件
1. 查看文件夹大小：du -ah --max-depth=1
2. 查看当前目录下大于800M的文件：find . -type f -size +800M

## 查找软件包
1. yum list installed | grep xxx  【查找已安装的包】
2. rpm -qa | grep xxx  【查找已安装的包】
3. rpm -ql [package-name]  【显示安装的软件包详细信息】