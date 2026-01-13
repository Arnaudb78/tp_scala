# Synthèse de l'Analyse de Fraude - Projet Scala/Spark

## Introduction

Ce document présente une synthèse de l'analyse des données de transactions effectuée dans le cadre du projet de détection de fraude. L'analyse a été réalisée à l'aide d'Apache Spark avec Scala et vise à identifier les patterns suspects dans les transactions bancaires.

---

## 1. Quels patterns principaux sont observés ?

### 1.1 Distribution des montants de transactions

L'analyse révèle une distribution fortement asymétrique des montants :
- **Majorité des transactions de faible montant** : La grande partie des transactions se situe en dessous de 50€, ce qui correspond à un comportement normal de consommation quotidienne.
- **Transactions élevées rares** : Les transactions supérieures à 200€ sont relativement peu fréquentes et méritent une attention particulière car elles peuvent indiquer des achats inhabituels ou des tentatives de fraude.

### 1.2 Patterns temporels

L'analyse temporelle des transactions montre :
- **Pics d'activité en journée** : Certaines heures présentent des pics d'activité significatifs, généralement pendant les heures de bureau et les heures de repas.
- **Transactions nocturnes suspectes** : Les transactions effectuées tard dans la nuit ou très tôt le matin peuvent être suspectes, car elles s'écartent du comportement habituel de la plupart des utilisateurs.
- **Variations hebdomadaires** : Des différences notables sont observées selon les jours de la semaine, avec généralement moins d'activité le week-end pour certains types de transactions.

### 1.3 Comportement géographique

- **Mobilité anormale** : Les cartes utilisées dans de nombreuses villes différentes sur une courte période (par exemple, plus de 3 villes) sont potentiellement compromises. Ce pattern suggère soit une carte volée utilisée rapidement avant blocage, soit une utilisation frauduleuse coordonnée.
- **Transactions "ONLINE"** : Un volume élevé de transactions en ligne peut masquer la localisation géographique réelle et nécessite une analyse spécifique.

### 1.4 Taux d'erreur

