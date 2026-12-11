+++
title = "Veille technologique"
weight = 1
+++

# Développement d’une Blockchain en Rust

## 1. Premier prompt LLM utilisé

Pour démarrer notre recherche sur la blockchain, on voulu tester ce qu’un modèle de langage (ChatGPT) pouvait nous sortir comme plan avant d’aller fouiller dans la documentation officielle. L’idée était de voir si l’IA arrivait à imaginer efficacement l’architecture d’une blockchain et les outils nécessaires pour en coder une de zéro en Rust.

Voici le premier prompt qu'on a envoyé :

> [!info]
> Imagine que tu es un élève qui ne connait rien sur blockchain et sur rust. Maintenant imagine que tu dois apprendre comment faire une blockchain en rust afin de pouvoir enseigner un autre group d'élèves dans 2 semaines. Comment accomplirais-tu cela?

## 2. Réponse du modèle (ChatGPT)

Voici la réponse que ChatGPT nous a générée :

> [!info]-
> Si j'étais un élève qui ne connaît absolument rien à la blockchain ni à Rust, mais qui doit être capable de comprendre, développer et enseigner une blockchain en Rust dans 2 semaines, je ne chercherais pas à devenir un expert en blockchain ou en Rust.
>
> **1. Comprendre ce qu'est une blockchain.**
> Imagine une blockchain comme un cahier dans lequel on écrit des transactions. Chaque page de ce cahier représente un bloc. Mais il y a une particularité : chaque page contient une empreinte numérique de la page précédente. Cela signifie que si quelqu'un modifie une ancienne transaction, les empreintes numériques ne correspondent plus. C'est le principe fondamental d'une blockchain.
> 8 conecpt à maîtriser:
>Blockchain, Block, Transaction, Hash, SHA-256, Previous Hash, Genesis Block, Proof of Work
>
> **2. Apprendre les bases de Rust**
> Je ne chercherais surtout pas à apprendre tout le langage. J'apprendrais uniquement les éléments nécessaires à la création de mon projet.
>
> Les notions Rust à apprendre
> | Notion | Pourquoi en ai-je besoin ? |
> | :--- | :--- |
> | **Variables (`let`)** | Stocker des informations |
> | **Types de données** | Définir les données des blocs |
> | **Struct** | Créer la structure d'un bloc |
> | **Functions** | Organiser le code |
> | **Vec** | Stocker plusieurs blocs |
> | **String** | Manipuler du texte |
> | **Ownership** | Comprendre la gestion de la mémoire |
> | **References** | Accéder aux données |
> | **Enums** | Représenter différents états |
> | **Match** | Gérer différents cas |
> | **Modules** | Organiser le projet |
> | **Cargo** | Compiler et gérer le projet |
>
>Ressource a utiliser: 1. The Rust Programming Language, 2. Rustlings, 3. Rust by Example
>
> **3. Construire ma première blockchain**
>
> Une application Rust en ligne de commande capable de :
>Créer le premier bloc. Ajouter des blocs. Enregistrer des transactions. Calculer le hash de chaque bloc. Relier les blocs entre eux.>Vérifier l'intégrité de la chaîne.
>
>**4. Comment je structurerais le projet Rust**
>
> | Fichier | Rôle dans le projet |
> | :--- | :--- |
> |main.rs|Point d'entrée du programme|
> |block.rs|Structure et fonctions des blocs|
> |blockchain.rs| Gestion de la chaîne|
> |transaction.rs |Gestion des transactions|
> |crypto.rs | Calcul des hashes|
>
> **5. Tester et simuler une attaque (Validation)**
>
> Avant de présenter mon projet, je dois prouver que ma blockchain est réellement sécurisée :
> Écrire des tests unitaires avec `cargo test` pour vérifier que la chaîne est valide au départ.
> Simuler un piratage en modifiant manuellement le montant d'une ancienne transaction dans le code.
> Vérifier que la fonction de validation détecte immédiatement la fraude et rejette la chaîne.
>
>**6. Rendre le programme visuel dans le terminal**
>
> Une blockchain en arrière-plan n'est pas très parlante pour des élèves qui découvrent le sujet. J'ajouterais un affichage clair dans la console :
> Afficher chaque bloc créé avec son index, son horodatage, son *nonce*, son hash et le hash du bloc précédent.
> Ajouter un petit menu interactif en ligne de commande.
>


