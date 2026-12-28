# Rapport final

## Plan d'étude
1. Contexte et objectifs
2. Méthodologie
3. Résultats
4. Conclusion
5. Données et métadonnées
6. Annexe


## 1. Contexte et objectifs

L'objectif principal de ce projet est de répondre à la question de recherche : **Quels secteurs du canton du Jura présentent la plus forte probabilité de contenir un point de collecte en fonction des caractéristiques démographiques et urbanistiques ?**

Les points de collecte jouent un rôle important dans la gestion des déchets recyclables et dans l'accessibilité des services de recyclage pour la population. Une répartition spatiale adaptée de ces infrastructures permet de limiter les distances de déplacement des usagers et de favoriser leur utilisation. Dans un territoire comme le canton du Jura, caractérisé par une répartition inégale de la population et de l'urbanisation, certains secteurs peuvent présenter des caractéristiques plus favorables à l'implantation de points de collecte que d'autres.

Répondre à cette question permet de mieux comprendre les facteurs associés à la localisation actuelle des points de collecte et d'identifier d'éventuels secteurs présentant des caractéristiques similaires. Ceci peut contribuer à la planification territoriale et à l'amélioration de l'accessibilité aux infrastructures de recyclage.

 **Hypothèse 1 :** Les secteurs présentant une forte densité de population, un nombre élevé de bâtiments et une surface bâtie importante devraient avoir une probabilité plus élevée de contenir un point de collecte.

 **Hypothèse 2 :** La présence des points de collecte ne dépendrait pas uniquement des caractéristiques démographiques et urbanistiques. D'autres facteurs (variables explicatives) pourraient également influencer leur répartition spatiale.


## 2. Méthodologie

Un modèle de classification supervisée sera utilisé pour estimer la probabilité de présence d'un point de collecte dans un secteur du canton du Jura, après comparaison des résultats des modèles Random Forest et Régression logistique. Ces types de modèle est adapté à la problématique puisque la variable à prédire est binaire (présence ou absence d'un point de collecte) et qu'ils permettent d'identifier les relations entre les caractéristiques démographiques et urbanistiques d'un secteur, ainsi que la localisation des points de collecte déjà existants.

La variable à expliquer est la présence (1) ou l'absence (0) d'un point de collecte dans une cellule de grille de 500 m x 500 m. Le modèle se basera sur les variables explicatives: densité de population, nombre de bâtiments et surface bâtie totale.

Les résultats seront cartographiés sous la forme d'une carte de probabilité représentant, pour chaque cellule de la grille, la probabilité estimée de présence d'un point de collecte. Les secteurs affichant les probabilités les plus élevées correspondront aux zones présentant des caractéristiques similaires à celles des secteurs où des points de collecte sont actuellement observés.


### 2.1. Géodonnées

