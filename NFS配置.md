# linux安装NFS server
1. yum install rpcbind nfs-utils
2. vim /etc/exports, 添加/data/study *(rw,sync,insecure,all_squash)
3. service rpcbind start
4. service nfs start