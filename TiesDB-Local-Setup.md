### Table of contents
* [Prerequisites](#prerequisites)
* [Schema setup](#schema-setup)
  * [Ethereum local setup](#ethereum-local-setup)
  * [Contracts deployment](#contracts-deployment)
* [Database setup](#database-setup)
  * [Data Node rollout](#data-node-rollout)
  * [Coordinator rollout](#coordinator-rollout)
* [Designer setup](#designer-setup)

### Prerequisites
* Latest version of [GIT](https://git-scm.com/downloads)
* Version 10.x LTS of [NodeJS](https://nodejs.org/en/download) with **npm**
* Version 2.7 or higher of [Python](https://www.python.org/downloads)
* Version 1.8 of Java [Runtime](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) or [JDK](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

## Schema setup
All definitions of the data structures which are storing in TiesDB are in the Schemа Smart Contract, in the blockchain.
For local deployment, you need to install a blockchain and deploy the contracts.

### Ethereum local setup
First, you need to obtain a stable version of ethereum blockchain for your system.
For this installation, we will use **go-ethereum** of version [1.8.27-4bcc0a37](https://geth.ethereum.org/downloads).
Extract the downloaded archive to any directory and open the console in this directory.
Then run the following commands in the console window:
```shell
geth --miner.gastarget 1000000000 --dev.period 1 --dev --exec "while(eth.getBlock('latest').gasLimit<7000000){}" console
```
It will prepare the necessary gas limit for the deployment of TiesDB contracts.
After successful completion run **geth** in console mode:
```shell
geth --miner.gastarget 1000000000 --rpc --dev console
```
You should see that **geth** started successfully and prompting for command input.
Enter the following commands in **geth** window:
```js
for(var i=3;i>0;i--){personal.unlockAccount(personal.newAccount(''), '', 1000000);}
```
Three new accounts, for your data nodes, will be created.
Now you are ready for contract deployment.

### Contracts deployment
To store data structure definitions, you should deploy the TiesDB contracts to the prepared blockchain.
You will need tools described in [prerequisites](#prerequisites) for this.

Use **git** to obtain the contracts source code with this commands:
```shell
git clone --no-checkout "https://github.com/TiesNetwork/ties.db-contracts.git" contracts
cd contracts
git checkout --detach 1115debfe0b60d291221f1ad4c3e2ac77445967e
```
Then build the contracts and deploy them, to the running local ethereum blockchain:
```shell
npm ci
npm run migrate
```
If the deployment is successful, you will see the addresses of newly deployed contracts and nodes, like:
```shell
        TiesDB: <contractaddress>
NoRestrictions: <restrictaddress>
   Node[1]: 0x<node1stripaddress>
   Node[2]: 0x<node2stripaddress>
   Node[3]: 0x<node3stripaddress>
```
> ***You will need them later for configuration, so write them down.***

## Database setup
Database installation, described here, consists of three data nodes and one coordinator, connected to them.
Data nodes are dedicated machines (maybe virtual), with different IP-addresses.
The coordinator node could be installed locally.

### Data Node rollout 
> *You should run this step on each of data node machines*

Download the binary distribution of TiesDB node from [GitHub](https://github.com/TiesNetwork/ties.db/releases). 
Extract the archive to the destination folder and edit the `conf/tiesdb.yaml` setting the ***contractAddress*** parameter to address, obtained from the [contracts deployment](#contracts-deployment).
Then start the node:
```shell
bin/tiesdb
```

### Coordinator rollout
Download the binary distribution of TiesDB coordinator from [GitHub](https://github.com/TiesNetwork/ties.db/releases).
Extract the archive to destination folder and edit the `conf/tiesdb.yaml` setting the ***contractAddress*** parameter to address, obtained from the [contracts deployment](#contracts-deployment) and ***nodesUrl*** parameter to *`file:nodes.json`*.
Then create file *`nodes.json`* in the coordinator directory with the following contents:
> Replace the *`<nodestripaddress>`* by the actual addresses, without the *`0x`* prefix, obtained from the [contracts deployment](#contracts-deployment) and *`<nodeipaddress>`* by the actual IP-addresses of the data nodes
```json
{
  "60x<node1stripaddress>": "ws://<node1ipaddress>:8080/websocket",
  "60x<node2stripaddress>": "ws://<node2ipaddress>:8080/websocket",
  "60x<node3stripaddress>": "ws://<node3ipaddress>:8080/websocket"
}
```
And start the coordinator:
```shell
bin/tiesdb-coordinator
```

## Designer setup
TiesDB Schema Designer will be useful for data structure manipulation.
To build the designer you also need [prerequisites](#prerequisites) and latest version of [yarn](https://yarnpkg.com).
Install it by using the instructions from the official site or by running the following command:
```shell
npm install yarn -g
```
You can obtain the TiesDB Schema Designer source code using this command:
```shell
git clone --no-checkout "https://github.com/TiesNetwork/ties.db-ui.git" designer
cd designer
git checkout --detach 1fbcca955de62bce689428190fbf7cdc89cbe05f
```
Run the following commands for build and start:
> *Replace the `<contractaddress>` and `<restrictaddress>` by the actual addresses, obtained from the [contracts deployment](#contracts-deployment)*
```shell
yarn install
yarn start <contractaddress> <restrictaddress> 1337
```
You should see the browser opened on [http://localhost:3000](http://localhost:3000)

![TiesDB UI Schema Designer](https://gist.githubusercontent.com/ya-enot/81938fc379edf1846a2dfadfc903d312/raw/TiesDB%2520UI%2520Schema%2520Designer.png)