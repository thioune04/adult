# 🏷️ Analyse du dataset Adult – Prédiction des revenus (>50K)

## 1️⃣ Description du projet

Ce projet consiste à analyser le **jeu de données Adult (UCI)** et à prédire si un individu gagne plus de 50 000$ par an.  
Le dataset contient des informations socio-démographiques, économiques et professionnelles sur des adultes américains.

**Objectifs principaux :**
- Comprendre la structure et les caractéristiques du dataset  
- Prétraiter les données (valeurs manquantes, encodage, standardisation)  
- Entraîner et comparer différents modèles de machine learning :  
  - Régression logistique  
  - K plus proches voisins (KNN)  
  - Arbre de décision  
- Évaluer la performance des modèles avec des métriques adaptées  
- Identifier les limites et proposer des pistes d’amélioration  

---

## 2️⃣ Contenu du dataset

Le dataset contient 32 561 observations et 15 variables :

| Variable | Type | Description |
|----------|------|------------|
| age | Numérique | Âge de l’individu |
| workclass | Catégorielle | Statut professionnel |
| fnlwgt | Numérique | Poids d’échantillonnage (supprimé pour ML) |
| education | Ordinale | Niveau d’éducation (supprimé, remplacé par `education_num`) |
| education_num | Numérique | Encodage du niveau d’éducation |
| marital_status | Catégorielle | Situation matrimoniale |
| occupation | Catégorielle | Profession |
| relationship | Catégorielle | Relation familiale |
| race | Catégorielle | Origine ethnique |
| sex | Binaire | Sexe de l’individu |
| capital_gain | Numérique | Gain en capital |
| capital_loss | Numérique | Perte en capital |
| hours_per_week | Numérique | Nombre d’heures travaillées par semaine |
| native_country | Catégorielle | Pays d’origine |
| income | Binaire | Revenu annuel (>50K ou ≤50K) |

---

## 3️⃣ Prétraitement des données

- **Valeurs manquantes** : remplacées par la modalité la plus fréquente  
- **Encodage** :  
  - Variables nominales → One-Hot Encoding  
  - Variable binaire (`sex`) → One-Hot Encoding  
  - Variables numériques conservées telles quelles  
- **Standardisation** : appliquée aux modèles sensibles à l’échelle (KNN, régression logistique)  
- **Suppression** : `education` et `fnlwgt` pour éviter redondance et bruit  

---

## 4️⃣ Modèles entraînés

1. **Régression logistique**  
   - Accuracy : 0.85  
   - F1-score (>50K) : 0.67  

2. **K plus proches voisins (KNN)**  
   - Accuracy : 0.83  
   - F1-score (>50K) : 0.63  

3. **Arbre de décision**  
   - Accuracy : 0.86  
   - F1-score (>50K) : 0.67  

---

## 5️⃣ Évaluation et visualisation

- **Métriques utilisées** : accuracy, précision, rappel, F1-score  
- **Visualisations** :  
  - Matrices de confusion  
  - Comparaison graphique des performances par métrique  

---

## 6️⃣ Limites et pistes d’amélioration

- Déséquilibre des classes (>50K minoritaire)  
- Hyperparamètres non optimisés  
- Analyse des biais socio-économiques non approfondie  
- Pistes d’amélioration : rééchantillonnage, sélection de variables, modèles avancés (Random Forest, XGBoost), validation croisée  

---

## 7️⃣ Instructions pour exécuter le projet

1. Cloner le repository :  
```bash
git clone <URL_DU_REPO>

