# Prédiction du risque de maladie cardiovasculaire

Dans ce projet, j'ai essayé de prédire si une personne a une maladie cardiovasculaire à partir d'informations assez simples : âge, taille, poids, tension, cholestérol, glycémie et quelques habitudes de vie (tabac, alcool, sport). J'ai comparé trois modèles de classification : un arbre de décision, une forêt aléatoire et un SVM.

C'est un exercice de machine learning, pas un outil médical.

## Les données

J'ai utilisé le [Cardiovascular Disease Dataset](https://www.kaggle.com/datasets/akshatshaw7/cardiovascular-disease-dataset/data) de Kaggle, qui contient environ 70 000 personnes. La variable à prédire est `cardio` (1 = malade, 0 = sain).

En regardant les statistiques descriptives, j'ai vu qu'il y avait pas mal d'erreurs de saisie : des tensions négatives, d'autres à plus de 10 000 mmHg, des tensions diastoliques plus hautes que les systoliques… J'ai donc gardé uniquement les valeurs plausibles, ce qui a retiré environ 1 400 lignes (2 % des données). J'ai aussi converti l'âge, qui était en jours, en années, et j'ai calculé l'IMC à partir de la taille et du poids.

## Comment j'ai procédé

J'ai découpé les données en trois parties : 60 % pour entraîner les modèles, 20 % pour régler leurs paramètres et 20 % que je n'ai utilisées qu'à la toute fin, pour avoir une mesure honnête de la performance.

Pour l'arbre de décision, j'ai d'abord laissé l'arbre grandir sans limite. Il obtenait 98 % de bonnes réponses sur les données d'entraînement, mais seulement 63 % sur des données nouvelles : il apprenait par cœur. J'ai ensuite testé différentes profondeurs, et une profondeur de 4 donnait les meilleurs résultats.

Pour la forêt aléatoire, j'ai fait varier la profondeur des arbres et la taille minimale des feuilles. Pour le SVM, j'ai standardisé les variables, puisque ce modèle est sensible aux écarts d'échelle, et j'ai testé plusieurs valeurs de `C`. Comme le SVM est lent sur un gros volume, je l'ai entraîné sur un échantillon de 20 000 personnes.

En plus de l'exactitude, j'ai regardé le rappel, parce que dans un contexte médical, rater un malade est plus grave qu'une fausse alerte.

## Résultats

Sur les données de test (13 722 personnes) :

| Modèle | Exactitude | Précision | Rappel | F1 | AUC |
| --- | --- | --- | --- | --- | --- |
| Arbre de décision | 0,731 | 0,733 | 0,718 | 0,725 | 0,789 |
| Forêt aléatoire | 0,737 | 0,762 | 0,683 | 0,720 | 0,803 |
| SVM | 0,731 | 0,762 | 0,665 | 0,710 | 0,789 |

J'ai retenu la forêt aléatoire, qui a la meilleure AUC (0,80). Cela dit, les trois modèles sont très proches. J'en conclus que c'est plutôt la qualité des données qui limite les résultats, et pas le choix de l'algorithme.

La tension systolique est de loin la variable la plus utile au modèle, suivie de la tension diastolique, de l'âge et du cholestérol. Le tabac et l'alcool ne servent presque à rien, ce qui m'a un peu surprise au départ. Je pense que c'est lié au fait que ces informations sont déclarées par les personnes elles-mêmes.

Le point faible du modèle, c'est qu'il passe à côté d'environ un malade sur trois. Pour un usage de dépistage, il faudrait abaisser le seuil de décision quitte à avoir plus de fausses alertes.

<p align="center">
  <img src="docs/images/importance_variables.png" width="48%" alt="Importance des variables">
  <img src="docs/images/courbes_roc.png" width="40%" alt="Courbes ROC">
</p>

<p align="center">
  <img src="docs/images/matrice_confusion.png" width="45%" alt="Matrice de confusion de la forêt aléatoire">
</p>

## Ce que j'aimerais tester ensuite

- Ajuster le seuil de décision pour détecter plus de malades
- Essayer une régression logistique et du gradient boosting (XGBoost)
- Utiliser une validation croisée

## Lancer le projet

```bash
pip install -r requirements.txt
```

Téléchargez le fichier `health_data.csv` sur Kaggle, placez-le dans un dossier `data/`, puis ouvrez le notebook `Prediction_maladies_cardiovasculaires.ipynb`.

Outils : Python, pandas, matplotlib, seaborn, scikit-learn.

---

Chahidath BOUKARI
