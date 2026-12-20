# Rapport final

### Analyse exploratoire
<img src="https://github.com/user-attachments/assets/308586b4-de15-448f-b038-8a355813cbc2"
     alt="Analyse exploratoire"
     style="width: 100%; height: auto; object-fit: contain;" />

Présence des points de collecte (Presence_collecte) : Permet d'identifier les unités spatiales dans lesquelles au moins un point de collecte est présent et d'observer leur répartition sur le territoire.

Densité de population (Densite_pop) : permet de localiser les zones les plus peuplées et d'examiner si elles correspondent aux secteurs présentant des points de collecte.

Nombre de bâtiments (NUMBAT) : Permet de représenter la concentration des constructions et de vérifier visuellement si les zones davantage bâties sont également celles où les points de collecte sont présents.

Surface totale des bâtiments (Bat_area_sum) : Permet de compléter l'analyse du nombre de bâtiments en tenant compte de leur surface cumulée.

Les cartes mettent en évidence une forte corrélation positive entre la densité de population (Densite_pop) et les caractéristiques du bâti (NUMBAT et Bat_area_sum). Les valeurs les plus élevées se concentrent logiquement dans les principaux zones urbaines et de peuplement du canton : la vallée de Delémont à l'est, la région de Porrentruy / Ajoie au nord-ouest et le plateau des Franches-Montagnes au sud-ouest. À l'inverse, les espaces agricoles, forestiers et d'altitude présentent des valeurs nulles ou très faibles.

En revanche, la répartition des points de collecte (Presence_collecte) apparaît de manière plus hétérogène : bien que les zones équipées affichent en moyenne des densités et surfaces bâties nettement supérieures aux zones non équipées, certaines communes moins peuplées disposent davantage d'un accès aux points de collecte, tandis que des secteurs fortement peuplés en comptent proportionnellement peu (en raison notamment de la mutualisation des infrastructures urbaines ou de choix de gestion propres à chaque commune).

<br>

<img src="https://github.com/user-attachments/assets/c4c0acaa-56cf-444d-8635-bd1b8fb8f361"
     alt="Analyse exploratoire"
     style="width: 100%; height: auto; object-fit: contain;" />

Les cartes et les boxplots montrent une forte asymétrie des variables explicatives. En effet, la majorité des cellules de la grille du canton du Jura correspondent à des espaces forestiers ou agricoles non bâtis. Mais les cellules ayant au moins un point de collecte présentent des médianes plus élevées pour la densité de population et le bâti, concentrées dans les fonds de vallées et agglomérations. Les corrélations de Spearman confirment une colinéarité positive importante entre NUMBAT, Bat_area_sum et Densite_pop, ainsi qu'une association positive modérée avec la présence de points de collecte.

<br>

### Modélisation
<img src="https://github.com/user-attachments/assets/5666e854-bb94-4045-b48e-03f5a961322f"
     alt="Analyse exploratoire"
     style="width: 100%; height: auto; object-fit: contain;" />

Sur les 746 cellules du jeu de test, 693 sont des absences réelles mais il n'y a que 53 qui sont des présences réelles. L'exactitude de 93.6 % pour la Régression logistique ou 93.8 % pour la Forêt aléatoire est donc très légèrement au-dessus du seuil qu'un modèle naïf prédirait, qui donnerait une exactitude de 693/746 = 92.9 %. Or les exactitudes montrent tout de même une bonne détection des absences (681 et 678 vrais négatifs).

Pour la précision (58.6 % pour LR / 59.5 % pour RF), quand le modèle prédit une présence, il a raison environ dans un peu plus de la moitié des cas. Selon les données de base, il est possible de voir que les faux positifs (12 et 15 cellules) sont des endroits très peuplées et bâties qui ressemblent à des zones équipées, mais où aucun point de collecte est présent (ou le point est juste dans la cellule voisine). Ce serait donc les endroits qui constitueraient des emplacements potentiels pour l’implantation de nouveaux points de collecte, sous réserve d’une vérification de leur desserte actuelle et des besoins locaux.

