# Projet d'IA — Analyse des sentiments des avis clients

## Présentation

Projet universitaire réalisé dans le cadre de l'AP2 — Redes Neurais, à l'Université fédérale de Santa Catarina (UFSC).

L'objectif est de développer et comparer plusieurs modèles d'intelligence artificielle capables d'analyser des avis clients en portugais et de déterminer leur sentiment :

- **Négatif** : insatisfaction ou critique.
- **Neutre** : opinion mitigée ou sans sentiment marqué.
- **Positif** : satisfaction ou recommandation.

## Données utilisées

Le projet repose sur le jeu de données **B2W-Reviews01**, constitué d'avis de consommateurs brésiliens sur des produits e-commerce.

- 30 000 avis sélectionnés.
- 70 % pour l'entraînement.
- 15 % pour la validation.
- 15 % pour le test.

Un second jeu de données de 54 textes a également été créé pour tester les modèles sur des situations plus variées : autres domaines, ironie, négation, ambiguïtés et textes qui ne sont pas des avis.

## Modèles d'intelligence artificielle

Trois approches sont étudiées et comparées :

1. **Réseau de neurones artificiel (ANN)** : modèle développé et entraîné à partir de zéro, avec différentes architectures et techniques de régularisation.
2. **BERTimbau** : modèle pré-entraîné pour le portugais (`neuralmind/bert-base-portuguese-cased`), adapté à la classification par fine-tuning.
3. **Qwen2.5-1.5B-Instruct** : modèle de langage utilisé pour classifier les avis sans entraînement spécifique, selon les approches Zero-Shot et Few-Shot.

## Expérimentations et analyses

Le projet comprend notamment :

- Comparaison de différentes architectures de réseaux de neurones (ANN, CNN, GRU et LSTM).
- Étude de l'influence de la quantité de données d'entraînement.
- Gestion du déséquilibre entre les classes.
- Analyse des performances à l'aide de l'accuracy, du F1-score et des matrices de confusion.
- Étude des erreurs de classification et de la confiance des prédictions.
- Comparaison des approches Zero-Shot et Few-Shot.
- Évaluation sur des textes extérieurs au jeu de données initial.

## Application et révision humaine

Une fonction de classification a été développée pour utiliser le réseau de neurones entraîné sur de nouveaux textes.

Un seuil de confiance de 80 % permet de distinguer les prédictions acceptées automatiquement de celles nécessitant une révision humaine.

## Technologies utilisées

- Python
- PyTorch
- Keras 3
- Hugging Face Transformers 
- Scikit-learn
- Pandas / NumPy
- Matplotlib / Seaborn
- Google Colab

## Fichiers du dépôt

- `TP2 IA Louis Esteban Le Lievre Gomez.ipynb` : notebook principal contenant le code, les entraînements, les expérimentations et les résultats.
- `mundo_real.csv` : jeu de données créé pour les tests sur des textes du monde réel.

## Exécution

Le notebook est conçu pour être exécuté sur Google Colab.

Une **GPU T4** est recommandée pour les sections consacrées à BERTimbau et Qwen.

Le jeu de données B2W-Reviews01 est téléchargé directement depuis sa source dans le notebook.

## Auteur

**Louis Esteban Le Lièvre Gomez**

Université fédérale de Santa Catarina (UFSC) — 2026/2
