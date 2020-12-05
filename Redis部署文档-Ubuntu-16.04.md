# 1-环境准备
* 操作系统：Ubuntu 16.04 64位>
* Redis安装包 【下载地址】
# 2-离线安装
## 2.1-下载Redis安装包
* 打开redis官方网站，建议下载稳定版本(stable)【https://redis.io/download】
## 2.2-上传安装包到服务器
* 进入下载的安装包的路径下，并查看安装包 ：
`使用cd和ls命令： redis-6.0.9.tar.gz`
* 上传redis-6.0.9.tar.gz：
`scp redis-6.0.9.tar.gz 服务器用户名@IP:服务器路径`  
## 2.3-登录服务器，到上个步骤的路径下解压安装包
`tar xzf redis-6.0.9.tar.gz`
## 2.4-移动解压文件到安装的路径
`mv redis-6.0.9 /home/server/redis/redis-6.0.9`
## 2.5-进入安装的路径 
`cd /home/server/redis/redis-6.0.9`
## 2.6-执行编译和生成命令
`sudo make`
## 2.7-执行安装命令
`sudo make install`
## 2.8-修改启动配置 redis.conf 
`vim /home/server/redis/redis-6.0.9/redis-conf`
* 设置远程连接
#注释掉它，以便让外网访问
`#bind 127.0.0.1`
* 后台进程方式启动
`daemonize yes`
* 设置登录密码 
`#requirepass foobared去掉注释，并将foobared改为自己的密码`
注意：进入Vim后可通过 /字符来快速查找定位
## 2.9启动Redis-Server
`cd /home/server/redis/redis-6.0.9/src`
`redis-server /home/server/redis/redis-6.0.9/redis.conf`
## 2.10-查看和进入Redis
`redis-cli`
# 3-在线安装
`sudo apt-get install redis-server`