Pour la sensibilité (32.1 % pour LR / 41.5 % pour RF), sur les 53 présences réelles du jeu de test, la régression logistique en détecte environ un tiers, tandis que la forêt aléatoire en identifie un peu plus de 40 %. Les modèles manquent respectivement 36 et 31 présences réelles (faux négatifs).

Pour le F1-score (41.5 % pour LR / 48.9 % pour RF), la forêt aléatoire obtient un meilleur résultat car elle retrouve un peu plus de points existants (22 contre 17), mais avec quelques fausses détections supplémentaires (15 contre 12).

Bien que l'exactitude globale atteint 93.6 % pour la régression logistique et 93.8 % pour la forêt aléatoire, cette valeur est fortement influencée par le déséquilibre des classes. La classe Présence montre que la forêt aléatoire offre une meilleure précision, sensibilité et F1-score que la régression logistique, en détectant davantage de points réels.

Toutefois, ces performances restent modérées, ce qui peut s'expliquer par le fait que la densité de population, le nombre de bâtiments et la surface bâtie ne suffisent pas à eux seuls à prédire l'implantation exacte d'un point de collecte, qui dépend aussi de facteurs communaux, routiers et de répartition avec les cellules voisines.

<br>

### Analyse des résidus
<img src="https://github.com/user-attachments/assets/f9be282d-1ab0-4196-8fb9-a9b66d6c3582"
     alt="Analyse exploratoire"
     style="width: 100%; height: auto; object-fit: contain;" />

Le fond gris montre que la grande majorité du canton a un résidu proche de zéro (absences bien prédites ou présences bien détectées en bleu/gris). Les résidus positifs sont représentés en rouge, ce sont les points de collecte sous-estimés ou manqués (FN). On en voit plusieurs, isolés en milieu rural ou le long des axes secondaires souvent correspondant à des points situés dans des zones touristiques/campings ou des axes routiers où la densité de population locale reste faible. Les résidus négatifs sont en bleu, donc les fausses alertes (FP), concentrées juste à côté des cellules rouges au sein des agglomérations (Delémont, Porrentruy). Cela illustre l'effet de la grille (500 m × 500 m), le modèle prédit une forte probabilité sur plusieurs cellules voisines d'un même quartier, alors que la commune n'a posé qu'un seul point de collecte dans l'une d'entre elles.

<br>

### Prédictions
<img src="https://github.com/user-attachments/assets/a080b35d-611f-4627-bfc5-4222a581aba1"
     alt="Analyse exploratoire"
     style="width: 100%; height: auto; object-fit: contain;" />

La carte montre une structure géographique nette. Les fortes probabilités en bleu foncé sont présentes le long des principaux axes d'urbanisation et les fonds de vallées du canton (Delémont, Porrentruy/Ajoie et Franches-Montagnes). Puis les zones rurales et forestières ressortent en jaune très pâle, ce qui confirme que le modèle identifie sans ambiguïté l'absence de points de collecte hors des zones bâties.

<br>

### Incertitudes
<img src="https://github.com/user-attachments/assets/856f01d1-ff76-47d8-b662-3fd2eccebb73"
     alt="Analyse exploratoire"
     style="width: 100%; height: auto; object-fit: contain;" />

Les zones rurales vides ont une incertitude quasi nulle mais celle-ci se concentre dans les zones périurbaines, soit les villages de taille moyenne et les bordures des centres urbains. Dans ces endroits de densité intermédiaire, certains arbres de la forêt prédisent une présence et d'autres non, ce qui traduit l'incertitude réelle de l'implantation d'un point de collecte.


<img src="https://github.com/user-attachments/assets/b2a8c02e-8106-4905-970b-beaf387f0551"
     alt="Analyse exploratoire"
     style="width: 100%; height: auto; object-fit: contain;" />

