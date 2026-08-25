# TP — Modèles de langage basés sur les N-grammes

## Traitement Automatique du Langage Naturel (NLP)

**Niveau :** Master  
**Langage :** Python  
**Thème :** Modélisation statistique du langage  
**Année académique :** 2026–2027

---

## Description

Ce projet consiste à construire progressivement un modèle de langage
statistique basé sur les N-grammes à partir d'un petit corpus textuel.

Le projet permet de comprendre comment un corpus de textes peut être
transformé en tokens, puis en N-grammes et en probabilités utilisées pour
réaliser différentes tâches de traitement automatique du langage naturel.

Le cheminement principal est :

**Corpus → Tokenisation → N-grammes → Fréquences → Probabilités → Modèle de langage → Applications NLP**

---

## Objectifs

Ce TP permet de :

- construire et nettoyer un corpus textuel ;
- effectuer la tokenisation ;
- construire des unigrammes, bigrammes et trigrammes ;
- calculer les fréquences des N-grammes ;
- calculer des probabilités conditionnelles ;
- construire un modèle de langage bigramme ;
- prédire le mot suivant ;
- générer automatiquement une phrase ;
- calculer la probabilité d'une phrase ;
- comparer deux phrases ;
- réaliser une correction contextuelle ;
- comprendre le problème des comptes nuls ;
- appliquer le lissage de Laplace ;
- comparer les modèles unigramme, bigramme et trigramme ;
- comprendre la perplexité ;
- comprendre les limites des modèles N-grammes.

---

## Structure du projet

```text
TP_Ngram/
│
├── .venv/
│
├── data/
│   └── corpus.txt
│
├── notebooks/
│   └── TP_Ngrammes.ipynb
│
├── requirements.txt
├── README.md
└── .gitignore