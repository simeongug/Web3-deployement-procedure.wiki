# Procédure de déploiement
***
##  Architecture

![Diagramme sans nom drawio](https://github.com/simeongug/Web3-deployement-procedure/assets/71648003/230a4e6f-0e64-483a-9906-825006f82b60)

***
##  Procédure étape par étape

### Étape 1 : AWS Secrets Manager / Alchemy
Créer une APP sur le [Dashboard Alchemy](https://dashboard.alchemy.com/)


Choisir un nom, une description puis les paramètres suivants : 

**Chain** : Polygon PoS

**Network** : Polygon Mainnet

Création de clé API sur [Alchemy](https://www.alchemy.com/)
***
### Étape 2 : AWS Secrets Manager / NFT Storage
* Création de compte sur [NFT Storage ](https://nft.storage/)

* Création d'une clef API

* Upload de l'image souhaitée
***
### Étape 3 : METAMASK & Polygon
Création de 2 clefs privées pour les 2 smart-contracts sur le réseau **Polygon**, 

* Une pour le smart contract : _Djob-Trustability_

* Une pour le smart contract de création de NFT : _Djob-NFT_
***
### Étape 4 : $MATIC gas fee
Approvisionnement en MATIC des adresses suivantes : 

* **Djob-NFT**

* **Djob-Trustability**

* **Deployer** (l'adresse 'mère' qui lance les scripts pour déployer les smarts-contracts)

***
### Étape 5 : SAFE GNOSIS
Création d'un compte sur [Safe Gnosis](https://safe.global/), configurer un portefeuille multi-adresses pour signer les méthodes sensibles, pour assurer la sécurité du système.

***
### Étape 6 : Définir les 'Royales Ties' sur la revente de NFT

***
### Étape 7 : déploiement du SMART-CONTRACT Djob-NFT : 
Commande déploiement sur le réseau Hardhat : 

`npx hardhat run ./scripts/deployProofOfBehavior.js --network hardhat`

Commande déploiement sur le réseau Polygon : 

`npx hardhat run ./scripts/deployProofOfBehavior.js --network Polygon`

***
### Étape 8 : Test du déploiement : 

Commande de test sur le réseau Polygon : 

`npx hardhat verify [adresse smart-contract Djob-NFT] --network Polygon`

Vérification sur [Polygon Scan ](https://polygonscan.com/) : 
Entrer [adresse smart-contract Djob-NFT] et vérifier que la transaction à été validée 

***
### Étape 9 : Proxy
***
### Étape 10 : Déploiment du SMART-CONTRACT Djob-Trustability

Commande déploiement sur le réseau Hardhat : 

`npx hardhat run ./scripts/deploy.js --network hardhat`

Commande pour vider le cache : 

`npx hardhat clean`


Commande déploiement sur le réseau Polygon : 

`npx hardhat run ./scripts/deploy.js --network Polygon`

***
### Étape 11 : déploiement du proxy 
***
### Étape 12 : Commandes de transfert

A. `./scripts/transfer_ownership.sh`


B. `./scripts/transfer_admin_trust.sh`


C. `./scripts/transfer_djob_ownership.sh`

***
### Étape 13 : Hardhat verify 
***
### Étape 14 : AWS Secrets 
***
### Étape 15 : AWS IT Infrastructure / update dependencies
***
### Étape 16 : AWS IT Infrastructure / create table 
***
### Étape 17 Deploiement via Git Lab 
`git pull`

`git tag`

`git push`

***
### Étape 18 : AWS ECS
***

### Étape 19 : AWS Cloud watch





