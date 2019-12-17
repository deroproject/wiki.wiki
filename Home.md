# Welcome to the Dero Project wiki!
[Explorer](https://explorer.dero.io) [Source](https://github.com/deroproject/derosuite) [Twitter](https://twitter.com/DeroProject) [Discord](https://discord.gg/H95TJDp) [Forum](https://forum.dero.io/) [Github](https://github.com/deroproject/derosuite) [Stats](http://network.dero.io) [WebWallet](https://wallet.dero.io/) 

### Table of Contents
[ABOUT DERO PROJECT](#about-dero-project)  
[Dero DAG](#dero-dag)

#### ABOUT DERO PROJECT
[DERO](https://github.com/deroproject/derosuite) is decentralized DAG(Directed Acyclic Graph) based blockchain with enhanced reliability, privacy, security, and usability. Consensus algorithm is PoW based on original cryptonight. DERO is industry leading and the first blockchain to have bulletproofs, TLS encrypted Network.


#### DERO blockchain has the following salient features:
 - [DAG Based: No orphan blocks, No soft-forks.](https://github.com/deroproject/wiki/wiki#dero-dag)
 - [51% Attack resistant.](https://github.com/deroproject/wiki/wiki#dero-dag) 
 - 12 Second Block time.
 - Extremely fast transactions with 2 minutes confirmation time.
 - SSL/TLS P2P Network.
 - CryptoNote: Fully Encrypted Blockchain
 - [Dero Fastest Rocket BulletProofs](https://github.com/deroproject/derosuite#about-dero-rocket-bulletproofs): Zero Knowledge range-proofs(NIZK). 
 - Ring signatures.
 - Fully Auditable Supply.
 - DERO blockchain is written from scratch in Golang. [See all unique blockchains from scratch.](https://twitter.com/cryptic_monk/status/999227961059528704) 
 - Developed and maintained by original developers.

#### DERO DAG
DERO DAG implementation builds outs a main chain from the DAG network of blocks which refers to main blocks (100% reward) and side blocks (67% rewards). Side blocks contribute to chain PoW security and thus traditional 51% attacks are not possible on DERO network. If DERO network finds another block at the same height, instead of choosing one, DERO include both blocks. **Thus, rendering the 51% attack futile**.


Traditional Blockchains process blocks as single unit of computation(if a double-spend tx occurs within the block, entire block is rejected). However DERO network accepts such blocks since DERO blockchain considers transaction as a single unit of computation.DERO blocks may contain duplicate or double-spend transactions which are filtered by client protocol and ignored by the network. DERO DAG processes transactions atomically one transaction at a time.


**DERO DAG in action** [Live](https://stats.atlantis.dero.live/)
![DERO DAG](http://seeds.dero.io/images/Dag1.jpeg)
