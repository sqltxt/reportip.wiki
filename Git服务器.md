#  树莓派：
## 用户
> 1. `sudo adduser git`  #创建时有密码
> 2. `su git`  
> 3. `mkdir .ssh && chmod 700 .ssh`  
> 4. `touch .ssh/authorized_keys && chmod 600 .ssh/authorized_keys` 
## 仓库
> 1. `cd /home/git`  
> 2. `mkdir test.git `#仓库名字  
> 3. `cd test.git`  
> 4. `git --bare init `#初始化仓库

***

# GitBash:
## 公钥
> 1. `ssh-keygen`  
> 2. `ssh-copy-id user@host`  #host可以为IP（外网）
> 3. `ssh-keygen -R [New IP]`  #IP更改时使用
## 使用
### 创建者
> 1. `ssh git@[your IP]`  #测试无密码登录
> 2. `cd test`  #切换到本地库
> 3. `git remote add origin git@[your IP]:/home/git/test.git`  #增加远程库
> 4. `git add .`
> 5. `git commit -m "test"`
> 6. `git push git@[your IP]:/home/git/jx.git`
### 其他人
> 7. `git clone git@[your IP]:/home/git/jx.git`
> 8. `git config --global user.name "John Doe"`
> 9. `git config --global user.email johndoe@example.com`  
***

***
## 关闭ssh git@gitserver登录
> 1. `cat /etc/shells`  #查看git-shell是否已经存在，如果没有....
> 2. `which git-shell`  #确保git-shell已经安装
> 3. `sudo vi /etc/shells`  #加入上一条命令返回的路径
> 4. `sudo chsh git` #输入git-shell路径，通常是/usr/bin/git-shell