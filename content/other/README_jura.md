# Accessibilité spatiale aux transports publics dans le Jura
**Hugo Gafner — Géoinformatique, étape III**

## Objectif
Mesurer les distances à l'arrêt de bus et à la gare les plus proches depuis les centroïdes des 51 communes jurassiennes (limites 2026), puis analyser leurs relations avec la densité de population (STATPOP 2025), l'altitude moyenne et la distance à Delémont ou Porrentruy.

## Dossier
- `Projet_Jura.qgz` : projet QGIS, groupes source, temp, input et results.
- `projet_jura.gpkg` : GeoPackage avec les sources et les sorties.
- `altitudes_jura.tif` : raster découpé à 10 m (compression sans perte).
- `px-x-0102010000_100_20261108-165529.xlsx` : fichier OFS original.
- `notebook_maitre.ipynb` : toutes les étapes de l'analyse, code et résultats.
- `figures/` : cartes et graphiques issus du notebook.
- `tableau_analyse.csv` et `metriques.csv` : exports complémentaires.
- `environment.yml` : versions de l'environnement scientifique.

## Reproduction
1. Décompresser le ZIP dans un dossier local accessible en écriture et conserver tous les fichiers au même niveau.
2. Ouvrir `Projet_Jura.qgz` avec QGIS pour consulter les couches. Fermer le projet avant de régénérer le GeoPackage pour éviter un verrouillage.
3. Avec Conda/Miniforge installé, ouvrir le terminal dans le dossier et exécuter :
   ```bash
   conda env create -f environment.yml
   conda activate geoinfo-jura
   jupyter lab
   ```
4. Ouvrir `notebook_maitre.ipynb` et sélectionner le noyau Python de cet environnement. Choisir **Restart Kernel and Run All Cells**.
5. Les couches temporaires, input et results, les images et les CSV sont recréés automatiquement ; les couches sources vectorielles et les fichiers originaux sont conservés.
6. Réouvrir QGIS pour consulter les résultats. Les couches `results_bus` et `results_train` contiennent les résidus et les prédictions ainsi que les bornes des intervalles (en mètres).

Le code utilise les chemins relatifs, GDAL/OGR, NumPy, SciPy et Matplotlib. Graine : 42. Les versions scientifiques ont été testées avec Python 3.13, GDAL 3.10.3, NumPy 2.2.4, SciPy 1.15.3 et Matplotlib 3.10.1 ; l'environnement Conda complet/JupyterLab n'a pas été installé lors du test (versions d'interface proposées, à confirmer sur la machine de rendu).

## Sources
| Donnée | Fournisseur / lien de téléchargement public | Type, SCR, résolution/échelle | Date / rôle |
|---|---|---|---|
| swissBOUNDARIES3D (sources_communes) | [swisstopo](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d) | vecteur polygones MN95 EPSG:2056 ; précision annoncée ±0,5 m | édition janvier 2026 ; téléchargement : 04.12.2026 (date de création du fichier original, communiquée par l’auteur) ; communes, aire |
| swissTLM3D (source_arrets_tp) | [swisstopo](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d) | vecteur points MN95 ; modèle à grande échelle | édition février 2026 ; téléchargement : 04.12.2026 (date de création du fichier original, communiquée par l’auteur) ; distances aux arrêts |
| Population résidante permanente (source_population) | [OFS STAT-TAB](https://www.pxweb.bfs.admin.ch/pxweb/fr/px-x-0102010000_100/px-x-0102010000_100.px/) | table communale, pas de SCR | 2025 ; export 08.11.2026 selon le nom de fichier ; densité |
| swissALTIRegio (altitudes_jura.tif) | [swisstopo](https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissaltiregio) | raster MN95, maille 10 m, NF02 | édition non déterminée dans le fichier fourni ; téléchargement : 04.12.2026 (date de création du fichier original, communiquée par l’auteur) ; altitude moyenne |

Attribution : ©swisstopo (vecteurs), [conditions OGD](https://www.swisstopo.admin.ch/fr/conditions-utilisation-geodonnees-et-geoservices-gratuit) ; OFS STATPOP 2025, [OPEN-BY](https://statistik.admin.ch/fr/asset/36733991). Attribution détaillée swissALTIRegio à confirmer selon l'édition : Bundesamt für Landestopografie swisstopo; Tarquini S., I. Isola, M. Favalli, A. Battistini, G. Dotta (2023). TINITALY v1.1, INGV, https://doi.org/10.13127/tinitaly/1.1; DGM Österreich, geoland.at; DGM1, Bayerische Vermessungsverwaltung, www.geodaten.bayern.de; DGM1 Baden-Württemberg, LGL, www.lgl-bw.de, dl-de/by-2-0 (éditions dès 2025) ou EU-DEM, COPERNICUS EU & ESA (édition 2024) ; RGEAlti, IGN, https://geoservices.ign.fr/rgealti#telechargement5m, mise à jour juillet 2023. Voir la page du produit pour la formulation selon l'édition.

**Provenance du raster :** le millésime d’origine n’est pas déterminable à partir de l’extrait fourni ; la date de création du fichier est documentée, sans la présenter comme une preuve indépendante de la date de téléchargement. Le système de coordonnées EPSG:2056 a été explicité dans le GeoTIFF, sans reprojection ni changement des valeurs des pixels.

## Étape IV : rapport et cartographie finale
- `rapport_final.md` : texte à intégrer à la page projet du site web (4 sections, figures et annexe).
- `figures/carte_finale_bus.png` et `figures/carte_finale_train.png` : cartes observé/prédit/résidus/incertitude (titre, légendes, orientation, barre d'échelle, auteur, sources, date).
- `figures/schema_geotraitements.png` : schéma de la chaîne reproductible.
- `metadonnees.csv` : inventaire des 16 couches (type, SCR, précision, provenance, licence, dates, description), également documentées dans le projet QGIS ; métadonnées enregistrées dans le GeoPackage par le notebook.

Le notebook réalise la totalité de la chaîne automatisée en Python : un modèle graphique .model3 n'est pas nécessaire. Les cartes finales et le schéma avec ovales bleus (sources), rectangles jaunes (traitements) et ovales verts (sorties) sont régénérés par les cellules de l'annexe. La largeur moyenne des IP est calculée sur les 51 communes ; les métriques de performance sont évaluées sur le test indépendant de 11 communes.

Pour publier sur le site existant, copier le rapport, le notebook, le fichier de métadonnées et les figures référencées dans le dossier de la page projet. Conserver sur le site l’URL de partage OneDrive du ZIP accessible aux enseignants. Adapter les chemins relatifs si le site utilise une autre arborescence. Ne pas téléverser les données lourdes sur GitHub si elles sont déjà hébergées sur OneDrive ; déposer l'adresse finale du site sur Moodle. Vérifier le lien OneDrive en navigation privée ou avec un compte autorisé.
- `rapport_final.pdf` : version de lecture, trois pages de texte et trois pages de figures en annexe.
