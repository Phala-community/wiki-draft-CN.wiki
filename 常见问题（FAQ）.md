## 一般流程常见问题
### 1.为什么我一直认证不上 / 认证出现红色标签
测试币不够。让工作人员给你转币，或者等第二天继续领币。
### 2.为什么我领不了测试币
币用没有设置用户名。
### 3.币用如何设置用户名
![](https://cdn.nlark.com/yuque/0/2020/png/1742275/1595517813727-802c4a14-2e21-499b-8497-234150c7dbc5.png?x-oss-process=image%2Fresize%2Cw_443)
![](https://cdn.nlark.com/yuque/0/2020/png/1742275/1595517824581-c64c177d-4978-4bc7-9b97-38a5186ec3e4.png?x-oss-process=image%2Fresize%2Cw_444)
### 4.怎么提案投票投不了 / 议会投票投不了
输入的投票费太多了。建议输入5个。
### 5.为什么每次要扣125个PHA？
请仔细查看，是扣 125 micro PHA，这 = 0.125 PHA。
### 6.怎么领奖 / 多久打币 
鉴于还有功能没有开发完，我们将在最后一个功能开发完成后把 10 PHA发放到您的以太坊钱包~
### 7.怎么看不见我的PHA
请在群内回复 视频教程 → 如何在钱包内添加 PHA
### 8.以下错误怎么解决
Error while dialing /dns/telemetry.polkadot.io/tcp/443/x-parity-wss/%2Fsubmit%2F: Custom { kind: Other, error: Other(B(A(Transport(ResolveError { domain_name: "telemetry.polkadot.io", error: Custom { kind: Other, error: "failed to lookup address information: Temporary failure in name resolution" } })))) }
2020-07-19 00:05:46   Syncing 22.0 bps, target=#14892 (1 peers), best: #10939 (0xf733…4443), finalized #10939 (0xf733…4443),  21.2kiB/s  0.4kiB/s
2020-07-19 00:05:47  Discovered new external address for our node: /ip4/112.93.255.201/tcp/30333/p2p/12D3KooWRmyyn4it51aWwD5CEh5bqN4A4Ya6aoNZ5P7YptTFVM2j
这个是网络不稳定，但不是错误，只是警告而已
### 9.TEE、GATEKEEPER、NODE什么区别
node：普通全节点
TEE：地址已经完成TEE注册，但没有被选上gatekeeper
GK：已经被选上gatekeeper
### 10.3.0是必须升级的吗
守门人必须升级 节点无所谓 

## 守门人常见问题
### 1.为什么在觉醒点面板里别人都是GK我是TEE
Gatekeeper名额不够，还没有当上。请静候下一轮名额开放。
node：普通全节点
TEE：地址已经完成TEE注册，但没有被选上gatekeeper
GK：已经被选上gatekeeper
### 2.守门人的门槛
守门人需要一年以上的linux运维经验
### 3.注册tee出现图1，也运行了App
![](https://lh5.googleusercontent.com/NrgpDfk0kd5vjrx9if4_qWa9_-MckUEJNzBzeoulkmkmvGlgQFSWv-OIm7Pn2Xbv-0f1Uwig0gOvXNCGAijLIUZ4Gf2Eb1SRBaBjCgdjl9H-2BXnhJgsJrxE9FWAKYORvHyH5a78)
![](https://lh5.googleusercontent.com/XV-B9wEejErcukotsGiSGJz6ewFDy1aKTkAmORexQ86soOZWO24O2TqoGeB_hI8fCoBc0vDvt9K-TDF0z0JdyD-G9DVmS0Es1z3ROz9v9jz2aBLiYpmn95XXc6zcmValudbfs3dD)
可能sgx的驱动没安装成功，而且这个必须是UEFI模式启动
### 4.这个守门人必须是固定IP吗？
不必须。但如果是内网IP，有一定风险掉线。测试网不太要紧
### 5.tee这个地方，提示缺依赖库。不知道程序要装什么依赖？
![](https://lh3.googleusercontent.com/7WXxtCerQhHwCbSf2uhE-Yo3-HP7vrGVXpzZlVNDs_RCoPILhoKidMsXqlelq4TfpxV6jJbaQACWXVWc-3YTYPqyzIdMKjkScHTWpV6mh1gNtmifR0rbc2v222u4IRPESaYUEKUk)
没装sgx 驱动和sdk。需要从intel官网装最新的。https://01.org/intel-softwareguard-extensions/downloads/intel-sgx-dcap-1.7-release
### 6.一条网线可以开几个守门人
可以开很多，只要你有TEE设备
### 7.那守门人怎么领取奖励
守门人进行链上认证

## 全节点运行常见问题
### 1.需要在什么系统上运行节点？
Ubuntu 18.04 
安装教程请查看：
1.https://www.bilibili.com/video/BV1EE411V7mV
2.https://www.bilibili.com/video/BV11E411N7FT
### 2.全节点和守门人节点有什么区别？
难易上区别：全节点搭建容易，守门人节点搭建复杂。
硬件上区别：全节点保持24小时在线即可，不用SGX设备，INTEL和AMD的电脑都可以参与；守门人保持24小时在线且需要使用SGX设备，就是我们的矿机或者其他通过觉醒测试的设备。
抵押上区别：测试网下全节点无须抵押PHA，守门人需抵押10个PHA测试币。主网上线后全节点依然不需要抵押，守门人节点抵押真实PHA代币，数量等官方通知。
收益上区别：测试网期间两个是都有PHA奖励，但是主网上线后参加守门人节点需要抵押正式的PHA币有人投票竞选成功后就有收益，全节点主网上线后是没有收益的。
### 3.节点和挖矿的区别
节点不是挖矿，挖矿不一定是节点。
具体区别，请百度学习分布式账本和通证的区别。
### 4.哪里看我的节点在不在线
点击 https://telemetry.polkadot.io/#list/Phala%20PoC-2
如何快速找到自己的节点 👇
点一下所有名字上方这个灰色的部分。变成粉色，节点名称会按首字母顺序固定。这样就可以快速找到自己的节点了。
![](https://cdn.nlark.com/yuque/0/2020/png/1742275/1594965384956-24c09d59-0569-4eac-9b20-e5e13ed7a16d.png?x-oss-process=image%2Fresize%2Cw_746)
![](https://cdn.nlark.com/yuque/0/2020/png/1742275/1594965455965-fbe20532-4a71-407b-a07c-584a033d9705.png)
### 5.如何查看我的奖励
点击 https://poc2-dashboard.phala.network/#/
请注意，如果节点名称没有设置成 AAA | 测试网地址 的格式，将无法被Phala奖励计算系统收录。请立即修改节点名字。
### 6.如何修改节点名字
6.1 在 Ubuntu 上操作
终端里输入 ./phala-node --name "名字 | Controller地址"  
6.2 在 PuTTY 里操作
输入 sudo ./fullnode.sh 节点名字
把自己的全部节点名称设置成这样的，就可以了。
![](https://cdn.nlark.com/yuque/0/2020/png/1742275/1595321594264-1f8e9b69-85fb-4217-9d7d-a453c5193324.png)
### 7.设置名字之后出InvalidListenMultiaddress怎么办？
InvalidListenMultiaddress报错解法：重新下载3.0版的phala-node程序，注意是poc2-3.0-alpha1节点
rm -f ./phala-node
curl -sL https://github.com/Phala-Network/phala-blockchain/releases/download/poc2-3.0-alpha1/phala-node -o phala-node
./phala-node --chain poc2 --name "h4x | Fz6if35RXq2jgYeGELBXiTBnSdE8NqDkA3iah5dG3hBaWXd"
试试按照这个来，最后条命令，替换成自己的名字和地址
第一行会删掉已有的文件
### 8.没有按照标准格式设置，就关掉已经运行的节点怎么办？
重新运行这一行命令，不需要完全重来
![](https://lh4.googleusercontent.com/M02-triAdtXLsmMSzpqzw61jNKhov5r66TZrmiCYdJWz36vUGpf6AX3nONLRGATL_XHSzILVfoGyAINfVagL4ZI2MaayEG5hY4EDv74QCnQuAsx4hocqOYiJCG5FSX0_cDLGxno7)
### 9.打开虚拟机怎么重新跑全节点
重新输入三行代码
### 10.全节点是不是可以在win下面用vm虚拟机安装乌班图来跑
是的
