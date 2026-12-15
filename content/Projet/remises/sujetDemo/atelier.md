+++
title = "Atelier"
weight = 3
+++

Cette partie est dediee a l'atelier.Celle-ci nous permettra de consolider les connaissances que vous venez apprendre en creant un mini block chain.

# 1 - Reproduire l'architecture

![Architecture](images/architecture.png)

# 2 - Creer la classe transaction

Donc avant de creer notre block chain il faut bien que nous ayant des donnes a manipuler/transfer.Dans notre cas nous allons les appeller des transactions.Pourquoi?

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
Maintenant que nous avant des donnees a manipuler il faut les stocker.C'est pour cela que nous allons ajouter la classe bloc qui nou permet d'avoir plusieurs transactions.

```python
import hashlib

class Block:
    def __init__(self,ancien_hash,list_transactions):
        self.ancien_hash = ancien_hash
        self.list_transactions = list_transactions
        self.block_hash = self.calulerHash()

    def calculerHash(self):
        temp = ""
        for t in range(len(self.list_transactions)):
            temp += self.list_transactions[t].toString() + ","

        block_data = temp + "-" + self.ancien_hash
        return hashlib.sha256(block_data.encode()).hexdigest()
```
Mainteant que nous avons un block contenant un hashage et des transactions, il faut
creer une classe qui va elle meme contenir tous ces blocks.PS: comme une linkedList!

```python
from block import Block
from transaction import Transaction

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
        block = Block(self.ancien_block.block_hash,transactions)
        self.blocks.append(block)
        self.ancien_block = block

    def verifierHash(self):
        taille_block_chain = len(self.blocks)
        intact = True


        genesis = self.blocks[0]
        if(genesis.block_hash != genesis.calculerHash() 
        or genesis.ancien_hash != "0000"):
            intact = False

        if(taille_block_chain !=1):

            for b in range(1,taille_block_chain):
                blockActuelle = self.blocks[b]

                if(blockActuelle.block_hash != blockActuelle.calculerHash()
                or blockActuelle.ancien_hash != self.blocks[b-1].block_hash):
                    intact = False

        return intact

    def modifierBlock(self):
        transaction = Transaction("Kaywan","Anis","10000000000$")
        self.ancien_block.list_transactions.append(transaction)
```

# 4 - Ajouter des verifications 

Bravo on vient de creer notre premiere blockchain.Il ne reste plus qu'a tester nos methode pour voir si tout fonctionne.

```python
if __name__ == "__main__":
    desJardins = BlockChain()
    print(desJardins.verifierHash())

    t1 = Transaction("Prof","eleve","100$")
    t2 = Transaction("grand","petit","10000$")
    desJardins.ajouterBlock([t1,t2])
    print(desJardins.verifierHash())

    desJardins.modifierBlock()
    print(desJardins.verifierHash())
```