L'incertitude globale sur la performance des modèles a été évaluée par rééchantillonnage bootstrap afin d'estimer un intervalle de confiance à 95 % pour le F1-score [0,247 ; 0,522], la régression logistique [0,282 ; 0,545] et la forêt aléatoire. La largeur de ces intervalles s'explique par le faible nombre de présences réelles dans l'échantillon de test (53 cellules sur 746).

Par ailleurs, les intervalles se recouvrent fortement, indiquant que le léger avantage de la forêt aléatoire sur le F1-score n'est pas statistiquement significatif.

La carte des probabilités prédites reproduit fidèlement la structure urbaine du canton du Jura, concentrant les fortes probabilités dans les vallées et zones de forte population tandis que les espaces forestiers et agricoles restent proches de zéro. La carte d'incertitude montre que le modèle est très confiant dans les zones non bâties mais présente une dispersion élevée entre les arbres dans les tissus périurbains et les villages de densité intermédiaire. Enfin, la carte des résidus met en évidence deux phénomènes géographiques: des résidus positifs (rouge) dispersés en milieu rural, correspondant à des points de collecte peu denses (sites isolés ou routiers) et des résidus négatifs (bleu) souvent adjacents aux cellules équipées dans les centres urbains, traduisant un effet d'échelle de la grille de 500 m (une cellule voisine dense étant prédite comme équipée alors que le point se situe dans la cellule d'à côté).

<br>

### Conclusion
La modélisation spatiale à l'échelle d'une grille de 500 m × 500 m (3 726 cellules) montre que la répartition spatiale des points de collecte suit globalement la répartition de densité de population (Densite_pop) et l'intensité du bâti (NUMBAT, Bat_area_sum). Les secteurs présentant la probabilité la plus élevée (p > 0.6) se concentrent principalement dans les pôles urbains et fonds de vallées du canton, en particulier au Delémont à l'est, l'agglomération de Porrentruy et la plaine d'Ajoie au nord-ouest, ainsi que les principaux centres des Franches-Montagnes au sud-ouest. À l'inverse, les espaces agricoles, forestiers et zones en altitude où il y a peu de surfaces bâties, affichent une probabilité quasi nulle et une très faible incertitude.

Pour les modèles utilisés, l'exactitude globale élevée sur le jeu de test (93.6 % pour la régression logistique et 93.2 % pour la forêt aléatoire) suggère surtout leur capacité à identifier correctement les zones sans point de collecte dans un jeu de données fortement déséquilibré (environ 93 % d'absences contre 7 % de présence). La forêt aléatoire a été retenue comme modèle final car elle montrait un meilleur compromis entre la précision et la sensibilité (F1-score de 0.427 contre 0.400 et sensibilité de 0.358).

Pour finir, il existe tout de même des limites :

Il y a un effet d'échelle et de voisinage. C'est-à-dire que l'analyse cellule par cellule ne prend pas en compte le fait qu'un point de collecte peut également désservir les cellules adjacentes. L'ajout de variables de voisinage (densité dans un rayon de 500 m à 1 km) améliorerait le modèle.

D'autres variables explicatives qui n'ont pas été prises en compte ici, peuvent aussi améliorer la performance du modèle puisque l'implantation réelle dépend également de critères d'accessibilité routière (distance aux routes principales, parkings), de l'affectation du sol (zones industrielles, commerciales ou touristiques) et des choix d'organisation propres à chaque commune.

Comme seulement 7 % des cellules contiennent un point de collecte, les modèles attribuent souvent des probabilités inférieures au seuil par défaut de 0.5, ce qui peut expliquer la sensibilité modérée. Pour améliorer ces résultats, on pourrait abaisser le seuil de décision à l'aide du jeu de validation, ou ajouter des variables tenant compte du voisinage (par exemple la population dans un rayon de 1 km autour de chaque cellule de la grille).
