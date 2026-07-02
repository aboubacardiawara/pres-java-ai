---
marp: true
theme: default
paginate: true
---

# Retour d’expérience  
## Workshop Java (Spring) AI

Comprendre et implémenter une applicaiton RAG avec Java 

---

# Contexte du workshop

- Formation de 2 jours
- Thème : **Java + IA générative**
- Objectif principal :
  > Comprendre et utiliser Spring AI dans des architectures modernes

Deux axes :
- Compréhension des concepts IA (Jour 1)
- Implémentation d’une application RAG (Jour 2)

---

# Pourquoi ce workshop ?

Montrer qu'on peut construire des applications **RAG** dans l'écosystème Java.

---

# Sectoin 1: Echauffement - Terminologie & concepts IA

---

Besoin de créer un **socle commun** :

- Larle langage modèle (LLM)
- Comprendre les embeddings
- Comprendre les architectures RAG
- Parler un langage commun

---

# Les briques d’un LLM

Un LLM fonctionne autour de quelques concepts clés :

- Prompt
- Tokens
- Contexte
- Réponse

---

## Vue simplifiée

```
Utilisateur
    ↓
Prompt
    ↓
LLM
    ↓
Réponse
```

---

# Tokens & context window

- Un texte est découpé en **tokens**
- Le modèle traite des tokens, pas des mots
- Limite importante : la **fenêtre de contexte**

Conséquence :
> Tout ne peut pas être “retenu” par le modèle

Context Window => [Instructions + Question + Documents + Réponse]

---

# Prompt & instructions

Un prompt contient plusieurs niveaux :

- Instruction système (règles globales)
- Instruction utilisateur (question)
- Contexte ajouté (documents, historique)

---

# Embeddings & vecteurs

Concept clé pour la recherche sémantique :

- Un texte → transformé en vecteur numérique
- Permet de comparer des significations
- Base pour la recherche intelligente

---

# Bases de données vectorielles

Pourquoi ?

- SQL = recherche exacte
- Vector DB = recherche par similarité

Exemples d’usage :
- FAQ intelligente
- recherche documentaire
- assistants IA

---

# Section 2 — Recherche sémantique & RAG

---

# Pourquoi SQL ne suffit pas ?

Problème :

- SQL cherche des mots exacts
- Les utilisateurs formulent des questions variées

Solution :
> comprendre le sens, pas juste les mots

---

# Similarité vectorielle

```
Question utilisateur
        ↓
Embedding
        ↓
Comparaison avec base vectorielle
        ↓
Documents les plus proches
```

---

# RAG — Retrieval Augmented Generation

Principe :

> On enrichit le LLM avec des données externes

Objectif :
- réduire les hallucinations
- utiliser les données métier
- personnaliser les réponses

---

## Architecture RAG

```
Utilisateur
    ↓
Question
    ↓
Recherche vectorielle
    ↓
Documents pertinents
    ↓
LLM + contexte enrichi
    ↓
Réponse
```

---

# Section 3 — Concepts additionnels

---

# Agents IA

Un agent IA peut :

- raisonner
- planifier
- utiliser des outils
- exécuter des actions

---

# Tools / Skills

Extensions du LLM :

- appeler des APIs
- interagir avec des systèmes externes
- exécuter des actions métiers

---

# Bonus: Mémoire & automatisation

Notions évoquées :

- mémoire court / long terme
- continuité des conversations
- automatisation de tâches complexes

---

# Discussion du workshop

Question centrale :

> L’IA va-t-elle remplacer les développeurs ?

Points abordés :
- transformation du métier
- augmentation des développeurs
- importance de l’architecture
- montée des applications agentiques

---

# Section 4 — Spring AI

---

# Pourquoi Spring AI ?

Spring AI permet de :

- standardiser l’usage des LLM
- intégrer facilement dans Spring Boot
- changer de provider sans refonte
- connecter des vector stores

---

# Positionnement

Spring AI = couche d’abstraction :

```
Application Spring Boot
        ↓
Spring AI
        ↓
LLM / Vector DB
```

---

# Section 5 — Application RAG (cas pratique)

---

# Cas étudié : boutique en ligne

Utilisateur peut demander :

- recommandations produits
- comparaisons
- compatibilité
- informations catalogue

---

# Architecture globale

```
Utilisateur
    ↓
Application Spring Boot
    ↓
Spring AI
    ↓
LLM + Vector DB
    ↓
Réponse contextualisée
```

---


# Vue complète du flux

```
Question
   ↓
Embedding
   ↓
Vector DB → Documents
   ↓
Prompt enrichi
   ↓
LLM
   ↓
Réponse
```

---
# Problématiques clés des systèmes LLM / RAG

## Ce que les ingénieurs pourraient identifier.

---

- Context window saturée → information tronquée
- Architecture & performance (latence, coût)
- Qualité des réponses
- Sécurité & robustesse
- (D'autres propositions ? cher public)

---

## 💡 Idée clé

> Le problème n’est presque jamais le modèle  
> mais l’architecture autour du modèle

---

# Section 6 — Conclusion

---

# Ce qu’il faut retenir

- Spring AI simplifie l’intégration dans l’écosystème Java
- L’IA générative est un outil puissant, les cas d’usage sont nombreux et doivent reposer sur des briques solides (cf. section problematiques)
- Comprendre certains fondamentaux (n'importe quel outil) permet d'avoir un recul critique et de mieux exploiter les outils. N'ayez pas peur de plonger dans abysses de la technique et remonter avec des croissants. Ce n'est pas se casser la tête, c'est eviter de jouer à la roulette russe avec l'argent des gens


---

# Fin

## Merci

Des Questions ? Des remarques ? Des croissants ?