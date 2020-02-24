# Dero CPU Mining
Dero will be using AstroBWT CPU mining algo created by DeroProject.  
Read more about AstroBWT [here](https://github.com/deroproject/astrobwt)

### How to mine DERO:  
1. [DERO Installation for Linux, Windows, Mac, FreeBSD, Arm etc.](https://github.com/deroproject/wiki/wiki#dero-installation)  
1. [Run DERO daemon and Create wallet address](https://github.com/deroproject/wiki/wiki#next-step-after-dero-installation)  
1. Run miner with wallet address and no. of threads based on your CPU.  
``` ./dero-miner --mining-threads 4 --daemon-rpc-address=http://explorer.dero.io:20206 --wallet-address dERoXHjNHFBabzBCQbBDSqbkLURQyzmPRCLfeFtzRQA3NgVfU4HDbRpZQUKBzq59QU2QLcoAviYQ59FG4bu8T9pZ1woERqciSL   ```  


**NB 1:** Check [here](https://github.com/deroproject/astrobwt#astrobwt-cpu-hash-rates) for reference CPU hashes.  
**NB 2:** There are no mining pools for AstroBWT atm.  
**NB 3:** Replace  ```--daemon-rpc-address=http://explorer.dero.io:20206``` with your DERO daemon if you are running your own daemon. Incase DERO daemon is running on local-host this option not required.

### In Chinese:  
DERO的硬分叉将在区块高度4550555进行，预计时间是2020年3月7日，GMT时间2点左右  
https://medium.com/deroproject/release-astrobwt-acab338884aa  

DERO的硬分叉将在区块高度4550555进行，预计时间是2020年3月7日，GMT时间2点左右  
https://medium.com/deroproject/release-astrobwt-acab338884aa  

1] DERO 的AstroBWT CPU 挖矿算法将被部署在主网上。  
2] 硬分叉将在区块高度4550555进行，预计时间是2020年3月7日，GMT时间2点左右。  
3] 所有人必须现在就更新你的DERO主程序，下载地址如下:  
https://github.com/deroproject/derosuite/releases/latest  
4] 更多的关于CPU挖矿算法的细节，请参考:  
https://github.com/deroproject/wiki/wiki/Mining  

DERO挖矿程序运行示例:  
```./dero-miner --mining-threads 4 --daemon-rpc-address=http://explorer.dero.io:20206/ --wallet-address 钱包地址```  

注意: Asic矿工在分叉前请不要更新你的程序。  

联系方式: http://discord.gg/H95TJDp  
https://twitter.com/DeroProject  


