---
marp: true
theme: default
paginate: true
---

# Workshop Java AI
## Retour d'expérience.

---

# Objectifs du workshop

- Découvrir l'écosystème Java pour l'IA (Spring AI)
- Comprendre les concepts de base des LLM
- Explorer le framework Spring AI
- Découvrir les applications RAG (Retrieval-Augmented Generation)

---

# Spring AI

Le formateur s'est principalement appuyé sur **Spring AI**.

Le framework permet de :

- communiquer avec différents LLM
- intégrer facilement des modèles d'IA dans une application Java
- connecter des bases de données vectorielles
- construire des assistants IA

---

# Architecture d'une application RAG

Une application RAG combine :

- une application Java
- un LLM
- une base de données vectorielle
- les documents métier de l'entreprise

L'objectif est de produire des réponses basées sur les données de l'entreprise.

---

# Fonctionnement

```text
Utilisateur
      │
      ▼
Application Java (Spring AI)
      │
      ├────────► Base vectorielle
      │            ▲
      │            │
      │      Recherche des documents
      │
      ▼
LLM
      │
      ▼
Réponse enrichie
```

---

# Démonstration

Le formateur a présenté une application RAG.

Principe :

1. l'utilisateur pose une question ;
2. l'application recherche les informations pertinentes dans la base vectorielle ;
3. ces informations sont envoyées au LLM ;
4. le LLM génère une réponse contextualisée.

---

# Cas d'usage

Exemple : boutique en ligne.

L'utilisateur peut demander :

- Quel ordinateur est adapté au développement Java ?
- Quelle est la différence entre ces deux modèles ?
- Quels produits sont compatibles avec celui-ci ?
- Quelle est la politique de retour ?

Le LLM répond à partir des informations du catalogue.

---

# Ce qu'il faut retenir

- Découverte de Spring AI
- Compréhension du fonctionnement d'une application RAG
- Intérêt des bases de données vectorielles
- Cas d'usage concrets pour améliorer l'expérience utilisateur