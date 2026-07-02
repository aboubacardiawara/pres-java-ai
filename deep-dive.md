---
marp: true
theme: default
paginate: true
---
# Deep Dive / Annexes
## Approfondissements techniques

Slides optionnelles pour aller plus loin sur certains concepts
---

# 🧠 Comment un LLM “voit” le texte

Un LLM ne lit pas des mots.

Il manipule uniquement des **tokens numériques**.

```
Texte → Tokens → Token IDs → Vecteurs → Calculs
```

👉 Objectif : prédire le prochain token

---

# 🔢 Tokenization (approfondissement)

- Découpage du texte en sous-unités
- Pas basé sur les mots
- Optimisé pour performance et vocabulaire

Exemples :
- "Spring AI" → ["Spring", "AI"]
- "l'architecture" → peut être fragmenté

👉 Impact direct sur coût et limite de contexte

---

# 📏 Context Window (mémoire du modèle)

Le contexte = tout ce que voit le modèle :

- prompt système
- message utilisateur
- historique
- documents injectés

```
Prompt + Contexte + Docs = Context Window
```

👉 Limite en tokens → mémoire finie

---

# 🧠 Embeddings (détail)

Un embedding = représentation vectorielle d’un texte

- texte → vecteur (ex: 768 dimensions)
- capture le sens sémantique
- permet la comparaison

Exemple :
- "Java AI" proche de "Spring AI"
- éloigné de "football"

👉 Similarité = cosine similarity

---

# 🗄️ Vector Database

Stocke des embeddings et permet :

- recherche sémantique
- similarité de sens
- top-K résultats

```
Question → Embedding → Similarity Search → Documents
```

👉 Contraire de SQL (match exact)

---

# 🔁 RAG — détail du pipeline

```
1. User question
2. Embedding question
3. Vector search
4. Retrieval documents
5. Prompt enrichi
6. LLM call
7. Response
```

👉 Le LLM devient un moteur augmenté par les données

---

# ⚖️ RAG vs Fine-tuning

## RAG
- dynamique
- données externes
- facile à mettre à jour

## Fine-tuning
- modification du modèle
- coûteux
- statique

👉 En entreprise : RAG est le standard

---

# 🤖 Agents IA (concept avancé)

Un agent IA peut :

- raisonner
- planifier
- utiliser des outils

Composants :
- LLM (cerveau)
- Tools (API, DB)
- mémoire

```
User → Agent → Tools → LLM → Action
```

---

# ⚙️ Spring AI (vision technique)

Spring AI est une couche d’abstraction :

- intégration Spring Boot
- support multi-LLM
- vector stores intégrés

```
Spring Boot
   ↓
Spring AI
   ↓
LLM / Vector DB
```

---

# 🧪 Pourquoi c’est important

- standardisation des architectures IA
- réduction du code “glue”
- production-ready RAG
- intégration naturelle dans Java/Spring

👉 Base des applications IA modernes