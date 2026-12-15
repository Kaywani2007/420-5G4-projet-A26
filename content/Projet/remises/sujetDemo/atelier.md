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
```