## 3. Analyse critique de la réponse

La réponse que ChatGPT nous a donné est un bon point de départ. Elle donne une bonne idée des choses qu'il faut apprendre afin de commencer notre cours sur les blockchaines en rust. Évidemment, il manque les détails extrêmment précis pour réellement savoir où se diriger, mais il y a assez pour avoir une idée d'il faut faire quoi.

## 4. Sources retenues pour les notes de cours

Pour s’assurer que nos explications soient rigoureuses, on va s'appuyé sur plusieurs sources complémentaires :

* **Le livre blanc de Bitcoin (Satoshi Nakamoto) & Ethereum.org :** On va utilisé ces deux ressources pour la partie théorique. Le document original de Bitcoin explique super bien le problème de la double dépense et le chaînage de blocs, tandis que la documentation d’Ethereum vulgarise très clairement la différence entre *Proof of Work* et *Proof of Stake*, ainsi que le fonctionnement des *Smart Contracts*.
* **The Rust Programming Language & Docs.rs :** Pour l’aspect programmation, on va sa basé directement sur la documentation officielle de Rust et les pages des bibliothèques `sha2` et `serde` afin d’écrire un code propre et idiomatique.

## 5. Article : Pourquoi Rust s’impose dans l’infrastructure Blockchain

* **Lien :** https://medium.com/@dehvcurtis/why-rust-is-the-future-of-blockchain-b38356240a22 

Cet article analyse pourquoi rust et les nouvelles générations de blockchains (comme Solana, Polkadot ou Near) sont devenus le language le plus gros pour les blockchains. L’auteur qu'ils doivent traiter des milliers de transactions par seconde tout en protégeant des informations financières importantes, une faille de gestion de mémoire peut causer des pertes majeurs. Grâce au ownership et son borrow checker, Rust éliminie complètement ces vulnérabilités.

**Pourquoi c’est pertinent pour mon projet :**
Cet article confirme que le choix de Rust pour notre projet n’est pas juste un exercice académique : c’est littéralement le langage standard pour les blockchains en ce moment. Ça me permet de voir comment les vrais blockchaines fonctionnerait.

## 6. Sources réseaux sociaux / YouTube

* **But how does bitcoin actually work? — 3Blue1Brown (YouTube)**
  J’ai vraiment aimé cette vidéo parce qu’elle explique toute la mécanique mathématique derrière la blockchain de façon ultra visuelle. On voit concrètement comment les signatures numériques empêchent quelqu’un de falsifier une transaction, et pourquoi il est statistiquement impossible de tricher sur le *Proof of Work* sans posséder plus de la moitié de la puissance de calcul du réseau. Ça m’a énormément aidé à structurer mes schémas pour vulgariser le sujet.

* **Coding a Blockchain in Rust — Tutoriel pratique (YouTube)**
  Contrairement aux vidéos purement théoriques, celle-ci montre le développement d’une blockchain directement dans un terminal avec Cargo. Le créateur part d’un projet vide, configure `serde` et `sha2`, code la boucle de minage et teste la détection d’une modification frauduleuse dans un bloc. Voir quelqu’un déboguer en direct les erreurs classiques du compilateur Rust sur les chaînes de caractères (`String` vs `&str`) et les vecteurs m’a donné une structure claire pour bâtir ma propre démonstration.

## 7. Synthèse

Cette veille technologique nous permet de bien comprendre la théorie des blockchains avec la pratique de Rust. En combinant le plan généré par l'IA avec un article sur l'industrie et des vidéos pratiques, on a maintenant une idée clair pour le cours

Même si notre blockchain reste une version simplifié, elle appliquera les mêmes principes que les vraies(ex, le chainage, preuve de travail et la détection de fraude). Maintenant, on a tout ce qu'il faut pour complété nos notes de cours