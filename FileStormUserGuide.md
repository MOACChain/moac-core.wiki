## FileStorm 用户指南

FileStorm是在墨客子链上实现的基于IPFS的去中心化存储平台。这个平台的用户有三类。

1. 存储提供方：
存储提供方将会提供用于存储的硬件设备，如带大容量硬盘的电脑，或者订制的硬件盒子。设备需要安装FileStorm程序，用来链接墨客FileStorm子链，和IPFS网络。为FileStorm提供存储可以得到收益，就是俗称的存储挖矿。

1. 应用部署方：应用部署方为FileStorm子链的创建者。他们可以搭建一个专门的子链为自己的应用做存储。应用部署方需要承担运营FileStorm子链的费用（墨客也会做为应用部署方部署一条FileStorm子链供用户使用。）

1. 存储使用者：存储的使用者通过使用应用部署方部署的应用来存储和读取文件。存储使用者无需为使用FileStorm付费。但是可能要承担使用应用的费用。

我们的用户指南将根据用户的不同，，分成三部分。

### 存储提供方

运行FileStorm子链需要安装下面四个模块

* SCSServer - 墨客子链节点程序。
* redis - 本地数据库，用于存储文件公共哈希和私密哈希的对应。
* IPFS Daemon - 文件以IPFS的方式存储的主要平台。

这些模块可以用以下的方式一个一个下载安装，也可以用Docker的方式安装。先介绍一个一个下载安装流程。以Macbook为例：

redis：
```
sudo apt update
sudo apt full-upgrade
sudo apt install build-essential tcl
curl -O http://download.redis.io/redis-stable.tar.gz
tar xzvf redis-stable.tar.gz
sudo apt install redis-server
```
ipfs
可以从这个链接[下载](https://dist.ipfs.io/#go-ipfs)最新版本ipfs软件包。我们以ubuntu版本为例
```
wget https://dist.ipfs.io/go-ipfs/v0.4.17/go-ipfs_v0.4.17_linux-amd64.tar.gz
tar xvfz go-ipfs_v0.4.17_linux-amd64.tar.gz
sudo mv go-ipfs/ipfs /usr/local/bin/ipfs
```

scsserver 可以从这个[链接](https://github.com/MOACChain/moac-core/releases/tag/v0.9)下载最新版本。我们以ubuntu版本为例。

也可以从这里下载Docker版本。关于Docker的安装和使用，可以看着里：[Get Started with Docker](https://docs.docker.com/get-started/).

#### 设置

设置文件是../config/userconfig.json

VnodeServiceCfg的设置是从 [Node info - Testnet](https://nodes101.moac.io/)上，找到Vnode Protocol Pool下面的任何一个Vnode/Port组合加上。
Beneficiary设置成SCS节点收益的受益人钱包地址。


服务器上必须把下面的端口打开:
* 4001
* 5001
* 8080

#### 运行

第一次使用必须先生成IPFS文件库

```
ipfs init
````

然后就可以运行FileStorm了。FileStorm可以调用下面的脚本运行。

```
cd scsserver
./run_filestorm_scs.sh
```

脚本代码如下，在后台调用四个模块
```
#!/bin/bash  
echo "Starting FileStorm SCS--"

nohup ipfs daemon > ipfs.out 2>&1 &
echo "IPFS Daemon started."

nohup redis-server > ipfs.out 2>&1 &
echo "Redis Server started. "

nohup ./ipfs_monkey > ipfs.out 2>&1 &
echo "IPFS Monkey started."

nohup ./scsserver > scs.out 2>&1 &
echo "SCS started."
```

可以用调用下面的脚本停止。

`./stop_filestorm_scs.sh`

脚本代码如下，关闭四个模块
```
#!/bin/bash  
echo "Stoping FileStorm SCS--"
pkill ipfs_monkey
pkill redis-server
pkill ipfs
pkill scsserver
echo "FileStorm SCS Stopped."
```

*为了让子链节点正常使用，我们还需要给每个子链节点地址打0.5个Moac。*

#### 监测

可以用下面的指令检测程序运行进程

`tail -f scs.out`

### 应用部署方

1. 本地必须开一个vnode连接到Moac testnet上。在
https://github.com/MOACChain/moac-core/releases
下载Nuwa1.0.2
1. 用下面的指令开启vnode `
./moac --testnet --rpc --rpccorsdomain "http://wallet.moac.io" console`
1. 打开 http://wallet.moac.io 
1. 发合约 DeploySubChainBase.sol
1. 从 [Node info - Testnet](https://nodes101.moac.io/) 上找SubChainProtocolBase pool地址和 Vnodeproxy pool地址
1. 发子链合约 FileStormMicroChain.sol
1. 注册检测子链
1. 子链浏览器检测

### 存储使用者

1. 调用子链合约 FileStormMicroChain.sol存储文件。

（to be continued.)