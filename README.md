# 🌍 Système de Traduction Moore ↔ Français

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-orange.svg)](https://pytorch.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **Test technique ML Engineer** — Construction d'un système de traduction automatique pour le Moore, langue à faibles ressources parlée au Burkina Faso.

---

## 📖 Description du projet

Ce projet implémente un système de traduction automatique **Moore → Français** en utilisant une architecture **Seq2Seq avec mécanisme d'Attention (GRU)**, entraînée sur un corpus bilingue fourni.

### 🔬 Découverte clé lors de l'analyse

L'analyse approfondie du corpus révèle qu'il s'agit de **deux vocabulaires BPE (Byte Pair Encoding)** indépendants — non pas de phrases parallèles alignées. Cette observation critique est documentée et analysée dans le notebook avec une validation statistique et une vérification par un **locuteur natif Mossi**.

---

## 🏗️ Architecture du modèle

```
Entrée Moore  →  [Encodeur GRU]  →  Vecteur de contexte
                                          ↓
Sortie Français ← [Décodeur GRU] ← [Mécanisme d'Attention]
```

| Composant | Détail |
|---|---|
| **Encodeur** | GRU unidirectionnel, hidden_size=256 |
| **Décodeur** | GRU avec Attention de Luong |
| **Optimiseur** | Adam (lr=0.001) |
| **Tokenisation** | Niveau caractère (pour préserver les caractères Moore) |
| **Division** | 80% entraînement / 20% test |

---

## 📁 Structure du projet

```
moore_francais_lebgre/
│
├── 📓 traduction_moore_francais.ipynb   # Notebook principal
│
├── 📂 corpus/
│   ├── moore.txt                         # Vocabulaire Moore (5 330 tokens)
│   └── francais.txt                      # Vocabulaire Français (5 330 tokens)
│
├── 📄 README.md                          # Ce fichier
└── 📄 .gitignore
```

---

## 🚀 Démarrage rapide

### Prérequis

- Python 3.10+
- Anaconda (recommandé)

### Installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/VOTRE_USERNAME/moore_francais_lebgre.git
cd moore_francais_lebgre

# 2. Installer les dépendances
pip install torch matplotlib pandas numpy scikit-learn nltk

# 3. Lancer Jupyter
jupyter notebook
```

### Exécution

Ouvrir `traduction_moore_francais.ipynb` et faire **Kernel → Restart & Run All**.

L'entraînement dure environ **2 à 5 minutes** sur CPU.

---

## 📊 Résultats

### Courbe de perte (20 000 itérations)

La loss décroît de **2.35 → 1.30** (−45%), confirmant que le modèle converge correctement.

```
Iter  2000 (10%) Loss: 2.3580
Iter  4000 (20%) Loss: 2.1020
Iter  6000 (30%) Loss: 2.0009
Iter  8000 (40%) Loss: 1.8649
Iter 10000 (50%) Loss: 1.7596
Iter 12000 (60%) Loss: 1.6937
Iter 14000 (70%) Loss: 1.5608
Iter 16000 (80%) Loss: 1.5289
Iter 18000 (90%) Loss: 1.3811
Iter 20000 (100%) Loss: 1.3034
```

---

## 🔍 Analyse critique du corpus

### Validation par un locuteur natif Mossi

| Mot Moore | Traduction correcte | Corpus fourni | Verdict |
|---|---|---|---|
| `naaba` | chef / roi | *doivent* | ❌ Faux |
| `Bark y sore` | Bonne route / Bon voyage | *possession* | ❌ Faux |
| `M paam fo` | Je te remercie | *santion toi des* | ❌ Faux |

### Conclusion

Le corpus fourni est un **vocabulaire BPE** (fragments de mots) et non un **corpus de phrases parallèles**. Cela explique les traductions incohérentes.

---

## 🛣️ Perspectives d'amélioration

Pour un vrai système de traduction Moore → Français :

1. **Corpus parallèle** : Bible multilingue, corpus OPUS, données collectées manuellement
2. **Fine-tuning NLLB-200 (Meta AI)** : Modèle multilingue supportant les langues à faibles ressources
3. **Validation continue par locuteur natif** : Indispensable pour les langues comme le Moore

---

## 🌍 À propos du Moore

Le Moore (également écrit Mooré) est la langue des Mossi, peuple majoritaire du Burkina Faso. C'est une langue **à faibles ressources** pour le NLP, ce qui en fait un cas d'étude particulièrement intéressant et socialement impactant pour la recherche en traduction automatique.

---

## 👤 Auteur

Projet réalisé dans le cadre d'un test technique ML Engineer.

---

## 📄 Licence

MIT License — voir le fichier [LICENSE](LICENSE) pour les détails.
