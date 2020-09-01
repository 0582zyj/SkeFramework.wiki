# 1. 环境准备
* 操作系统：Ubuntu 5.4.0-6ubuntu1~16.04.10
* 基础依赖：
> nodejs>7.6;
> mongo>db>2.6;
> git;

# 2. nodejs安装
### 2.1 在线安装
* 敲入安装命令：
> `sudo apt install nodejs`
* 查看nodejs版本:
> `node -v`
### 2.2 离线安装
* 下载安装包，上传到服务器
> 路径：/usr/local/apps/

> 解压：tar –xvf node-v10.16.0-linux-x64.tar.xz

> 重命名文件夹：mv node-v10.16.0-linux-x64 nodejs
* 设置全局变量
> export NODE_HOME=/usr/local/apps/nodejs

> export PATH=$NODE_HOME/bin:$PATH

* 编译/etc/profile使配置生效

> source /etc/profile

* 查看nodejs版本:
> `node -v`

# 3. Mongodb安装
## 3.1将安装包拷贝内网服务器上，并解压
> 下载地址： https://www.mongodb.com/try/download/community

> 路径：/usr/local/apps/

> 解压：tar –zxvf mongodb-linux-x86_64-4.0.11.tgz

> 重命名文件夹：mv mongodb-linux-x86_64-4.0.11 mongodb

## 3.2设置环境变量

> export PATH=/usr/local/apps/mongodb/mongodb/bin:$PATH

## 3.3/etc/profile使配置生效

> source /etc/profile

## 3.4创建数据库目录和日志文件
MongoDB的数据存储在data目录的db目录下，但是这个目录在安装过程不会自动创建，所以你需要手动创建data目录，并在data目录中创建db目录。

除此之外还要为Mongodb配置日志。

> 创建文件：mkdir data 

> 创建日志：touch log

注意：/data/db是MongoDB默认的启动的数据库路径(--dbpath)

mkdir –p /data/db
## 3.5修改mongodb配置文件
若mongodb无法启动，需要更改配置文件，在mongodb目录下新建etc/mongodb.conf

配置正确的db路径和端口号

## 3.6启动mongodb
> 启动命令[要进入bin]：./mongod --dbpath=/usr/local/apps/mongodb/data/ --fork --logpath=/usr/local/apps/mongodb/log

