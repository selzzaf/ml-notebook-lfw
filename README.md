# README — Random Forest sur LFW pairs

## Auteurs
Travail de groupe réalisé par : **Salma Afroukh, Asmae Azzouzi et Hiba Nasri**

## Objectif du projet
Ce projet pédagogique vise à appliquer un algorithme de classification Random Forest sur le jeu de données LFW pairs (visages), en suivant une démarche adaptée aux débutants en Machine Learning. Le notebook détaille chaque étape :
- Exploration rapide des données
- Prétraitement (nettoyage, normalisation)
- Séparation train/validation/test
- Modèle baseline
- Entraînement Random Forest
- Recherche d’hyperparamètres
- Évaluation (accuracy, F1, matrice de confusion, ROC)
- Interprétation et discussion des limites

## Organisation du dépôt
- `RandomForest_LFW_pairs.ipynb` : Notebook principal, toutes les étapes sont commentées et illustrées.
- `README.md` : Ce fichier, pour comprendre le contexte, les auteurs, l’exécution et les références.


## Instructions d’exécution
1. **Prérequis** :
   - Python 3.7 ou supérieur (évitez Python 3.12 si possible pour compatibilité maximale)
   - Bibliothèques : numpy, pandas, matplotlib, seaborn, scikit-learn
2. **Installation des dépendances** :
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```
3. **Lancer le notebook** :
   - Ouvrir `RandomForest_LFW_pairs.ipynb` dans Jupyter Notebook, JupyterLab ou VS Code.
   - Exécuter chaque cellule dans l’ordre pour suivre le workflow pédagogique.
   - **Si le jeu de données LFW n'est pas téléchargeable, le notebook simule automatiquement des données réalistes pour permettre l'exécution complète du pipeline.**
   - **La recherche d’hyperparamètres (GridSearchCV) utilise une grille réduite et n_jobs=1 pour éviter les erreurs de mémoire.**
   - Si vous rencontrez des problèmes de mémoire, réduisez encore la taille de la grille ou le nombre de folds (cv).



## Jeu de données
- **LFW pairs** : téléchargé automatiquement via `sklearn.datasets.fetch_lfw_pairs` (si possible).
- Si le téléchargement échoue, des données simulées sont générées automatiquement pour garantir la reproductibilité et la pédagogie du notebook.
- Description : paires d’images de visages, annotées selon qu’il s’agit de la même personne ou non.
- Plus d’infos : [LFW website](http://vis-www.cs.umass.edu/lfw/)

## Structure du notebook
Chaque section du notebook est précédée d’un titre explicite et d’un commentaire pédagogique. Les choix de méthodes, d’hyperparamètres et de métriques sont expliqués pour faciliter la compréhension.

## Résultats attendus
- Comparaison entre un modèle baseline et un Random Forest optimisé
- Visualisation des performances (matrice de confusion, courbe ROC)
- Discussion sur les limites et pistes d’amélioration

## Références
- [Scikit-learn documentation](https://scikit-learn.org/stable/)
- [LFW pairs dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_lfw_pairs.html)
- [Random Forests](https://scikit-learn.org/stable/modules/ensemble.html#random-forests)

## Conseils pour aller plus loin
- Tester d’autres modèles (SVM, réseaux de neurones, CNN)
- Utiliser d’autres jeux de données (LFW people, digits, etc.)
- Expérimenter avec l’extraction de features (PCA, LDA)
- Approfondir la recherche d’hyperparamètres

---

*Projet réalisé dans le cadre d’un apprentissage collaboratif en Machine Learning.*