+ git reset --hard
+ git checkout -b local-branchname origin/remote_branchname  （检出远程分支）
+ git push origin local_branch:remote_branch  
这个操作，local_branch必须为你本地存在的分支，remote_branch为远程分支，如果remote_branch不存在则会自动创建分支。  
类似，git push origin :remote_branch，local_branch留空的话则是删除远程remote_branch分支。
+ git checkout . && git clean -df //放弃本地修改
+ git log --graph --decorate --oneline --simplify-by-decoration --all 查看分支图
+ git log --graph --decorate --oneline --all 

+ git config --local credential.helper store
+ git config --system --unset credential.helper
+ git credential-manager uninstall  --清除掉缓存在git中的用户名和密码


+ git submoudle update --init --recursive 
+ git submodule status
+ git submodule status --recursive