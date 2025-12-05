# 🧩 Projet : Outil de visualisation de signaux issus d’une ontologie

## 🔎 Contexte
Dans un environnement industriel, le personnel opérationnel avait besoin d’un moyen simple et rapide pour consulter différents signaux enregistrés dans une base de connaissances sémantique (ontologie). L’accès aux données était auparavant complexe, dispersé sur plusieurs outils, et nécessitait des manipulations techniques, ce qui ralentissait les interventions sur le terrain.

> ⚠️ Remarque importante :  
> Ce projet a été développé en environnement professionnel.  
> En raison de contraintes de confidentialité et du RGPD, aucun code source, jeu de données ou détail d’architecture interne n’est publié.  
> Cette fiche présente uniquement les aspects fonctionnels, méthodologiques et les compétences mises en œuvre.

---

## 🎯 Objectifs du projet
- Proposer une interface unifiée pour accéder à des signaux hétérogènes issus d’une ontologie.  
- Permettre la recherche de signaux via plusieurs critères :
  - nom du signal  
  - numéro ou identifiant  
  - date ou plage temporelle  
- Offrir un réglage dynamique de la granularité temporelle (heure, minute, seconde).  
- Simplifier l'accès aux données pour les équipes terrain et réduire leur dépendance aux équipes techniques.  
- Fluidifier la consultation et l’analyse de signaux pour les diagnostics opérationnels.

---

## 🧩 Mes contributions

### 🔧 Conception & Architecture
- Conception d’une interface modulaire en Python dédiée à l’exploration dynamique de données.  
- Définition de l’interaction entre l’interface utilisateur, la couche sémantique et les services internes d’accès aux données.  
- Élaboration d’un flux ergonomique adapté aux contraintes terrain.

### 💻 Développement
- Développement complet de l’outil interactif en Python.  
- Création de widgets personnalisés facilitant :  
  - la recherche multi-critères,  
  - la sélection de la maille temporelle,  
  - l’affichage dynamique des signaux.  
- Implémentation d’une logique de visualisation fluide permettant de naviguer rapidement entre différentes échelles temporelles.  
- Intégration avec les API internes et le moteur de requêtes sémantiques (type SPARQL).

### 🎨 Expérience Utilisateur (UX)
- Conception d’une interface claire et intuitive, adaptée à des utilisateurs non techniques.  
- Réduction du nombre de manipulations nécessaires pour accéder aux informations clés.  
- Itérations régulières basées sur les retours de spécialistes métier.

### ⚙️ Performance & Fiabilité
- Optimisation du rendu pour les séries temporelles volumineuses.  
- Mise en place de contrôles et validations pour éviter les requêtes erronées.  
- Amélioration de la robustesse pour garantir une utilisation fluide en contexte opérationnel.

---

## 📈 Résultats & Impact
- Accès aux signaux **simplifié et jusqu’à 3× plus rapide**.  
- Réduction des erreurs de recherche grâce à une interface guidée.  
- Autonomisation des utilisateurs non techniques.  
- Amélioration de la rapidité de diagnostic et de prise de décision.  
- Standardisation et fiabilisation du processus de consultation des signaux.

---

## 🛠️ Technologies
- **Python**  
- Widgets interactifs (ipywidgets, Tkinter, PyQt)  
- Visualisation de données : matplotlib, plotly  
- Interfaces avec moteur d’ontologie / requêtes sémantiques (SPARQL)  
- Traitement de séries temporelles (pandas, resampling)

---

## 📘 Ce que vous ne trouverez pas dans ce dépôt
Pour des raisons de confidentialité :
- aucun code propriétaire  
- aucune donnée interne ou sensible  
- aucun schéma d’architecture réel  
- aucune mention de client ou d’entreprise  

Ce dépôt sert uniquement de **cas d’usage** illustrant mes compétences en :
- analyse de besoins métier,  
- conception d’outils d’exploration de données,  
- développement d’interfaces utilisateur,  
- manipulation et visualisation de séries temporelles,  
- création de logiciels robustes adaptés au terrain.

---
# 🧩 Project: Ontology-Based Signal Visualization Tool

## 🔎 Context
In an industrial environment, field operators needed a simple and efficient way to access various signals stored in a semantic knowledge base (ontology).  
Previously, data access was complex, spread across multiple tools, and required technical manipulation, slowing down operational decision-making.

> ⚠️ Important Note:  
> This project was developed in a professional environment.  
> Due to confidentiality and GDPR constraints, no source code, datasets, or internal architecture details are provided.  
> This case study focuses on methodology, functional design, and demonstrated skills.

---

## 🎯 Project Objectives
- Provide a unified interface for accessing heterogeneous signals from an ontology.  
- Enable multi-criteria search, including:
  - signal name  
  - signal number  
  - identifier  
  - date or time range  
- Allow dynamic adjustment of temporal granularity (hour, minute, second).  
- Simplify data access for non-technical field personnel.  
- Reduce reliance on technical teams and increase workflow efficiency.

---

## 🧩 My Contributions

### 🔧 Design & Architecture
- Designed a modular Python-based interface for dynamic signal exploration.  
- Defined interaction logic between the user interface, semantic data layer, and internal data services.  
- Built an ergonomic workflow aligned with real operational needs.

### 💻 Development
- Full implementation of the interactive tool in Python.  
- Developed custom widgets enabling:
  - multi-criteria search,  
  - temporal granularity selection,  
  - dynamic signal visualization.  
- Implemented visual rendering logic to support smooth navigation across different time scales.  
- Integrated the interface with internal APIs and the semantic query engine (e.g., SPARQL).

### 🎨 User Experience (UX)
- Designed an intuitive UI suitable for non-technical users.  
- Reduced the number of steps required to reach relevant information.  
- Performed multiple iterations based on expert feedback from field specialists.

### ⚙️ Performance & Reliability
- Optimized visualization performance for large time-series datasets.  
- Added validation mechanisms to prevent invalid or ambiguous queries.  
- Improved robustness to ensure smooth use in real operational contexts.

---

## 📈 Results & Impact
- Signal access became **up to 3× faster**.  
- Significant reduction in search errors thanks to a guided interface.  
- Increased autonomy for non-technical field operators.  
- Faster diagnostic and decision-making processes.  
- Standardized and more reliable data consultation workflow.

---

## 🛠️ Technologies
- **Python**  
- Interactive widgets (ipywidgets, Tkinter, PyQt)  
- Data visualization tools: matplotlib, plotly  
- Ontology query integration (SPARQL)  
- Time-series processing (pandas, resampling)

---

## 📘 What You Will NOT Find in This Repository
Due to confidentiality restrictions:
- no proprietary code  
- no internal or sensitive datasets  
- no real architecture diagrams  
- no company or client names  

This repository serves as a **case study** demonstrating my ability to:
- analyze business and operational needs,  
- design data exploration tools,  
- build user-friendly interfaces,  
- handle and visualize time-series data,  
- deliver robust software adapted to field requirements.  