| Données | Source et lien | Incertitude de mesure ou résolution |
|---|---|---|
| Limites communales du Jura (polygones) | [swisstopo – Limites administratives](https://www.geocat.ch/geonetwork/srv/fre/catalog.search#/metadata/721E8560-D7C1-4AAD-B323-805988881DBB) |  |
| Population STATPOP 2025 | [OFS - GEOSTAT](https://data.geo.admin.ch/browser/index.html#/collections/ch.bfs.statistik-bevoelkerung_haushalte/items/statistik-bevoelkerung_haushalte_2025) | Résolution de 100 × 100 m |
| Points de collecte (points) | [Canton du Jura](https://opendata.swiss/fr/dataset/lieux-de-collecte-des-dechets-urbains) |  |
| Bâtiments (polygones) | [swisstopo, swissTLM3D](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d) | Précision de 0.2 à 1.5 m |

Les limites communales de Jura servent à délimiter la zone d'étude, les données explicatives proviennent de STATPOP et de la couche des bâtiments. Les points de collecte du canton de Jura constituent la variable à expliquer.


### 2.2. Chaîne de pré-traitement

Certaines couches nécessitent une préparation au préalable avant de tourner le model builder sur QGIS. D'abord, seule la couche ayant les communes sera choisie dans `Limites administratives du Jura` et renommée sous `Communes_Jura`.

Ajouter la couche de population par cellule de grille 100 x 100 m, `statistik-bevoelkerung_haushalte_2025_2056 — statistik-bevoelkerung_haushalte_2025_ha_2056`. Puisque celle-ci est trop chargée, l'extraire par localisation en couche source qui intersecte avec `Communes_Jura`. Ceci permet d'obtenir `STATPOP_Jura`.


Il faut ensuite construire le model builder pour automatiser la création du tableau de données initiales à entrer plus tard lors de la modélisation.

4 entrées de `Couche vecteur` sous le nom `Batiments`, `Grille_Jura`, `Points_collecte` et `STATPOP_Jura` en type de géométrie `Polygone`.

#### 2.2.1. Préparation des données du bâti
La surface des bâtiments est calculée à partir de la couche `Batiments` à l'aide de l'outil `Calculatrice de champ`, avec l'expression `$area`. Un nouveau champ `Bat_area` est crée pour représenter la superficie de chaque bâtiment en m².

Les centroïdes des bâtiments sont ensuite générés avec l'outil `Centroïdes`, afin de représenter chaque bâtiment par un point et de faciliter leur dénombrement dans les cellules de la grille.

#### 2.2.2. Calcul du nombre de bâtiments et de la surface bâtie par cellule
L'outil `Joindre les attributs par localisation (résumé)` est utilisé pour calculer la surface bâtie totale dans chaque cellule de `Grille_Jura`. La somme des valeurs du champ `Bat_area` est calculée pour les bâtiments qui intersectent chaque cellule, afin d'obtenir la variable `Bat_area_sum`.

Le nombre de bâtiments par cellule est ensuite calculé avec `Compter les points dans les polygones` en utilisant les centroïdes précédemment créés. Cette opération permet d'obtenir `NUMBAT`.

Ces deux variables permettent de caractériser l'intensité du bâti dans chaque cellule de 500 x 500 m.

#### 2.2.3. Identification des cellules contenant des points de collecte
L'outil `Compter les points dans les polygones` est utilisé pour connaître le nombre de points de collecte présents dans chaque cellule de `Grille_Jura`. Le résultat est enregistré dans le champ `Grille_points`.

Une variable binaire `Presence_collecte` est ensuite créée avec l'outil `Calculatrice de champ` avec l'expression `if("Grille_points" >= 1, 1, 0)`.

Cette variable représente la variable à expliquer dans les modèles prédictifs.

#### 2.2.4. Préparation des données démographiques STATPOP
La couche `STATPOP_Jura` est utilisée pour calculer la population dans les cellules de 500 x 500 m.

L'outil `Point dans la surface` permet de transformer chaque cellule `STATPOP` en un point, en conservant le champ `BBTOT` (nombre d'habitants).

Cette transformation permet d'attribuer la population de chaque cellule de 100 m à une seule cellule de 500 m.

#### 2.2.5. Calcul de la densité de population par cellule
L'outil `Joindre les attributs par localisation (résumé)` est utilisé pour joindre tous les données démographiques dans `Grille_Jura`.

La somme du champ `BBTOT` est calculée pour les points `STATPOP` contenus dans chaque cellule de 500 m. Le résultat est enregistré dans le champ `BBTOT_sum`, correspondant au nombre d'habitants de chaque cellule.

La densité de population est ensuite calculée avec l'outil `Calculatrice de champ` avec `"BBTOT_sum" / (area($geometry) / 1000000)`.

Cette opération permet d'obtenir la variable `Densite_pop`, en habitants/km², en tenant compte de la surface réelle des cellules.

#### 2.2.6. Regroupement des variables et création de la table d'analyse
Toutes les variables calculées sont finalement regroupées à l'aide de l'outil `Joindre les attributs par valeur de champ` en utilisant les identifiants `fid` des cellules.

On a alors un tableau comportant : le nombre de bâtiments (`NUMBAT`), la surface bâtie totale (`Bat_area_sum`), la densité de population (`Densite_pop`) et la présence ou absence de points de collecte (`Presence_collecte`) pour chaque cellule de la grille.

Les jointures conservent uniquement les attributs de la première entité correspondante (relation un à un).

La couche finale `Table_Analyse` regroupe alors les variables nécessaires à la modélisation.


## 3. Résultats

### 3.1. Analyse exploratoire

<img src="https://github.com/user-attachments/assets/34b9c614-81c7-45bc-aaf6-0b00b4fdf418"
     alt="Analyse exploratoire"
     style="width: 100%; height: auto; object-fit: contain;" />

Les cartes mettent en évidence une forte corrélation positive entre la densité de population et les caractéristiques du bâti. Les valeurs les plus élevées se concentrent logiquement dans les principaux zones urbaines et de peuplement du canton : la vallée de Delémont à l'est, la région de Porrentruy/Ajoie au nord-ouest et le plateau des Franches-Montagnes au sud-ouest. À l'inverse, les espaces agricoles, forestiers et d'altitude présentent des valeurs nulles ou très faibles.

En revanche, la répartition des points de collecte (`Presence_collecte`) apparaît de manière plus hétérogène : bien que les zones équipées affichent en moyenne des densités et surfaces bâties nettement supérieures aux zones non équipées, certaines communes moins peuplées disposent davantage d'un accès aux points de collecte, tandis que des secteurs fortement peuplés en comptent proportionnellement peu (en raison notamment de la mutualisation des infrastructures urbaines ou de choix de gestion propres à chaque commune).

<img src="https://github.com/user-attachments/assets/ce2844c6-15eb-423a-b655-a278a38ed295"
     alt="Analyse exploratoire"
     style="width: 100%; height: auto; object-fit: contain;" />

Les corrélations de Spearman obtenues vont en partie, dans le sens de notre hypothèse de recherche. Je m'attendais à une corrélation plus forte entre les points de collecte et la densité de population. Mais les valeurs positives restent assez modérées, même si elles suggèrent que les secteurs présentant une plus forte concentration de population et de bâtiments tendent davantage à disposer d’un point de collecte.


### 3.2. Modélisation spatiale

Deux modèles de classification ont été comparés : la régression logistique et la forêt aléatoire. Cette dernière a été sélectionnée pour ses meilleures performances sur le jeu de test avec une exactitude de 93.8%, un F1-score de 0.489 et une sensibilité de 0.415.

<img src="https://github.com/user-attachments/assets/4e32afc6-ea5b-47f3-8a42-cc12cd9ff1dd"
     alt="Modélisation spatiale"
     style="width: 100%; height: auto; object-fit: contain;" />

La carte des prédictions montre une structure géographique plutôt bien marquée. La majorité des cellules présentent de faibles probabilités de présence en jaune pâle, dont les zones rurales et forestières. Ceci suggère que le modèle associe les faibles probabilités de présence aux secteurs peu bâtis. Les plus fortes probabilités, à l'inverse, sont représentées en bleu foncé et semblent se concentrer le long des principaux axes d'urbanisation et dans les fonds de vallée du canton (Delémont, Porrentruy/Ajoie et Franches-Montagnes).

<img src="https://github.com/user-attachments/assets/d8284ff3-cf31-4117-9998-688445112d0a"
     alt="Modélisation spatiale"
     style="width: 100%; height: auto; object-fit: contain;" />

     Résidu moyen : présences +0.35, absences -0.03

Les résultats montrent que la majorité des cellules présentent des résidus proches de zéro, tandis que des écarts plus importants apparaissent dans certaines cellules du canton.

Les résidus moyens sont ensuite calculés séparément pour les observations avec et sans points de collecte. Le résidu moyen des présences atteint +0.35, ce qui signifie que le modèle attribue en moyenne une probabilité de présence de 65 % aux cellules équipées, il tend à sous-estimer les présences réelles. En revanche, le résidu moyen des absences est seulement de −0.03, une probabilité de présence de 3% en moyenne dans les cellules non équipées.

Ces résultats suggèrent que le modèle représente mieux les absences que les présences, ce qui est cohérent avec le déséquilibre des classes observé précédemment.

Enfin, cette analyse complète les indicateurs de performance en apportant une dimension spatiale à l'évaluation du modèle. Mais les résidus étant calculés sur l'ensemble du canton, ils ne permettent pas à eux seuls d'évaluer les performances du modèle sur de nouvelles données.


### 3.3. Incertitudes

<img src="https://github.com/user-attachments/assets/31b41c7d-8b4d-48ea-8df0-fa25778283e5"
     alt="Incertitudes"
     style="width: 100%; height: auto; object-fit: contain;" />

Similairement à la probabilité prédite, les secteurs peu urbanisés présentent généralement une incertitude faible, tandis que les valeurs les plus élevées semblent se concentrer dans certaines zones périurbaines, particulièrement autour des villages et en périphérie des centres urbains. La plus grande variabilité des probabilités prédites dans ces secteurs peut s'expliquer par le fait que les caractéristiques démographiques et bâties sont plus contrastées. Cette incertitude traduit une plus grande sensibilité des prédictions aux variations de l'échantillon d'entraînement.


<img src="https://github.com/user-attachments/assets/4a43da6a-8a86-4263-8f0b-feb7ba10540a"
     alt="Incertitudes"
     style="width: 100%; height: auto; object-fit: contain;" />

L'incertitude des performances des modèles a été évaluée afin d'estimer un intervalle de confiance à 95% pour le F1-score. Celui-ci est de [0.269, 0.534] pour la régression logistique avec un F1-score de 0.415, puis de [0.361, 0.602] et 0.489 pour la forêt aléatoire.

La largeur de ces intervalles peut notamment s'expliquer par le faible nombre de présences réelles dans le jeu de test (53 sur 746). Les performances restent donc assez variables selon les observations rééchantillonnées.

Par ailleurs, même si la forêt aléatoire présente un F1-score supérieur à celui de la régression logistique, ces résultats seuls ne suffisent pas pour savoir si cette différence est statistiquement significative.

Pour conclure, la carte des probabilités prédites montre que les valeurs les plus élevées sont principalement concentrés dans certains secteurs urbanisés du canton du Jura, tandis que les espaces moins urbanisés ont généralement des probabilités faibles. La carte d'incertitude montre une faible dispersion entre les arbres dans de nombreux secteurs peu bâtis, tandis que des valeurs plus élevées se voient dans les zones périurbaines et autour de certains villages.

Enfin, la carte des résidus met en évidence deux types d'écarts : des résidus positifs (rouge), correspondant à des cellules où la présence réelle d'un point de collecte est sous-estimée et des résidus négatifs (bleu), pour lorsqu'elle est surestimée. Certains de ces écarts pourraient notamment être liés au fait que l'étude se fait par cellule d'une grille de 500 m, un point de collecte peut se situer dans la cellule voisine, par exemple.



## 4. Conclusion

La modélisation spatiale sur la grille de 500 × 500 m montre que les secteurs présentant une forte densité de population et une concentration de bâti élevée, ont tendance à avoir une probabilité plus importante d'avoir un point de collecte. Les probabilités prédites les plus élevées se concentrent principalement dans les pôles urbains du canton du Jura comme Delémont, Porrentruy et Franches-Montagnes.

Ces résultats soutiennent partiellement la première hypothèse, la densité de population, le nombre de bâtiments et la surface bâtie totale sont associés à une probabilité plus élevée de présence de points de collecte. Mais selon les performances des modèles, surtout la sensibilité modérée, il est possible de dire que ces variables ne suffisent pas à expliquer entièrement leur répartition spatiale.

La deuxième hypothèse reste alors plausible : d'autres facteurs peuvent influencer la localisation des points de collecte, mais ceci ne peut pas être confirmée par cette étude car ces facteurs n'ont pas été directement intégrés dans la modélisation. Plusieurs limites peuvent expliquer les résultats obtenus, comme le déséquilibre des données (7% de présences), l'effet d'échelle lié à la grille de 500 m et l'absence de certaines variables explicatives. L'intégration de variables telles que l'accessibilité routière, l'organisation communale et la proximité des infrastructures situées dans les cellules voisines, pourrait améliorer les prédictions et permettre de mieux comprendre les facteurs influençant l'implantation des points de collecte.



## 5. Données et métadonnées

Le projet complet avec les géodonnées, le notebook, le modèle QGIS et les fichiers nécessaires à sa reproduction, est disponible dans [Lien de téléchargement dossier](https://unils-my.sharepoint.com/:u:/r/personal/lucy_kim_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Flucy%5Fkim%5Funil%5Fch%2FDocuments%2FKIM%5FLucy%5Fprojet%2Ezip&parent=%2Fpersonal%2Flucy%5Fkim%5Funil%5Fch%2FDocuments&share=cQqoHwAoHoCkS5yixmJ1jL2PEgUDfsEuMbkT9RkrgtbcuLvzjg)


## 6. Annexe

<img src="https://github.com/user-attachments/assets/1008ce5d-b341-4e42-8a35-9c7c501b1ea8"
     alt="Annexe"
     style="width: 100%; height: auto; object-fit: contain;" />

