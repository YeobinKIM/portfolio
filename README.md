# README - Modèle de portfolio

Ce répertoire fournit un modèle de portfolio prêt à l’emploi pour les étudiant·e·x·s.

L’objectif est simple : vous permettre de créer rapidement un site web contenant un portfolio propre, structuré et personnalisable, sans connaissances avancées en programmation. Le contenu de ce portfolio devra être personnalisé et constituera votre rendu final du projet individuel.

Ce projet consiste à répondre, de manière cartographiée, à la problématique : **Quels secteurs du canton du Jura présentent la plus forte probabilité de contenir un point de collecte en fonction des caractéristiques démographiques et urbanistiques ?** en utilisant un modèle de classification supervisée, le modèle Random Forest ou Régression logistique.

La variable à expliquer est la présence (1) ou l'absence (0) d'un point de collecte dans une cellule de grille de 500 m x 500 m. Le modèle se basera sur les variables explicatives: densité de population, nombre de bâtiments et surface bâtie totale ; des données en accès libre récupérées directement sur les sites swisstopo, Statistique publique jurassienne et Canton du Jura (voir détails dans Notebook maître).

Les étapes à suivre pour la reproduction du projet dans le Notebook maître, discussion des résultats dans le rapport final.

## Structure du répertoire
```
├── content
│   ├── apropos.md
│   ├── portfolio.md
│   ├── project.ipynb
│   ├── rapport_final.md
│   └── img
│      └── ma_photo.png
```

Plus d'informations concernant l'utilisation de ce répertoire sont disponibles dans l'[étape II du projet](https://gse-unil.github.io/2026_Geoinformatique_II/project/etape2/).

