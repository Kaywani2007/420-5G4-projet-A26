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
Maintenant un bloc est accepté dès qu'il est crée. Quelque peut modifier un ancien bloc et recalculer son hashage facilement. Pour rendre cela plus difficile ou plutot plus couteuse en temps, on ajoutera notre **casse-tête** qui testera plusieurs valeurs de notre nonce jusqu'à ce que notre jash commence par **0000**

### 1. Mettre à jour notre class block
ajoute **self.nonce = 0** dans le init avant le calcul de hash.
* Le nonce est le seul chiffre qu'on a le droit de modifier pendant le minage. Puisque les transactions et le hash du bloc précédent ne doivent pas changer, c'est ceci qui va nous permettre de tester des combinaisons jusqu'à ce qu'on trouve le bon hash

Ajoute ensuite la fonction **minerBlock** qui elle trouve si le bloc contient le bon hashage, sinon il recommance jusqu'à ce qu'il le trouve:
```python
def minerBlock(self, difficulte):
    cible = "0" * difficulte
    while not self.block_hash.startswith(cible):
        self.nonce += 1
        self.block_hash = self.calculerHash()
```
* cible va valoir 0 * la difficulté(ex. si la difficulté vaut 2, la cible serait "00").
* notre boucle s'assure qu'on commence avec la même valeur que notre cible
* l'incrémentation du nonce assure la modification de l'entrée pour notre prochain hash
* finalement, on recalcule l'hash avec ce nouveau **nonce**
---

finalement, dans la fonction calculerHash(), remplace:
```python
block_data = temp + "-" + self.ancien_hash
```
par:
```python
block_data = temp + "-" + self.ancien_hash + "-" + str(self.nonce)
```
il faut faire cela puisqu'on toujours le même resultat si on lui donne le même entrée. Alors, sans self.nonce dans le block_data, même si la boucle incrémente nonce a chaque tour, le hash ne changerait jamais et notre programme serait coincé dans une boucle infini

### 2. lancer le minage dans la class blockchain
ajoute une ligne qui va servir a miner chaque nouveau bloc avec une difficulté de **4**. Met ceci directement en-dessous de la création de bloc dans ajouterBlock, avant l'ajout du block dans la liste
```python
block.minerBlock(4)
```
On fait cela pour s'assurer qu'il est valide, trouver son hash miné avant de l'ajouter et de mettre à jour l'ancien block, sinon le prochain block pointera vers un hash temporaire non miné

---

ensuite, il est nécessaire de remplacer:
```python
if(blockActuelle.getHash() != blockActuelle.calculerHash()
                or blockActuelle.getAncienHash() != self.blocks[b-1].getHash()):
                    intact = False
```
par 
```python
                if (not blockActuelle.getHash().startswith("0000")
                    or blockActuelle.getHash() != blockActuelle.calculerHash()
                    or blockActuelle.getAncienHash() != self.blocks[b-1].getHash()):
                        intact = False
```
il faut faire cette vérification puisque sinon, quelqu'un pourrait modifier le dernier bloc et recalculer son hash sans faire de minage. Dans ce cas, le hash ne commencrait plus avec **0000** mais retournerait vrai quand meme

### 3. tester le résultat
Dans ton main, affiche le nonce trouvé et le hash du dernier bloc
```python
dernier_bloc = desJardins.getBlocks()[-1]
print("Nonce trouvé :" , dernier_bloc.nonce)
print("hash miné :" , dernier_bloc.getHash())
print("Chaine Valide ?" , desJardins.verifierHash())
print("Chaine valide avant modification?", desJardins.verifierHash())
```

après la modification du bloc, met:
```python
print("Chaine valide après modification?", desJardins.verifierHash())
```

Tu devrais voir un gran nombre pour le nonce, un hash qui commence par **0000** et true pour la validité de la chaine qui, lorsqu'on la modifie, devient false.

>[!info]
>Pour explorer un peu, met 5 à la place de 4 pour le niveau de difficulté et regarde ce qu'il y a de différent

# 6 creation de la classe Wallet
Mainteant il ne reste plus qu'a creer des cle public et privee afin d'etre sur que c'est la bonne personne qui a access a la transaction.Ce code genere une cle privee et publicd

```python
from OpenSSL import crypto

class Wallet:

    def __init__(self):
        pk = crypto.PKey()
        pk.generate_key(crypto.TYPE_RSA,2048)

        self.cle_prive = crypto.dump_privatekey(crypto.FILETYPE_PEM,pk)
        self.cle_public = crypto.dump_publickey(crypto.FILETYPE_PEM,pk)
```

Ensuite, nous allons verifier que deux wallet different on bien des cle differents

```python
w1 = Wallet()
w2 = Wallet()

print(w1.cle_prive)
print(w1.cle_public)

print(w2.cle_prive)print(w2.cle_public)
```