# Tableau de bord Power BI – Suivi des performances commerciales

## Description du projet
Ce projet a pour objectif le **suivi et l’analyse des performances commerciales** à partir des données de ventes de produits électroniques.

Il couvre l’ensemble du cycle BI, depuis la **collecte et la préparation des données avec Power Query**, la **modélisation des données**, jusqu’au **développement d’indicateurs clés de performance (KPI)** et la **conception de tableaux de bord Power BI interactifs et dynamiques**.

Les tableaux de bord permettent de suivre les ventes, les volumes, les commandes et les annulations, tout en facilitant l’analyse par période, région et statut de commande afin d’aider à la prise de décision.

---

## 🎯 Objectifs
- Analyser les performances commerciales globales
- Suivre l’évolution du chiffre d’affaires et des volumes de ventes
- Identifier les tendances et les variations mensuelles
- Analyser les commandes annulées et leur impact
- Fournir une aide à la décision via des visualisations claires et interactives

---

## Modèle de données
Le modèle repose sur une **architecture en étoile**, avec une table de faits centrale et plusieurs tables de dimensions.

### Table de faits
**Ventes**
- Id commande  
- Date commande  
- Id client  
- Id produit  
- Id région  
- Prix unitaire  
- Quantité  
- Prix total  
- Statut commande  

---

### Tables de dimensions

**Clients**
- Id client  
- Nom client  

**Produits**
- Id produit  
- Nom produit  
- Catégorie produit  

**Régions**
- Id région  
- Nom région  

Ces tables sont reliées à la table **Ventes** via des relations de type **1-N**, permettant une analyse multi-dimensionnelle.

---

## Indicateurs clés de performance (KPI)

### 🔹 Suivi des ventes
- **Chiffre d’affaires total**
- **Nombre de commandes**
- **Quantité vendue**
- **Montant moyen par commande**
- Évolution mensuelle du chiffre d’affaires et des volumes

### 🔹 Suivi des commandes annulées
- **Nombre total de commandes annulées**
- **Montant des commandes annulées**
- **Pourcentage de commandes annulées**
- Évolution mensuelle des annulations

---

## Tableaux de bord Power BI

### Suivi des ventes
- KPI globaux (CA, commandes, quantités, panier moyen)
- Graphiques d’évolution des ventes et volumes
- Filtres dynamiques : période, région, statut de commande

### Ventes annulées
- Analyse des commandes annulées
- Impact financier des annulations
- Suivi du taux d’annulation dans le temps

---

## Technologies utilisées
- **Power BI** : visualisation, reporting et interactivité
- **Power Query** : collecte, nettoyage et transformation des données provenant d'un fichier **Excel**
- **DAX** : création des mesures et KPI
- **Modélisation dimensionnelle** : relations et optimisation du modèle

---

## Auteur
**Awa Fall**  
Étudiante en Master 2 MIAGE Data & BI