- **Taux d'erreur comme indicateur de fraude** : Un taux d'erreur élevé par carte peut indiquer des tentatives de fraude, notamment :
  - Essais multiples avec des cartes volées ou des données compromises
  - Tentatives de validation de cartes avant utilisation frauduleuse
  - Erreurs dues à des informations incorrectes (CVV, date d'expiration)

### 1.5 Catégories de marchands (MCC)

- **Concentration par catégorie** : Certaines catégories de marchands (identifiées par les codes MCC) concentrent un volume important de transactions.
- **Catégories à risque** : Certaines catégories comme les paris en ligne, les transferts d'argent, ou les achats de produits de luxe présentent un risque plus élevé.

### 1.6 Patterns de vélocité

- **Transactions multiples rapides** : Les cartes avec un nombre élevé de transactions par jour (par exemple, plus de 10 transactions/jour) peuvent indiquer :
  - Une utilisation normale intensive (rare)
  - Une tentative de fraude visant à maximiser les gains avant détection
  - Une carte compromise utilisée rapidement

---

## 2. Quels indicateurs semblent utiles pour un futur modèle ?

### 2.1 Indicateurs de vélocité

- **Nombre de transactions par carte par jour** : Indicateur clé pour détecter une activité anormale. Un pic soudain peut signaler une fraude.
- **Fréquence de transactions** : Temps écoulé entre les transactions peut révéler des patterns suspects (transactions très rapprochées géographiquement impossibles).

### 2.2 Indicateurs financiers

- **Montant total journalier par carte** : Un montant total journalier anormalement élevé (par exemple, > 5000€) peut indiquer une fraude.
- **Montant moyen par transaction** : Comparaison avec le comportement historique du client.
- **Écart-type des montants** : Les transactions avec des montants très variables peuvent être suspectes.

### 2.3 Indicateurs géographiques

- **Nombre de villes différentes utilisées par carte** : Plus ce nombre est élevé sur une courte période, plus le risque est grand.
- **Distance géographique entre transactions** : Calcul de la distance entre deux transactions successives. Des distances impossibles à parcourir dans le temps écoulé indiquent une fraude.
- **Ratio transactions physiques vs en ligne** : Un changement soudain dans ce ratio peut être suspect.

### 2.4 Indicateurs de fiabilité

- **Ratio de transactions avec erreur** : Un taux élevé d'erreurs peut indiquer des tentatives de fraude ou une carte compromise.
- **Types d'erreurs les plus fréquents** : Certains types d'erreurs peuvent être plus révélateurs que d'autres.

### 2.5 Indicateurs comportementaux

- **Écart au comportement habituel** : Comparaison avec la moyenne historique du client (montants moyens, catégories préférées, heures habituelles).
- **Score de risque composite** : Combinaison pondérée de plusieurs indicateurs pour créer un score de risque global.

### 2.6 Indicateurs contextuels

- **Catégorie MCC** : Certaines catégories sont intrinsèquement plus risquées.
- **Type de transaction** : Online vs physique (chip/swipe), contactless vs insertion.
- **Heure de transaction** : Transactions à des heures inhabituelles pour le client.
- **Jour de la semaine et période** : Week-end, jours fériés, périodes de soldes.

### 2.7 Indicateurs temporels avancés

- **Temps depuis la dernière transaction** : Un délai très court peut être suspect.
- **Patterns cycliques** : Détection de patterns répétitifs suspects.
- **Changements de comportement** : Détection de changements brusques dans les habitudes.

### 2.8 Recommandations pour le modèle ML

Pour un futur modèle de Machine Learning, il serait recommandé d'inclure :

1. **Features de base** :
   - Montant de la transaction
   - Heure, jour de la semaine, mois
   - Catégorie MCC
   - Type de transaction (online/physique)

2. **Features agrégées par carte** :
   - Nombre de transactions sur les dernières 24h, 7 jours, 30 jours
   - Montant total sur les dernières 24h, 7 jours, 30 jours
   - Nombre de villes différentes sur les dernières 24h, 7 jours
   - Taux d'erreur sur les dernières transactions

3. **Features agrégées par client** :
   - Comportement historique moyen (montants, catégories, heures)
   - Écart à la moyenne historique

4. **Features de risque** :
   - Score de risque composite
   - Flags de suspicion (multi-villes, vélocité élevée, etc.)

---

## 3. Quelles limites présentent ces données ?

### 3.1 Absence de labels de fraude confirmée

- **Problème** : Les données ne contiennent pas de colonne indiquant si une transaction est effectivement frauduleuse ou non (sauf peut-être dans `train_fraud_labels.json` qui n'est pas utilisé dans l'analyse principale).
- **Impact** : Impossible de mesurer la précision, le rappel et la F1-score de notre détection. On ne peut pas valider si les cartes identifiées comme suspectes sont réellement frauduleuses.
- **Solution recommandée** : Intégrer les labels de fraude pour l'entraînement et la validation d'un modèle supervisé.

### 3.2 Données incomplètes

- **Valeurs nulles** : Présence de valeurs nulles dans certaines colonnes importantes :
  - Codes MCC manquants pour certaines transactions
  - Colonne "errors" parfois vide ou nulle
  - Informations géographiques manquantes pour les transactions en ligne
- **Impact** : Peut fausser les statistiques et les analyses. Les jointures avec les codes MCC peuvent exclure certaines transactions.
- **Solution recommandée** : Implémenter une stratégie de gestion des valeurs manquantes (imputation, exclusion, ou création de catégories "unknown").

### 3.3 Seuils arbitraires

- **Problème** : Les seuils de détection sont définis manuellement (ex: > 10 transactions/jour, > 3 villes, > 5000€/jour, > 10% d'erreurs) sans validation statistique ou métier.
- **Impact** : Risque de faux positifs élevés (blocage de transactions légitimes) ou de faux négatifs (non-détection de fraudes réelles).
- **Solution recommandée** : 
  - Calibration avec des experts métier
  - Analyse statistique pour déterminer des seuils basés sur les percentiles
  - Utilisation d'un modèle ML qui apprend les seuils optimaux

### 3.4 Absence de contexte historique client

- **Problème** : Pas d'historique du comportement "normal" de chaque client pour établir une baseline.
- **Impact** : Difficile de détecter les anomalies par rapport à l'habitude individuelle. Un client avec un train de vie élevé pourrait être faussement flaggé comme suspect.
- **Solution recommandée** : 
  - Créer des profils de comportement par client basés sur l'historique
  - Utiliser des modèles de détection d'anomalies adaptatifs
  - Implémenter un système de scoring relatif au comportement historique

### 3.5 Données statiques (batch processing)

- **Problème** : L'analyse est effectuée en batch sur des données historiques, pas en temps réel.
- **Impact** : Un système de détection de fraude efficace nécessite une détection en temps réel pour bloquer les transactions suspectes avant qu'elles ne soient validées.
- **Solution recommandée** : 
  - Implémenter Spark Streaming pour le traitement en temps réel
  - Créer un pipeline de scoring en temps réel
  - Mettre en place un système d'alerte automatique

### 3.6 Limites des données géographiques

- **Problème** : 
  - Les transactions en ligne n'ont pas de localisation géographique fiable
  - Pas d'information sur la localisation réelle du client au moment de la transaction
  - Difficulté à calculer des distances réelles entre transactions
- **Impact** : L'indicateur de mobilité géographique est moins fiable pour les transactions en ligne.
- **Solution recommandée** : 
  - Utiliser l'adresse IP pour les transactions en ligne
  - Intégrer des données de géolocalisation du téléphone mobile
  - Créer des indicateurs spécifiques pour les transactions en ligne

### 3.7 Absence de données contextuelles externes

- **Problème** : Pas d'informations sur :
  - Les événements externes (soldes, événements spéciaux)
  - Les données météorologiques ou géopolitiques
  - Les tendances du marché ou de la consommation
- **Impact** : Certains pics d'activité peuvent être normaux mais être interprétés comme suspects.
- **Solution recommandée** : Enrichir les données avec des sources externes pour améliorer le contexte.

### 3.8 Qualité et cohérence des données

- **Problème** : 
  - Format des montants avec le symbole "$" nécessite un nettoyage
  - Formats de date potentiellement inconsistants
  - Codes MCC qui peuvent ne pas être standardisés
- **Impact** : Nécessite un préprocessing important et peut introduire des erreurs.
- **Solution recommandée** : 
  - Validation et normalisation des données en amont
  - Mise en place de contrôles de qualité automatisés

### 3.9 Biais potentiels dans les données

- **Problème** : 
  - Les données peuvent être biaisées vers certains types de clients ou de transactions
  - Pas de garantie que les données soient représentatives de l'ensemble de la population
- **Impact** : Les modèles entraînés sur ces données pourraient ne pas généraliser correctement.
- **Solution recommandée** : 
  - Analyse de la représentativité des données
  - Stratification pour s'assurer d'une couverture équilibrée

### 3.10 Absence de données sur les résultats d'investigation

- **Problème** : Pas d'information sur les résultats des investigations menées sur les transactions suspectes.
- **Impact** : Impossible d'apprendre des erreurs passées pour améliorer le système.
- **Solution recommandée** : Mettre en place un système de feedback pour enregistrer les résultats des investigations.

---

## Conclusion et Recommandations

### Points forts de l'analyse

1. **Couverture large** : L'analyse couvre plusieurs dimensions (temporelle, géographique, financière, comportementale).
2. **Indicateurs multiples** : Plusieurs indicateurs sont combinés pour créer un score de risque composite.
3. **Approche structurée** : L'analyse suit une méthodologie claire et progressive.

### Prochaines étapes recommandées

1. **Intégration des labels de fraude** : Utiliser `train_fraud_labels.json` pour valider et améliorer la détection.
2. **Développement d'un modèle ML** : Implémenter un modèle supervisé (Random Forest, XGBoost, ou réseau de neurones) avec les features identifiées.
3. **Mise en place d'un système temps réel** : Migrer vers Spark Streaming pour la détection en temps réel.
4. **Création de profils clients** : Développer un système de profilage comportemental pour chaque client.
5. **Calibration des seuils** : Travailler avec des experts métier pour affiner les seuils de détection.
6. **Enrichissement des données** : Intégrer des sources de données externes pour améliorer le contexte.
7. **Mise en place d'un système de feedback** : Créer une boucle de rétroaction pour apprendre des investigations passées.

---
