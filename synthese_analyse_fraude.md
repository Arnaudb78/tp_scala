# Synthèse de l'Analyse de Fraude - Projet Scala/Spark

## Introduction

Ce document présente une synthèse de l'analyse des données de transactions effectuée dans le cadre du projet de détection de fraude. L'analyse a été réalisée à l'aide d'Apache Spark avec Scala sur un dataset de 13,3 millions de transactions.

---

## 1. Quels patterns principaux sont observés ?

### Distribution des montants

- **Majorité des transactions de faible montant** : 39,62% des transactions sont entre 10-50€, 31,11% entre 50-200€, et seulement 2,4% dépassent 200€
- **Montant moyen** : 42,98€ par transaction
- **Montant maximum observé** : 6820,20€

### Patterns temporels

- **Pics d'activité en journée** : Les heures de pointe sont 12h (7,17% des transactions), 11h (7,09%) et 7h (6,78%)
- **Faible activité nocturne** : Moins de 1% des transactions entre 0h et 4h
- **Distribution équilibrée sur la semaine** : Environ 1,9 million de transactions par jour, avec une légère hausse le jeudi

### Comportement géographique

- **Mobilité anormale** : Certaines cartes sont utilisées dans jusqu'à 358 villes différentes (carte 3239)
- **99,56% des cartes suspectes** : 4053 cartes sur 4071 analysées présentent au moins un critère de suspicion, principalement lié à l'utilisation dans plus de 3 villes différentes

### Taux d'erreur

- **Taux global** : 1,59% des transactions présentent des erreurs
- **Cartes à haut risque** : Certaines cartes ont un taux d'erreur jusqu'à 14,96% (carte 2220)
- **Types d'erreurs** : "Insufficient Balance", "Bad PIN", "Bad Card Number", "Technical Glitch"

### Catégories de marchands (MCC)

- **Catégories les plus fréquentes** : 
  - Grocery Stores, Supermarkets (1,6M transactions)
  - Miscellaneous Food Stores (1,5M transactions)
  - Service Stations (1,4M transactions)
- **Catégories à montant élevé** : Cruise Lines (moyenne de 1551,42€), Airlines (moyenne de 729,83€)

### Vélocité des transactions

- **Moyenne** : 1,97 transactions par carte par jour
- **Maximum observé** : 29 transactions en une seule journée (carte 2408)
- **466 cartes** présentent plus de 10 transactions par jour

---

## 2. Quels indicateurs semblent utiles pour un futur modèle ?

### Indicateurs de vélocité

- **Nombre de transactions par carte par jour** : Détecte les pics d'activité anormaux
- **Maximum de transactions en une journée** : 29 transactions observées, seuil suspect à > 10/jour

### Indicateurs financiers

- **Montant total journalier par carte** : 15 cartes dépassent 5000€/jour (seuil critique)
- **Montant moyen par transaction** : Comparaison avec le comportement historique
- **Maximum observé** : 6820,20€ en une seule transaction

### Indicateurs géographiques

- **Nombre de villes différentes par carte** : Jusqu'à 358 villes pour une seule carte
- **Seuil suspect** : Plus de 3 villes différentes (4053 cartes concernées)

### Indicateurs de fiabilité

- **Ratio de transactions avec erreur** : Taux global de 1,59%, certaines cartes jusqu'à 14,96%
- **Seuil suspect** : Plus de 10% d'erreurs (5 cartes identifiées)

### Score de risque composite

- **Score pondéré** : Combinaison de plusieurs indicateurs (vélocité, montant, géographie, erreurs)
- **Niveaux de risque** : 
  - CRITIQUE : 6 cartes (score ≥ 75)
  - ÉLEVÉ : 474 cartes
  - MODÉRÉ : 3573 cartes

### Indicateurs contextuels

- **Catégorie MCC** : Certaines catégories plus risquées (transferts d'argent, paris)
- **Type de transaction** : Online vs physique (chip/swipe)
- **Heure de transaction** : Transactions à des heures inhabituelles

---

## 3. Quelles limites présentent ces données ?

### Absence de labels de fraude confirmée

- **Problème** : Pas de colonne indiquant si une transaction est réellement frauduleuse
- **Impact** : Impossible de mesurer la précision de la détection ou de valider si les 4053 cartes suspectes sont effectivement frauduleuses
- **Note** : Le fichier `train_fraud_labels.json` existe mais n'a pas été intégré dans l'analyse principale

### Données incomplètes

- **Valeurs nulles** : 
  - Codes MCC manquants pour certaines transactions
  - Colonne "errors" parfois vide
  - Informations géographiques manquantes pour les transactions en ligne (merchant_city = "ONLINE")
- **Impact** : Peut fausser les statistiques, notamment pour l'analyse géographique

### Seuils arbitraires

- **Problème** : Les seuils sont définis manuellement sans validation statistique :
  - > 10 transactions/jour
  - > 3 villes différentes
  - > 5000€/jour
  - > 10% d'erreurs
- **Impact** : Risque de faux positifs élevés (99,56% des cartes marquées comme suspectes semble excessif)

### Absence de contexte historique client

- **Problème** : Pas d'historique du comportement "normal" de chaque client
- **Impact** : Difficile de détecter les anomalies par rapport à l'habitude individuelle. Un client avec un train de vie élevé pourrait être faussement flaggé

### Données statiques (batch processing)

- **Problème** : L'analyse est effectuée en batch sur des données historiques, pas en temps réel
- **Impact** : Un système de détection de fraude efficace nécessite une détection en temps réel pour bloquer les transactions suspectes avant validation

### Limites géographiques

- **Problème** : Les transactions en ligne n'ont pas de localisation géographique fiable (merchant_city = "ONLINE", zip = NULL)
- **Impact** : L'indicateur de mobilité géographique est moins fiable pour les transactions en ligne

### Qualité des données

- **Format des montants** : Présence du symbole "$" nécessite un nettoyage
- **Montants négatifs** : Présence de transactions avec montants négatifs (ex: $-77.00) qui peuvent être des remboursements

---

## Conclusion

L'analyse révèle plusieurs patterns intéressants :
- Une distribution normale des montants avec peu de transactions élevées
- Des pics d'activité en journée
- Un nombre important de cartes utilisées dans de multiples villes
- Un taux d'erreur global faible mais certaines cartes présentent des taux très élevés

Les indicateurs identifiés (vélocité, montant, géographie, erreurs) semblent pertinents pour un futur modèle ML, mais nécessitent une calibration avec des labels de fraude confirmée.

Les principales limites sont l'absence de labels, des seuils arbitraires, et l'absence de contexte historique client, ce qui limite la précision de la détection.

---
