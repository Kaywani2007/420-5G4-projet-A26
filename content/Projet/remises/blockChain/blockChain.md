+++
title = 'Block Chain'
weight = 10

+++

## Pourquoi sa existe?

Imaginons une transaction entre toi et un ami. Dans cet exemple, toi tu donne 20$ à ton ami.
* **En argent comptant :** Tu peux tout simplement lui donner un billet de 20$. Lorsque tu lui donne le 20$ dans la main, 
                           tu n'as plus  le 20$, personne a besoin de valider une telle transaction.

* **Sur internet :** C'est un peu différent. un fichier numérique(document, virement, etc) est facile à copier.
                      Si je t'envoie un fichier avec le nom "20$.txt", comment peux-tu t'assurer que je ne l'ai pas envoyer à 
                      10 autres personnes en même temps? On appelle sa aussi la double dépense

## Solution traditionnelle 
Pour éviter un tel problème, la population compte sur un intermédiaire qu'ils peuvent faire confiance: une banque(ex. Desjardins, RBC,etc) ou une plateforme(ex. PayPal). Quand tu envoies ton 20$, l'intermédiaire vérifie ton solde, retire 20$ de ton compte et l'ajoute à ton ami.

* **Le problème avec les intermédiaires :**
     ***1 Point de défaillance unique: *** Si les serveurs de la banque tombent en panne ou sont piratés, tout est bloqué
     ***2 Pouvoir immense d'intermédiaire: *** La banque peut geler ton compte, bloquer un virement ou donner des frais élevés

## Solution Blockchain
En 2008, une personne, sous le nom de Satoshi Nakamoto, invente le Bitcoin et la technologie qui l'accompagne, le Blockchain. L'idée est simple, au lieu qu'une seule banque garde le registre secret sur son serveur, des milliers d'ordinateurs à travers le monde possèdent exactement la même copie du registre et se mettent d'accord en temps réel sur chaque ligne ajoutée.

## Qu'est-ce qu'une Blockchain concrètement ?

Une **blockchain** (ou *chaîne de blocs*) est un **registre numérique partagé, décentralisé et infalsifiable** qui permet d'enregistrer des informations (le plus souvent des transactions) sans avoir besoin d'une autorité centrale comme une banque, un gouvernement ou une entreprise.

Dans un système informatique classique (centralisé), toutes les données sont stockées sur le serveur d'une seule organisation. Si ce serveur tombe en panne, est piraté ou décide de modifier une donnée, les utilisateurs n'ont aucun contrôle. La blockchain renverse ce modèle : **le registre appartient à tout le réseau et personne ne peut le modifier en secret.**

---

### L'analogie du cahier comptable public

Pour bien visualiser son fonctionnement, imagine un **grand cahier comptable** dont des milliers d'ordinateurs à travers le monde possèdent exactement la même photocopie :

1. **Les blocs (les pages du cahier) :** Chaque fois que des utilisateurs font des transactions, on les note sur une nouvelle page. Une fois que la page est pleine et validée par le réseau, on la ferme définitivement. Cette page s'appelle un **bloc**.
2. **La chaîne (le lien cryptographique) :** Avant de fermer la page, on calcule son empreinte numérique unique (appelée un **hash**). Lorsqu'on commence la page suivante, on écrit tout en haut l'empreinte de la page précédente. Toutes les pages sont ainsi reliées chronologiquement : c'est la **chaîne**.
3. **Les nœuds (les participants du réseau) :** Chaque ordinateur connecté au réseau (appelé un **nœud**) conserve une copie complète du cahier et reçoit automatiquement chaque nouvelle page ajoutée.
