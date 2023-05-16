# Deployment procedure
***
## Architecture

![Diagramme sans nom drawio (4)](https://github.com/simeongug/Web3-deployement-procedure/assets/71648003/95842980-4eab-435d-9bc5-f0a4ba4cf430)

***
## Step-by-step procedure

### Step 1: AWS Secrets Manager / Alchemy
Create an APP on the [Alchemy Dashboard](https://dashboard.alchemy.com/)

Alchemy is a Web3 platform dedicated to blockchain infrastructure. It provides essential tools for developing and deploying decentralised applications (dApps) on Polygon. Alchemy offers key services such as highly scalable and reliable APIs, access to real-time blockchain data, monitoring and debugging capabilities, as well as security and API key management features. We use it as a tool to deploy our process on Polygon.

When creating the app, you must : 

Choose a name, a description and the following parameters: 

**Chain** : Polygon PoS

**Network** : Polygon Mainnet

![image](https://github.com/simeongug/Web3-deployement-procedure/assets/71648003/576a7251-8f2b-4a86-85f8-89a70d0e89c3)


Once the APP created, we must ask for an [Alchemy](https://www.alchemy.com/) API key 
![image](https://github.com/simeongug/Web3-deployement-procedure/assets/71648003/1a9957a3-c2d9-4f54-98f2-f09aa65bc029)



***
### Step 2: AWS Secrets Manager / NFT Storage
Here, NFT storage will allow us to upload the image for our NFT, and will provide an API key to ensure proper communication between the smarts contracts and the blockchain, the steps to follow are the following: 


* Create an account on [NFT Storage ](https://nft.storage/) witn an email or GitHub account

* Ask for an API key

![image](https://github.com/simeongug/Web3-deployement-procedure/assets/71648003/98c02edf-1c76-4410-86a2-160f0b9b3ce2)

* Upload the desired image

![image](https://github.com/simeongug/Web3-deployement-procedure/assets/71648003/9a49b424-9e72-4df4-ab6a-12d392da9116)


***
### Step 3: METAMASK & Polygon
Creation of 2 adresses on Polygon to obtain private keys for the 2 smart-contracts on the network**Polygon**, 


![image](https://github.com/simeongug/Web3-deployement-procedure/assets/71648003/4831eb61-b7f6-452e-963a-df37226849ff)

* One for the smart contract : _Djob-Trustability_

* One for the NFT creation smart contract: _Djob-NFT_.
***
### Step 4: $MATIC gas fee
MATIC should be supplied to the following addresses: 


* **Djob-NFT**

* **Djob-Trustability**

* **Deploy** (the 'parent' address that runs the scripts to deploy the smart contracts)

Some transactions like signatures cost MATIC gas fees (most of them costs less than 0.02$, but it's still an amount to pay)

***
### Step 5: SAFE GNOSIS
Create an account on [Safe Gnosis](https://safe.global/), set up a multi-address wallet to sign sensitive methods, to ensure system security.
We'll call this address : `GNOSIS_SAFE_ADRESS`

![image](https://github.com/simeongug/Web3-deployement-procedure/assets/71648003/f13b570c-9e18-428a-b021-90ea491fb94c)

Link to your main SAFE GNOSIS address, 3 others addresses you trust, these 3 signatures will be needed to approve sensitive transactions/methods to ensure the integrity of the system.
***
### Step 6: Set up 'Royal Ties' on NFT resale
A percentage of the sale of an NFT proof of Behavior transaction will be donated to the creators, it was agreed that a rate of 10% of the sale would be introduced.
On the Blockchain repository, it correpsponds to the `FEE_BABSIS_POINT` and the `FEE_RECIPIENT` who must be delivered to the `GNOSIS_SAFE_ADRESS`

***
### Step 7: Deploy the Djob-NFT SMART-CONTRACT: 
On the blockchain repository : 

Command deployment on Hardhat network: 

`npx hardhat run ./scripts/deployProofOfBehavior.js --network hardhat`

Polygon network deployment command: 

`npx hardhat run ./scripts/deployProofOfBehavior.js --network Polygon`

***
### Step 8: Test deployment: 
On the blockchain repository : 

Polygon network test command: 

`npx hardhat verify [smart-contract address Djob-NFT] --network Polygon`

***
### Step 9: Verify as a Proxy

Verify on [Polygon Scan ](https://polygonscan.com/): 
Enter `[smart-contract address Djob-NFT]` and check that the transaction has been validated and contract has to be marked as a 'proxy'

![image](https://github.com/simeongug/Web3-deployement-procedure/assets/71648003/a7cb1fe1-a65c-4ded-aa7a-56f5913e186f)



***
### Step 10: Deployment of the Djob-Trustability SMART-CONTRACT

Deployment command on the Hardhat network : 

`npx hardhat run ./scripts/deploy.js --network hardhat`

Command to clear the cache : 

`npx hardhat clean`

Command to deploy on the Polygon network: 

`npx hardhat run ./scripts/deploy.js --network Polygon`

***
### Step 11: Deploy the proxy 
***
### Step 12: Transfer commands

A. `./scripts/transfer_ownership.sh`


B. `./scripts/transfer_admin_trust.sh`


C. `./scripts/transfer_djob_ownership.sh`

***
### Step 13: Hardhat verify 
* Implementation with command : `scripts/get_address`

* Proxy with command : `scripts/get_address`

This is verified if there is a match between the adress

***
### Step 14: AWS Secrets 
AWS Secrets has fields to fill : 

* `Djob-NFT smart contract address`

* `Djob-Trustability smart contract address`

* `Proxy address (trustability)`


***
### Step 15: AWS IT Infrastructure / update dependencies
***
### Step 16: AWS IT Infrastructure / create table on QDLB
Table need to be created : 

* `check_web3_transactions`

* `transactions`

This is useful to store transactions in our database and use the retrieved data.

***
### Step 17 Deploy via Git Lab 
git pull

`git tag`

git push

***
### Step 18: AWS ECS
***

### Step 19: AWS Cloud watch
