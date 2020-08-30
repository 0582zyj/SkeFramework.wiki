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