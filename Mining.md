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




