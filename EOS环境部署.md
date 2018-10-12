系统配置：ubuntu18.04,  内存4G以上，硬盘250G以上

## 1.主网最新代码编译构建
从github上克隆代码仓库到本地，使用递归参数进行更新子模块代码
git clone https://github.com/EOS-Mainnet/eos --recursive

## 2.编译代码
*  克隆代码会在当前目录下创建一个eos目录
*    cd eos
*    ./eosio_build.sh
  编译需要下载boost库，openssl库，mongodb库，MongoDB C & C++ drivers，secp256k1, WASM编译器
*  如果内存小于7G需要修改eos/scripts/eosio_build_ubuntu.sh里的找到“if [ "${MEM_MEG}" -lt 7000 ]; then”把7000 修改为4000
*  这些库可以使用别的工具下载，下载放置的路径要和eos/scripts/eosio_build_ubuntu.sh文件里的各个库制定路径一样
*  使用默认的安装下载方法时有可能会遇到下载安装MongoDB C & C++ drivers库出错问题，只要是MongoDB C & C++ drivers
  的版本和mongodb的版本对应不上的问题，可以手动修改eos/scripts/eosio_build_ubuntu.sh文件里下载MongoDB C & C++ drivers
  制定版本，默认是下载最新版本。

## 3.编译结束后设置mongodb配置
~/opt/mongodb/bin/mongod -f ~/opt/mongodb/mongod.conf &

## 4.安装编译出来的程序
*  cd build
*  sudo make install
* 默认安装到/usr/local/bin下，各个程序可以在这个目录下运行
* 也可以在编译后的目录下运行相关程序，目录为：eos/build/programs/

## 5.获取主网的配置genesis及config文件
*  mkdir /opt/EOSmainNet
*  cd /opt/EOSmainNet
*  git clone https://github.com/CryptoLions/EOS-MainNet.git ./
* genesis文件包含了创世块的内容,这个创世块和所有主网的节点的创世块是一样的,同步主网数据主要是读这个配置
* config.ini包含了主网服务器节点的信息（ip:port）、RPC服务器配置、产块信息设置和加载子模块插件设置等

## 6.启动节点程序
* 分别复制/opt/EOSmainNet下的genesis.json和config.ini到~/.local/share/eosio/nodeos/config目录和eos/build/programs/nodeos目录下
* 运行节点
*  cd build/programs/nodeos
*  nodeos --genesis-json genesis.json(第一次运行需要设置参数，后面再重新运行不需要带参数了)

## 7.更新代码
* cd到在代码本地仓库目录(eos)下git pull,然后再git tag，最后git checkout xxx(分支版本号)。git branch命令检查一下检查代码是否成功
* 如果本地修改过代码需要get stash，然后再git checkout xxx(分支版本号)
* 编译./eosio_build.sh
* cd build
* sudo make install 
* 重启nodeos程序

## 8.调试cleos命令
* 系统内直接调用cleos命令进行查块信息、创建钱包、创建密钥对、创建账号、设置合约、创建Token、设置Token、生成代币、发布代币等操作
* 参考连接：https://www.jianshu.com/p/9b89293a47de
* 参考连接的调用cleos命令实例是在测试版本的代码下进行调试，主网的创建账号与测试版本不一样，使用cleos system newaccount命令
* DAPP调用cleos命令或者在win系统下使用curl插件进行调用cleos命令

9.调试keosd命令
* 钱包管理模块
* 主网下创建钱包需要cleos程序传入wallet服务器url,这个url需要与用户目录下的eosio-wallet/config.ini（启动nodeos节点时会生成这个路径）配置文件里的“http-server-address =”
*  一致，比如：cleos --wallet-url http://127.0.0.1:8889 wallet create -n kc(钱包名)
* 创建账号也是类似：cleos --wallet-url http://127.0.0.1:8889 system newaccount...

