# Accessibilité spatiale aux transports publics dans le canton du Jura

**Hugo Gafner — Géoinformatique, projet individuel — 27 décembre 2026**

**[Télécharger le projet complet (ZIP sur OneDrive)](https://unils-my.sharepoint.com/:u:/r/personal/hugo_gafner_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fhugo%5Fgafner%5Funil%5Fch%2FDocuments%2FGEO%5F3e%5Fbachelor%2Fgeoinfo%2Fgafner%5Fhugo%5Fprojet%2Ezip&parent=%2Fpersonal%2Fhugo%5Fgafner%5Funil%5Fch%2FDocuments%2FGEO%5F3e%5Fbachelor%2Fgeoinfo&share=cQrLCvOd%5F5dITaOsAukLQOejEgUDHlLDGKz%2DObXRk6YU3m0Vew)**

## 1. Contexte et objectifs

Dans un canton où les communes diffèrent par leur densité de population, leur relief et leur proximité des centres régionaux, l'accès aux transports publics constitue un enjeu territorial. Ce projet examine la proximité spatiale des arrêts de bus et des gares pour les 51 communes jurassiennes délimitées en 2026. La question est la suivante : **dans quelle mesure la densité de population, l'altitude moyenne et la distance aux centres régionaux expliquent-elles les disparités d'accessibilité spatiale aux transports publics ?**

Trois hypothèses sont confrontées aux résultats : une densité élevée est associée à de plus courtes distances (H1) ; une altitude élevée à de plus longues distances (H2) ; l'éloignement de Delémont ou de Porrentruy à de plus longues distances (H3). La comparaison porte sur deux modes de transport, afin de distinguer proximité du réseau de bus et proximité ferroviaire. L'indicateur retenu mesure une distance géométrique et non une durée de déplacement ou une offre de service.

## 2. Méthodologie

Quatre sources alimentent l'analyse en MN95 (EPSG:2056). Les limites communales et les arrêts de transports publics sont des données vectorielles ; le MNT est un raster ; la population est un tableau communal. Les centres régionaux correspondent aux centroïdes de Delémont et Porrentruy.

| Donnée | Fournisseur et téléchargement public | Précision / résolution |
|---|---|---|
| [swissBOUNDARIES3D](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d), janvier 2026 | swisstopo | ±0,5 m en position et élévation |
| [swissTLM3D](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d), février 2026 | swisstopo | 0,2–1,5 m pour les objets bien définis ; précision spécifique aux arrêts non documentée |
| [STATPOP 2025](https://www.pxweb.bfs.admin.ch/pxweb/fr/px-x-0102010000_100/px-x-0102010000_100.px/) | OFS | personnes, par commune ; incertitude de comptage non fournie |
| [swissALTIRegio](https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissaltiregio) | swisstopo | maille 10 m ; précision verticale 1,5 m (1 σ) |

Les opérations sont automatisées dans le notebook maître (schéma en annexe). Après sélection des communes du Jura et séparation des arrêts par type, les centroïdes et les surfaces communales sont calculés. La population OFS 2025 est jointe par identifiant communal ; le code de Moutier (700 en 2025, 6831 dans les limites 2026) est rapproché explicitement. La densité est exprimée en habitants/km². La moyenne des altitudes des pixels valides dont le centre appartient au polygone fournit l'altitude communale. Des distances euclidiennes au point le plus proche sont calculées pour les bus, les gares et les deux centres régionaux. Les arrêts ne sont pas limités au Jura afin de réduire les effets de bord cantonaux.

Deux régressions linéaires multiples sont ajustées par moindres carrés. Les trois variables explicatives sont exprimées par 100 hab./km², 100 m d'altitude et 1 km de distance au centre. Une séparation aléatoire fixe (graine 42) réserve 40 communes à l'entraînement et 11 au test indépendant. Les modèles sont comparés à une référence prédisant la moyenne de l'entraînement. Les intervalles de prédiction à 95 % intègrent l'incertitude des coefficients et la variabilité individuelle, mieux adaptée à la cartographie des valeurs communales qu'un intervalle de confiance de la moyenne.

## 3. Résultats et discussion

En moyenne, les centroïdes se situent à 667 m d'un arrêt de bus et à 3 386 m d'une gare. La distance observée au bus varie de 38 à 1 746 m et celle à la gare de 352 à 10 778 m. La carte des gares montre notamment des distances élevées à l'ouest de l'Ajoie, tandis que les distances aux bus présentent une répartition plus contrastée.

| Métrique sur le test | Bus | Train |
|---|---:|---:|
| R² | −0,110 | 0,100 |
| RMSE | 554 m | 2 390 m |
| MAE | 505 m | 1 663 m |
| RMSE référence | 532 m | 2 577 m |
| Largeur moyenne IP à 95 % | 1 730 m | 10 178 m |

Le modèle bus généralise moins bien que la référence ; le modèle train améliore légèrement cette dernière, mais conserve une faible capacité explicative. Les signes des coefficients de densité (−71 m et −1 131 m par 100 hab./km²) et d'altitude (+60 m et +177 m par 100 m) sont compatibles avec H1 et H2. En revanche, la distance au centre présente un coefficient négatif (−11 m et −182 m par km) dans les deux modèles, contrairement à H3. Ces associations conditionnelles ne permettent pas de démontrer un effet causal ni une significativité statistique.

![Figure 1. Distances observées, prédites, résidus et largeur des intervalles de prédiction pour les bus.](img/carte_finale_bus.png)

![Figure 2. Distances observées, prédites, résidus et largeur des intervalles de prédiction pour les gares.](img/carte_finale_train.png)

Les résidus (observé − prédit) indiquent une sous-estimation de la distance au bus à Haute-Sorne (+1 100 m) et de la distance à la gare à Grandfontaine (+7 415 m). Les écarts négatifs de Courchavon (−3 712 m, train) illustrent le problème inverse. Ces écarts sont calculés sur l'ensemble des communes ; les contours noirs distinguent le test. La configuration du réseau ferroviaire pourrait donc contribuer aux erreurs.

### Incertitudes

- **Mesure :** les précisions nominales des sources sont indiquées dans le tableau ; la demi-diagonale d'un pixel de 10 m est de 7,1 m (incertitude de représentation horizontale de la maille, pas une erreur altimétrique). La population n'est pas une mesure spatiale ponctuelle. La localisation des habitants au sein des communes n'est pas connue. En remplaçant le centroïde par un point intérieur au polygone (test de sensibilité, pas une localisation résidentielle), les distances changent en valeur absolue de 152 m en médiane pour le bus et 110 m pour le train ; les maxima atteignent 1 147 m et 1 401 m.
- **Estimation :** les IP à 95 % contiennent 10 des 11 observations test pour chacun des modèles ; leur largeur moyenne reste élevée. Une prédiction train négative à Delémont (−889 m) est physiquement impossible : c'est une limite du modèle linéaire, non corrigée après évaluation.
- **Visualisation :** les classes de distance observée et prédite ont une largeur de 300 m pour les bus et 2 000 m pour les trains. Une lecture au milieu de classe induit une perte maximale de précision de ±150 m et ±1 000 m, respectivement. Les valeurs continues restent disponibles dans la table.

Les résultats suggèrent que les trois facteurs ne suffisent pas à expliquer correctement la proximité des transports publics. Après analyse, H3 gagnerait à être reformulée pour une étude ultérieure : la distance aux centres régionaux n'a pas nécessairement une relation monotone avec la proximité des arrêts. Une approche fondée sur les lieux de résidence, les réseaux routiers et la fréquence des dessertes pourrait améliorer la représentation de l'accessibilité. La petite taille du test et l'autocorrélation spatiale potentielle limitent également la portée des modèles et de leurs intervalles.

## 4. Données et métadonnées

Le GeoPackage comprend les groupes source, temp, input et results dans QGIS. Les données, les métadonnées de couches, le tableau d'analyse, les résultats et le notebook maître sont documentés dans le dossier téléchargeable. Les noms de champs et les unités sont indiqués dans le notebook ; les sources et les conditions d'utilisation sont précisées dans le [README du projet](https://github.com/gafnhug/portfolio/blob/main/content/other/README_jura.md) et le fichier de métadonnées. Les chemins sont relatifs et un fichier d'environnement fixe les versions scientifiques. Ces éléments favorisent la recherche, l'accès, l'interopérabilité et la réutilisation des données (FAIR).

**[Télécharger le projet complet (.zip)](https://unils-my.sharepoint.com/:u:/r/personal/hugo_gafner_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fhugo%5Fgafner%5Funil%5Fch%2FDocuments%2FGEO%5F3e%5Fbachelor%2Fgeoinfo%2Fgafner%5Fhugo%5Fprojet%2Ezip&parent=%2Fpersonal%2Fhugo%5Fgafner%5Funil%5Fch%2FDocuments%2FGEO%5F3e%5Fbachelor%2Fgeoinfo&share=cQrLCvOd%5F5dITaOsAukLQOejEgUDHlLDGKz%2DObXRk6YU3m0Vew)**

[Consulter le notebook maître](./mon_projet.ipynb) — [Métadonnées (CSV)](https://github.com/gafnhug/portfolio/blob/main/content/other/metadonnees_jura.csv)

## Annexe — Chaîne de géotraitements

![Figure 3. Chaîne automatisée de pré-traitements et de modélisation.](img/schema_geotraitements.png)

*Sources : ©swisstopo, OFS STATPOP 2025. Conditions d'utilisation et attribution détaillée du modèle altimétrique dans le README.*
