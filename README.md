# 💳 TaPaie — Votre compagnon en finance numérique

**TaPaie** est une application mobile de gestion de finance personnelle et de transfert d'argent. Elle offre une expérience bancaire moderne, sécurisée et intuitive permettant aux utilisateurs de gérer leur argent, d'envoyer des fonds instantanément et de suivre leurs activités en temps réel.

---

## ✨ Fonctionnalités principales

- 🔐 **Authentification sécurisée** : Connexion par Email/Mot de passe, Google et Apple (Firebase Auth).
- 🚀 **Onboarding fluide** : Présentation des services en 3 étapes.
- 📊 **Tableau de bord intelligent** : Solde total en temps réel, actions rapides (Envoyer, Demande, Recharger, Scan), contacts récents et historique des transactions.
- 💸 **Transfert d'argent instantané** : Sélection du destinataire, pavé numérique personnalisé, calcul automatique des frais et confirmation avec nouveau solde.
- 🔔 **Suivi en temps réel** : Synchronisation des données via Firebase Firestore.
- 🛡️ **Sécurité backend** : Logique métier financière et transactions atomiques gérées par Laravel.

---

## 🛠️ Stack technique

| Couche | Technologie | Rôle |
| :--- | :--- | :--- |
| **Mobile** | Flutter & Dart | Interface utilisateur cross-platform (Android / iOS) |
| **Backend API** | Laravel (PHP) | Logique métier, gestion des soldes, transferts, frais |
| **Base de données & Auth** | Firebase (Auth, Firestore, FCM) | Authentification, synchronisation temps réel, notifications |
| **Outils** | VS Code, Git, Postman | Développement et tests |

---

## 🏗️ Architecture

```text
[ Application Flutter ]
       │                     │
       │ REST API (Sanctum)  │ Temps réel / Auth
       ▼                     ▼
[ Backend Laravel ] ──► [ Firebase Firestore & Auth ]