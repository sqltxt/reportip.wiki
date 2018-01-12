#  树莓派：
## 用户
1.`sudo adduser git`  
2.`passwd git`  
3.`su git`  
4. `mkdir .ssh && chmod 700 .ssh`  
5. `touch .ssh/authorized_keys && chmod 600 .ssh/authorized_keys` 
## 仓库
1. `sudo apt-get install wget git-core`  
2. `sudo apt-get install ssh`#若安装ssh不需要这一步  
3. `sudo mkdir git `#创建一个文件夹存放git服务器的文件  
4. `cd /home/git`  
5. `mkdir test.git `#仓库名字  
6. `cd test.git`  
7. `git --bare init `#初始化仓库

***

# GitBash:
## 公钥
> `ssh-keygen`  
> `ssh-copy-id user@host`   
> `ssh user@host`  
> `ssh-copy-id username@hostname`将你的SSH公钥复制到远程主机，开启无密码登录 – 简单的方法
## 使用
1. `$ ssh -T git@[your IP]`测试链接
1. `git remote add origin git@[your IP]:/home/git/test.git`#增加远程库
2. `git add .`
3. `git commit -m "test"`
4. `git push git@[your IP]:/home/git/jx.git`
#xxx.xxx.xxx.xxx是树莓派服务器的IP地址
5. ` git clone git@[your IP]:/home/git/jx.git`
***
