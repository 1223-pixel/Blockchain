# OST : Blockchain

**Enseignante :** Dr. Nadia FETTAH  
**Établissement :** INSA Centre Val de Loire  
**Formation :** STI 5A – Apprentis (FISA)  
**Année universitaire :** 2026/2027

---

## 🎯 Objectif du cours

Découvrir ce qu'est une blockchain, à quoi elle sert et comment elle fonctionne :
la structure des blocs, les transactions, le minage et les crypto-monnaies.

---

## 📚 Programme

### 1. Introduction à la Blockchain
- À quoi sert une blockchain : partager des données de façon sécurisée, sans tiers de confiance
- Les bases : réseau pair à pair (P2P), cryptographie asymétrique, consensus distribué
- La genèse : Bitcoin et l'article de Satoshi Nakamoto (2008)
- Les caractéristiques : persistance des données, historique et traçabilité

### 2. Architecture et fonctionnement
- Structure d'un bloc et de son en-tête : version, hash du bloc précédent, timestamp, bits, nonce, racine de Merkle
- Chaînage des blocs par le hash : pourquoi un bloc ne peut pas être modifié
- Arbre de Merkle : une seule empreinte pour toutes les transactions
- Règle de la chaîne la plus longue

### 3. Transactions et consensus de minage
- Preuve de travail (PoW) : trouver un hash qui commence par N zéros
- Le minage : une course entre les mineurs pour valider le bloc suivant
- La difficulté : comment elle règle la vitesse de création des blocs (environ 10 minutes pour Bitcoin)
- Preuve d'enjeu (PoS) : la comparer à la PoW

### 4. Crypto-monnaies et Bitcoin
- Pourquoi les mineurs sont rémunérés et comment la monnaie est créée
- Le vocabulaire de Bitcoin : adresse, transaction, bloc, nœud, mineur
- Le parcours d'une transaction : de l'envoi à la confirmation

---

## 📝 TD : Conception d'une blockchain pour la traçabilité du matériel informatique

Une université veut suivre l'historique de ses équipements (ordinateurs, tablettes, serveurs).
Sa base de données centralisée pose problème : les données peuvent être modifiées, on ne sait pas
qui a fait quoi et du matériel disparaît. Elle choisit donc une **blockchain privée**
partagée entre **5 participants** : fournisseur, service informatique, laboratoire,
responsable du parc et étudiant.

**Travail demandé :**
1. **Analyse du besoin** : quel problème veut-on résoudre ? Pourquoi une blockchain plutôt qu'une base de données ?
2. **Architecture du réseau** : participants, nombre de nœuds, communication entre eux
3. **Création des transactions** : transformer les 5 événements de suivi de l'ordinateur PC-001 en transactions (identifiant, date, expéditeur, destinataire, opération)

---

## 📁 Organisation du dépôt

```
Blockchain/
├── Cours/
│   └── COURS-BLOCKCHAIN.pdf
└── TD/
    └── Exercice_Blockchain_TP.pdf
```

---

## 📖 Bibliographie

- Livre blanc : *Comprendre la Blockchain*
- Godebarge : *Principes clés d'une application blockchain*
- [La blockchain expliquée aux développeurs web (Marmelab)](https://marmelab.com/blog/2016/05/12/blockchain-expliquee-aux-developpeurs-web-la-theorie.html)
- [Jenny from the blockchain (Scott Logic)](http://blog.scottlogic.com/2016/04/04/jenny-from-the-blockchain.html)
- [Éléments fondamentaux d'un bloc (w3r.one)](https://w3r.one/fr/blog/blockchain-web3/architecture-blockchain/conception-de-blocs/elements-fondamentaux-bloc-blockchain)
