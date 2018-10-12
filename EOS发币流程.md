

#### （1）生成钱包: cleos -u http://192.168.1.155:58888 --wallet-url http://192.168.1.155:58900 wallet create -n qaz(钱包名) --to-console
     注:记录下钱包私钥 PW5J5huEziTMCB2vJy8PZ8yKfsMowinf9RTho5XKTuRfUs5Sf1pzR
        http://192.168.1.155:58888 为cleos命令行客户端的IP和端口
        http://192.168.1.155:58900 为钱包客户端的IP和端口

#### （2）生成私钥公钥对:cleos -u http://192.168.1.155:58888  --wallet-url http://192.168.1.155:58900 create key --to-console
      注:记录下共私钥
        Private key: 5JJFr63JEZwzeFrZYLXfrsbc9WsSAdg7FPzk5zqCsa3ZTGG3kw6
        Public key: EOS7APCooyjLHaoposZCgR3gN6R2EQRyrQ6xwSzVCrQXkxH4s1Cof
#### 解锁 cleos -u http://192.168.1.155:58888 --wallet-url http://192.168.1.155:58900 wallet unlock -n qaz(钱包名)

#### （3）把私钥导入钱包：cleos -u http://192.168.1.155:58888  --wallet-url http://192.168.1.155:58900 wallet import -n qaz(钱包名) --private-key (私钥) 
     注：a.私钥从第2步获取

* 打开 /root/.local/share/eosio/nodeos/config/config.ini
* signature-provider = EOS6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV=KEY:5KQwrPbwdL6PhXujxW37FSSQZ1JiwsST4cqQzDeyXtP79zkvFD3
* 前面是公钥 后面是私钥 把私钥导入钱包
* 再次导入此私钥至钱包

#### （4）生成账号：cleos -u http://192.168.1.155:58888  --wallet-url http://192.168.1.155:58900 create account eosio name(要生成的账号名) key (生成的公钥)
     注：a.要生成的账号名规则:只能是".12345abcdefghijklmnopqrstuvwxyz"
         b.公钥从第2步获取
	 c.eosio是默认系统账号

#### （5）账号与合约绑定（发币用户才需此步，生成币、发币、转账）合约账号cleos -u http://192.168.1.155:58888  --wallet-url http://192.168.1.155:58900 set contract eosio.token /home/slionx/eos/build/contracts/eosio.token -p eosio.token
     
     注:eosio.token 为执行合约的账号
 	/home/slionx/eos/build/contracts/eosio.token为合约路径


#### （6）生成币:cleos -u http://192.168.1.155:58888  --wallet-url http://192.168.1.155:58900 push action eosio.token create '[ "eosio.token", "3000000000.0000 eos"]' -p eosio.token  代币名需大写
     注:eosio.token 为第5步设置执行合约的账号
        [ "eosio.token", "3000000000.0000 eos"]中的eosio.token为执行发币的账号

#### （7）发币：cleos -u http://192.168.1.155:58888 --wallet-url http://192.168.1.155:58900 push action eosio.token issue '["eos.liutong","1000000000.0000 eos","use liu tong"]' -p eosio.token
     注:eosio.token 为第5步设置执行合约的账号
        ["eos.liutong","1000000000.0000 eos","use liu tong"]中的eos.liutong为接收币的账号

（8）转账：cleos -u http://192.168.1.155:58888 --wallet-url http://192.168.1.155:58900 push action eosio.token transfer '["rlppgb2s4zge","a5kxpwoh31qz","1.0000 eos","use kong tou"]' -p rlppgb2s4zge
     注：a.eosio.token 为第5步设置执行合约的账号
         b.["rlppgb2s4zge","a5kxpwoh31qz","1.0000 eos","use kong tou"]中的rlppgb2s4zge为转账人；a5kxpwoh31qz为接收人,；"1.0000 eos"为要转的钱数，小数精确4位
         c.-p rlppgb2s4zge为转账人（授权）

（9）查询账号信息包含余额：cleos -u http://192.168.1.155:58888  --wallet-url http://192.168.1.155:58900 get account rlppgb2s4zge
     注：a.rlppgb2s4zge 为要查询的账号

#### （10）查询余额:cleos -u http://192.168.1.155:58888  --wallet-url http://192.168.1.155:58900 get currency balance eosio.token a5kxpwoh31qz
     注:eosio.token为第5步设置执行合约的账号
        a5kxpwoh31qz为要查询的账号