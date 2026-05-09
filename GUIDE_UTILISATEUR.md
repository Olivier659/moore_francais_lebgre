# 📘 Guide Utilisateur — Système de Traduction Moore ↔ Français

> Ce guide vous accompagne pas à pas dans la compréhension et l'utilisation du projet de traduction automatique Moore-Français.

---

## 📋 Table des Matières

1. [Vue d'ensemble](#1-vue-densemble)
2. [Prérequis et Installation](#2-prérequis-et-installation)
3. [Structure du projet](#3-structure-du-projet)
4. [Exécuter le notebook](#4-exécuter-le-notebook)
5. [Comprendre chaque section](#5-comprendre-chaque-section)
6. [Interpréter les résultats](#6-interpréter-les-résultats)
7. [Limites connues](#7-limites-connues)
8. [Questions fréquentes](#8-questions-fréquentes)

---

## 1. Vue d'ensemble

Ce projet implémente un système de traduction automatique **Moore → Français** basé sur une architecture **Seq2Seq avec mécanisme d'Attention**.

```
Phrase en Moore  →  [Modèle IA]  →  Traduction en Français
```

| Caractéristique | Valeur |
|---|---|
| Architecture | Seq2Seq + Attention (GRU) |
| Optimiseur | Adam (lr=0.001) |
| Tokenisation | Niveau caractère |
| Division données | 80% train / 20% test |
| Itérations | 20 000 |

---

## 2. Prérequis et Installation

### Avec Anaconda (recommandé)

```bash
# Ouvrir l'Anaconda Prompt et naviguer vers le projet
cd C:\Users\1\Desktop\Projets\moore_francais_lebgre

# Activer votre environnement (ex: medical_ai)
conda activate medical_ai

# Lancer Jupyter
C:\Users\1\anaconda3\envs\medical_ai\Scripts\jupyter.exe notebook
```

### Bibliothèques nécessaires

| Bibliothèque | Utilité |
|---|---|
| `torch` | Construction et entraînement du modèle |
| `matplotlib` | Affichage de la courbe de perte |
| `numpy` | Calculs numériques |
| `scikit-learn` | Division train/test |
| `nltk` | Calcul du score BLEU |

> La première cellule du notebook installe tout automatiquement avec `!pip install`.

---

## 3. Structure du projet

```
moore_francais_lebgre/
│
├── 📓 traduction_moore_francais.ipynb   ← Fichier principal à exécuter
│
├── 📂 corpus/
│   ├── moore.txt                         ← 5 330 tokens en langue Moore
│   └── francais.txt                      ← 5 330 tokens en langue Française
│
├── 📄 README.md                          ← Description du projet (GitHub)
└── 📄 .gitignore                         ← Fichiers exclus de Git
```

---

## 4. Exécuter le notebook

### Étape 1 : Ouvrir Jupyter
Après avoir lancé Jupyter (voir section 2), cliquez sur `traduction_moore_francais.ipynb` dans le navigateur.

### Étape 2 : Lancer l'exécution complète
Dans le menu Jupyter :
```
Kernel  →  Restart & Run All
```
Confirmez en cliquant **"Restart and Run All Cells"**.

### Étape 3 : Attendre la fin de l'entraînement
L'entraînement dure environ **3 à 5 minutes** sur CPU. Vous verrez la progression :
```
Lancement de l entraînement...
Iter 2000 (10%) Loss: 2.3580
Iter 4000 (20%) Loss: 2.1020
...
Iter 20000 (100%) Loss: 1.3034
Entraînement termine.
```

### Étape 4 : Tester votre propre phrase
Dans la **dernière cellule** du notebook, modifiez la variable :
```python
mot_moore = "naaba"   # ← Changez ce mot
```
Puis appuyez sur `Shift + Enter` pour exécuter.

---

## 5. Comprendre chaque section

### Section 0 — Présentation
Explique le choix de l'architecture Seq2Seq et justifie pourquoi elle est adaptée au Moore (langue à faibles ressources).

### Section 1 — Analyse Critique du Corpus
> **C'est la section la plus importante du projet.**

Elle prouve, via 3 diagnostics, que le corpus fourni est un **vocabulaire BPE** (liste de fragments de mots) et **non** un corpus de phrases traduites. Cette analyse est confirmée par l'expertise linguistique du locuteur Mossi natif.

### Section 2 — Modèle Seq2Seq + Attention
Construction du modèle en PyTorch :
- **Encodeur** : Lit la séquence Moore caractère par caractère
- **Mécanisme d'Attention** : Identifie quels caractères Moore sont importants pour chaque caractère Français
- **Décodeur** : Génère la traduction caractère par caractère

### Section 3 — Entraînement + Courbe de Perte
Entraîne le modèle sur 80% des données et affiche la **courbe de perte** (loss curve). Une courbe décroissante prouve que le modèle apprend.

### Section 4 — Évaluation BLEU
Mesure la qualité des traductions sur les 20% restants grâce au **score BLEU** — métrique standard en traduction automatique.

### Section 5 — Conclusions
Résume les résultats, les limitations et propose des solutions pour un vrai système de traduction.

### Section 6 — Test Interactif
Permet de tester le modèle sur n'importe quel mot Moore.

---

## 6. Interpréter les résultats

### La courbe de perte (Loss Curve)

```
Valeur élevée (2.3) → Le modèle ne sait rien au départ
       ↓
Valeur basse (1.3)  → Le modèle a appris des patterns
```

| Loss | Interprétation |
|---|---|
| > 3.0 | Modèle qui n'a pas encore appris |
| 2.0 - 3.0 | Début de l'apprentissage |
| 1.0 - 2.0 | Convergence correcte ✅ |
| < 0.5 | Potentiel overfitting (mémorisation) |

Notre modèle atteint **1.30**, ce qui est une convergence normale pour ce type de données.

### Le score BLEU

| Score BLEU | Qualité |
|---|---|
| 0.0 - 0.1 | Très faible (données mal alignées) |
| 0.1 - 0.3 | Acceptable pour une langue à faibles ressources |
| 0.3 - 0.5 | Bon |
| > 0.5 | Excellent |

> Notre score est faible car le corpus n'est pas un corpus de traduction. Ce n'est pas un problème du modèle, mais des données.

---

## 7. Limites connues

| Limite | Cause | Solution |
|---|---|---|
| Traductions incohérentes | Corpus BPE non aligné | Utiliser un corpus de phrases parallèles |
| Score BLEU bas | Même cause | Corpus OPUS Moore-Français |
| Modèle lent sans GPU | CPU only | Utiliser Google Colab avec GPU gratuit |
| Mots inconnus | Hors vocabulaire | Augmenter les données |

---

## 8. Questions fréquentes

**Q : Pourquoi "naaba" est traduit par "doivent" ?**
R : Parce que dans le corpus, la ligne correspondant à "naaba" en Moore est "doivent" en Français — un alignement aléatoire. "naaba" signifie en réalité "chef" ou "roi" en Moore.

**Q : Qu'est-ce que le BPE ?**
R : Byte Pair Encoding — une technique de découpage des mots en fragments. Ex: "traduction" → "traduct" + "##ion". Le corpus fourni est une liste de ces fragments, pas des phrases.

**Q : Comment améliorer les traductions ?**
R : Avec un vrai corpus de phrases parallèles Moore-Français, ou en utilisant le modèle **NLLB-200 de Meta AI** qui supporte les langues à faibles ressources comme le Moore.

**Q : Jupyter ne reconnaît pas torch ?**
R : Vérifiez que vous êtes dans le bon environnement conda avant de lancer Jupyter.

**Q : L'entraînement est trop lent ?**
R : Réduisez n_iters=20000 à n_iters=5000 dans la fonction run_training() pour un test rapide.

---

*Guide rédigé dans le cadre du test technique ML Engineer — Traduction Moore-Français*
