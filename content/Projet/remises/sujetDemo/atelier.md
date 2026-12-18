+++
title = "Atelier"
weight = 3
+++

Cette partie est dédiée à l’atelier. Celle-ci nous permettra de consolider les connaissances que vous venez d’acquérir en créant une mini-blockchain.

# 1 - Reproduire l'architecture

![Architecture](../images/architecture.png)

# 2 - Creer la classe transaction

Donc, avant de créer notre blockchain, il faut bien que nous ayons des données à manipuler et à transférer. Dans notre cas, nous allons les appeler des transactions. Pourquoi ?

```python
class Transaction: 
    
    def __init__(self,receveur,envoyeur,montant):

        self.receveur = receveur
        self.envoyeur = envoyeur
        self.montant = montant

    def toString(self):
        return self.receveur + " a envoiee " + self.montant + " a " + self.envoyeur
```

# 3 - Creer la classe bloc 
Maintenant que nous avons des données à manipuler, il faut les stocker. C’est pour cela que nous allons ajouter la classe Bloc, qui nous permettra de stocker plusieurs transactions.

```python
import hashlib

class Block:
    def __init__(self,ancien_hash,list_transactions):
        self.ancien_hash = ancien_hash
        self.list_transactions = list_transactions
        self.block_hash = self.calculerHash()

    def calculerHash(self):
        temp = ""
        for t in range(len(self.list_transactions)):
            temp += self.list_transactions[t].toString() + ","

        block_data = temp + "-" + self.ancien_hash
        return hashlib.sha256(block_data.encode()).hexdigest()

    def getAncienHash(self):
        return self.ancien_hash

    def getHash(self):
        return self.block_hash

    def setTransaction(self,transaction):
        self.list_transactions.append(transaction)
```
Maintenant que nous avons un bloc contenant un hachage et des transactions, il faut créer une classe qui va elle-même contenir tous ces blocs.PS: comme une liste chaînée (LinkedList) !

```python
from modeles.block import Block
from modeles.transaction import Transaction

class BlockChain:
    def __init__(self):
        self.blocks = []
        self.ancien_block = None
        self.creerGenesis()


    def creerGenesis(self):
        genesis = Block("0000",[])
        self.blocks.append(genesis)
        self.ancien_block = genesis

    def ajouterBlock(self,transactions):
        block = Block(self.ancien_block.getHash(),transactions)
        self.blocks.append(block)
        self.ancien_block = block

    def verifierHash(self):
        taille_block_chain = len(self.blocks)
        intact = True


        genesis = self.blocks[0]
        if(genesis.getHash() != genesis.calculerHash() 
        or genesis.getAncienHash() != "0000"):
            intact = False

        if(taille_block_chain !=1):

            for b in range(1,taille_block_chain):
                blockActuelle = self.blocks[b]

                if(blockActuelle.getHash() != blockActuelle.calculerHash()
                or blockActuelle.getAncienHash() != self.blocks[b-1].getHash()):
                    intact = False

        return intact

    def modifierBlock(self):
        transaction = Transaction("Kaywan","Anis","10000000000$")
        self.ancien_block.setTransaction(transaction)

    def getBlocks(self):
        return self.blocks
```

# 4 - Ajouter des verifications 

Bravo ! On vient de créer notre première blockchain. Il ne reste plus qu’à tester nos méthodes pour voir si tout fonctionne.

```python
from modeles.blockchain import BlockChain
from modeles.transaction import Transaction

if __name__ == "__main__":
    desJardins = BlockChain()
    print(desJardins.verifierHash())

    t1 = Transaction("Prof","eleve","100$")
    t2 = Transaction("grand","petit","10000$")
    desJardins.ajouterBlock([t1,t2])
    print(desJardins.verifierHash())

    desJardins.modifierBlock()
    print(desJardins.verifierHash())

    t3 = Transaction("test","hash","0$")
    print(desJardins.getBlocks()[0].calculerHash())
    print(desJardins.getBlocks()[0].calculerHash())
    desJardins.getBlocks()[0].setTransaction(t3)
    print(desJardins.getBlocks()[0].calculerHash())
    print(desJardins.getBlocks()[0].calculerHash())
```

Comme on le voit dans nos tests, la blockchain reste valide jusqu’à ce que nous la modifiions. De plus, si on modifie une transaction dans un bloc, on remarque que son hachage change. Il est également intéressant de remarquer que le hachage reste toujours le même, à moins que nous modifiions un bloc.

# 5 - Ajouter le minage (Proof of Work)
Maintenant un bloc est accepté dès qu'il est crée. Quelque peut modifier un ancien bloc et recalculer son hashage facilement. Pour rendre cela plus difficile, on ajoutera notre **casse-tête** qui testera plusieurs valeurs de notre nonce jusqu'à ce que notre jash commence par **0000**

### 1. Mettre à jour notre class block
ajoute **self.nonce = 0** dans le init avant le calcul de hash.

Ajoute ensuite la fonction **minerBlock** qui elle trouve si le bloc contient le bon hashage, sinon il recommance jusqu'à ce qu'il le trouve:
```python
def minerBlock(self, difficulte):
    cible = "0" * difficulte
    while not self.block_hash.startswith(cible):
        self.nonce += 1
        self.block_hash = self.calculerHash()
```

finalement, ajoute remplace dans la fonction calculerHash(), remplace:
```python
block_data = temp + "-" + self.ancien_hash
```
par:
```python
block_data = temp + "-" + self.ancien_hash + "-" + str(self.nonce)
```

### 2. lancer le minage dans la class blockchain
ajoute une ligne qui va servir a miner chaque nouveau bloc avec une difficulté de **4**. Met ceci directement en-dessous de la création de bloc dans ajouterBlock
```python
block.minerBlock(4)
```

### 3. tester le résultat
Dans ton main, affiche le nonce trouvé et le hash du dernier bloc
```python
dernier_bloc = desjardins.getBlocks()[-1]
print("Nonce trouvé :" dernier_bloc.nonce)
print("hash miné :" dernier_bloc.getHash())
print("Chaine Valide ?" desJardins.verifierHash())
print("Chaine valide avant modification?", desJardins.verifierHash())
```

après la modification du bloc, met:
```python
print("Chaine valide après modification?", desJardins.verifierHash())
```