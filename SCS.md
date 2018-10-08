## [合约验证节点中文页面](https://github.com/MOACChain/moac-core/wiki/子链)

The SCS node is to support the MicroChain on the MOAC blockchain. It generates the blocks for the MicroChains and gets rewards from them. 

MOAC is one of the first blockchain solutions to implement a unique MicroChain per Smart Contract, providing for efficiency and scalability beyond existing solutions.

The MOAC Platform uses MicroChains to separate processing tasks and isolate blockchain functions from business logic for each individual smart contract. By providing each Smart Contract with its own unique MicroChain, it enables Smart Contracts to use a variety of consensus protocols and results in a wider range of potential business logic use cases. Developers have the freedom to select the consensus protocol that best fits their use case and determine the number of nodes allocated to a specific Smart Contract. All the states of the Smart Contract are saved inside the local MicroChain and can write data to the MotherChain as needed for finality
This release is just a start version of MOAC microchain. It is still under development but we want you to try and taste it with us. It is for programmers only.

Workflow for MOAC MicroChain:

![moac_subchian](image/moac_subchain1.png)

2018/09/30

A new SCS is released in Nuwa1.0.3 for testnet only with RPC support.

2018/07/31

The SCS packages are ready and will be released on 2018/08/08 after the mainnet upgrade to Nuwa1.0.0.

2018/06/30 

We released the test packages for testnet 101.

2018/05/22 

We released a package Only running at a single node mode for easy debugging. It contains both vnode and scs executables and necessary files


We also have a [video channel](https://www.youtube.com/channel/UC_U54wsGNrm_Yivj5bH9i7Q) that has instructions for users and developers.
Please let us know your thoughts and comments.

**Terms**

* DAPP user: people use DAPP and call DAPP contracts.
* DAPP developer: people develop and deploy DAPP contracts.
* MOAC-VNODE: VNODE 
* SCS-miner: People run SCS and get rewards from MicroChain.
* SCS-monitor: People run SCS to monitor the MircoChain status, do not join consensus and cannot get rewards.
* SCS-backup: People run SCS and backup all the data for the MicroChain， do not join consensus and cannot get rewards.

MOAC has multiple types of smart contracts on the MotherChain to run MicroChain:

* System Contract: contract used for internal transactions, cannot be changed and only use internally.
* SubchainProtocolBase: contract used to register SCS into SCS pool.
* VnodeProtocolBase: contract used to register VNODE into proxy pool.
* SubchainBase: contract to control MicroChain generation, dismiss and other functions.
* DAPP smart contract: contract deployed on MicroChain.

DAPP developers/users only use SubchainBase and DAPP smart contrat. 

**MicroChain tutorials:**

[MicroChain user roles](https://github.com/MOACChain/moac-core/wiki/MicroChainUsers)

[SCS mining guide](https://github.com/MOACChain/moac-core/wiki/MicroChainSCSMining)

[SCS monitor guide](https://github.com/MOACChain/moac-core/wiki/MicroChainSCSMonitor)

[MicroChain DAPP guide](https://github.com/MOACChain/moac-core/wiki/MicroChainDAPPDeveloper)

[VNODE Proxy guide](https://github.com/MOACChain/moac-core/wiki/MicroChainVNODEProxy)


**MicroDesign info**

[SubChainBase](https://github.com/MOACChain/moac-core/wiki/部署子链合约)

[SCS node selection](https://github.com/MOACChain/moac-core/wiki/MicroChainSCSSelection)

[SCS creation](https://github.com/MOACChain/moac-core/wiki/子链创建过程)

[SCS running](https://github.com/MOACChain/moac-core/wiki/子链运行流程)

[SCS flushing](https://github.com/MOACChain/moac-core/wiki/子链刷新过程)