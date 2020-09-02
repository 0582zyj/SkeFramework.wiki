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
> 下载地址：https://nodejs.org/dist/v12.18.3/node-v12.18.3-linux-x64.tar.xz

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
MongoDB的数据存储在data目录的db目录下，但是这个目录在安装过程不会自动创建，所以你需要手动创建data目录，并在data目录中创建db目录。除此之外还要为Mongodb配置日志。
> 创建文件：mkdir data 

> 创建日志：touch log
注意：/data/db是MongoDB默认的启动的数据库路径(--dbpath)

## 3.5启动mongodb
> 启动命令[要进入bin]：./mongod --dbpath=/usr/local/apps/mongodb/data/ --fork --logpath=/usr/local/apps/mongodb/log

# 4 安装YAPI
## 4.1 在线安装yapi
> npm install -g yapi-cli --registry https://registry.npm.taobao.org
## 4.2 启动Yapi
>yapi server
# 5 使用PM2启动YAPI
## 5.1在线安装PM2
> npm install –g pm2
## 5.2启动
> pm2 start /usr/local/apps/yapi/my-yapi/vendors/server/app.js
***
备注：后面是yapi的实际安装路径

结束：至此，yapi已经部署完毕，大家可按照启动提示的地址打开yapi，按照提示进行自动化yapi配置即可。