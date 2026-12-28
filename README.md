# ASTER — CASE 2 : La crise de la reproductibilité

**Groupe :** 20  
**Module :** Open Science & Free Software — Master 1 Sciences pharmacologiques  
**Sujet :** Audit de reproductibilité d'images simulées de cancer colorectal  
**Marqueur étudié :** EpCAM

## 1. Objectif scientifique

Ce travail vise à évaluer la reproductibilité des analyses d'images réalisées par deux laboratoires, Northbridge et Westhaven, à partir du même jeu de données simulées de cancer colorectal (CCR). Notre groupe a réalisé une analyse indépendante afin de comparer leurs résultats et d'identifier les facteurs méthodologiques pouvant expliquer les différences observées.

L'étude comprend des images d'immunohistochimie (IHC), d'immunofluorescence (IF) et de comptage de cellules vivantes et mortes. Les images et les conditions de traitement sont des simulations pédagogiques. Les images traitées sont des dérivés numériques de champs positifs et ne constituent pas des acquisitions biologiques indépendantes. Aucune nouvelle expérience biologique n'a été réalisée.

## 2. Contributions des membres

- Membre 1 : traitement des images IHC et IF et réalisation des mesures quantitatives avec Fiji/ImageJ.
- Membre 2 : organisation des images, des données brutes et des exports de mesures.
- Membre 3 : contrôle qualité, comparaison des résultats et interprétation des données.
- Membre 4 : analyse avec Python, organisation des résultats, rédaction et gestion du dépôt GitHub.

Les membres ont participé à la mise en commun et à la vérification du travail.

## 3. Méthodes d'analyse

### 3.1. Immunohistochimie (IHC)

Neuf images ont été analysées : trois contrôles négatifs sans anticorps primaire, trois champs positifs non traités et trois champs traités.

Les mesures ont été réalisées sur l'image entière avec Fiji/ImageJ. Les captures montrent l'utilisation du canal Colour 2 et d'un seuil d'intensité compris entre 0 et 150. Le pourcentage de surface sélectionnée (%Area), correspondant à la variable `dab_area_pct`, a été utilisé pour quantifier le marquage.

Les contrôles négatifs permettent d'évaluer le signal de fond, tandis que les contrôles positifs servent de référence pour comparer le marquage des champs traités.

### 3.2. Immunofluorescence (IF)

Les trois images IF correspondent aux conditions négative, positive et traitée. Le signal EpCAM étant représenté en rouge et le marquage nucléaire en bleu, l'intensité moyenne du canal rouge (`mean_red`) a été mesurée sur l'image entière, sans binarisation, sur une échelle de niveaux de gris de 0 à 255.

### 3.3. Comptage des cellules vivantes et mortes

Les deux images de viabilité ont été analysées par séparation des canaux et comptage des objets avec Fiji/ImageJ. Le canal vert représente les cellules vivantes et le canal rouge les cellules mortes.

Les seuils visibles dans les captures sont de 80–255 pour le canal vert, de 30–255 pour le canal rouge avant traitement et de 80–255 pour le canal rouge après traitement. Les nombres de cellules ont été utilisés pour calculer la viabilité apparente :

**Viabilité (%) = cellules vivantes / (cellules vivantes + cellules mortes) × 100.**

## 4. Contrôle qualité des données

Le fichier `measurements_raw.csv` contenait initialement 34 observations. Le contrôle a identifié deux enregistrements répétés, une valeur manquante pour IHC_NEG_02 de Northbridge et une valeur invalide de 140 % pour IHC_TRT_03 de Westhaven.

Les enregistrements répétés ont été dédupliqués, la valeur manquante n'a pas été inventée et la valeur supérieure à 100 % a été exclue des calculs. Le fichier brut a été conservé sans modification. Après nettoyage, 30 observations valides ont été retenues.

Les mesures indépendantes du groupe comprennent 16 valeurs : neuf mesures IHC, trois mesures IF et quatre comptages de viabilité.

## 5. Résultats et comparaison des laboratoires

### 5.1. Immunohistochimie

Les moyennes de surface positive DAB ont été calculées à partir des valeurs disponibles après contrôle qualité.

| Source | Négatif (%) | Positif (%) | Traité (%) | Variation positif → traité |
|---|---:|---:|---:|---:|
| Groupe 20 | 0,0013 | 55,367 | 30,439 | −45,02 % |
| Northbridge | 0,0018 | 55,509 | 30,684 | −44,72 % |
| Westhaven | 35,608 | 15,476 | 11,799 | −23,76 % |

Les résultats du groupe 20 sont proches de ceux de Northbridge. Les deux analyses montrent une diminution de la surface positive entre les conditions non traitées et traitées.

En revanche, les résultats de Westhaven sont différents, notamment pour les contrôles négatifs. Son rapport indique l'utilisation de la composante hématoxyline comme signal EpCAM, alors que la mesure recherchée concerne le marquage DAB. Les deux mesures ne sont donc pas directement comparables.

Le mémo de Westhaven annonce également une moyenne de 15,82 % pour la condition traitée, alors que le recalcul des valeurs valides du fichier partagé donne 11,80 %. Cette différence constitue une limite de traçabilité.

**Évaluation d'un choix méthodologique :** sur le champ représentatif IHC_POS_01, la mesure du groupe, réalisée sur le canal Colour 2 avec le seuil 0–150, donne 55,551 %. Westhaven rapporte 13,5839 % pour cette même image en utilisant la composante hématoxyline. Cet écart montre que le choix de la composante colorimétrique influence fortement la surface mesurée et peut conduire à des conclusions différentes.

Figure 1 : [Comparaison des résultats IHC](results/figures/ihc_comparison.png).

### 5.2. Immunofluorescence

| Source | Négatif | Positif | Traité |
|---|---:|---:|---:|
| Groupe 20 | 1,578 | 64,045 | 28,813 |
| Northbridge | 25,986 | 25,986 | 25,986 |
| Westhaven | 1,578 | 64,045 | 28,813 |

Les résultats du groupe sont proches de ceux de Westhaven. Ils montrent un signal rouge plus élevé dans la condition positive que dans la condition négative, suivi d'une diminution après traitement.

Northbridge rapporte une intensité identique dans les trois conditions et indique avoir utilisé le canal bleu comme signal EpCAM. Or, selon l'énoncé, EpCAM est représenté en rouge et le bleu correspond au marquage nucléaire. Ce choix méthodologique peut expliquer l'absence de variation observée.

La comparaison reste descriptive, car une seule image est disponible pour chaque condition.

### 5.3. Viabilité apparente

| Source | Avant (%) | Après (%) |
|---|---:|---:|
| Groupe 20 | 91,23 | 50,91 |
| Northbridge | 91,23 | 50,91 |
| Westhaven | 92,48 | 64,29 |

Pour le groupe 20, 52 cellules vivantes et 5 cellules mortes ont été comptées avant traitement, contre 28 cellules vivantes et 27 cellules mortes après traitement.

Les résultats sont numériquement identiques à ceux de Northbridge. Cependant, les seuils utilisés pour le canal rouge dans nos captures diffèrent entre les deux conditions : 30–255 avant traitement et 80–255 après traitement. Cette différence limite la comparabilité des comptages et peut influencer la viabilité calculée.

Les paramètres déclarés par les laboratoires diffèrent également : Northbridge utilise une taille minimale de 200 pixels², contre 0 pixels² pour Westhaven. Les comptages ne reposent donc pas sur des critères entièrement harmonisés.

Figure 2 : [Comparaison de la viabilité apparente](results/figures/viability_comparison.png).

## 6. Discussion et verdict scientifique

Les résultats IHC du groupe 20 et de Northbridge montrent une diminution comparable de la surface positive dans les champs traités. Les résultats IF du groupe concordent avec ceux de Westhaven lorsque le canal rouge est utilisé pour mesurer EpCAM.

Les divergences observées soulignent l'importance du choix de la composante colorimétrique, du canal analysé et des paramètres de comptage. La différence de seuil entre les comptages rouges avant et après traitement constitue notamment une limite de notre propre analyse de viabilité.

Ainsi, les données soutiennent une diminution des signaux IHC et IF dans les images traitées, mais ne permettent pas de démontrer un effet biologique réel. Le nombre limité d'images, les différences méthodologiques et le caractère simulé des données imposent une interprétation prudente.

## 7. Évaluation des principes FAIR

- Findable : les images, données brutes, mesures indépendantes, tableaux et figures sont organisés avec des noms explicites.
- Accessible : les fichiers sont conservés dans des formats consultables et accessibles dans le dépôt du projet.
- Interoperable : les formats TIFF, CSV, IPYNB et Markdown permettent l'utilisation de différents outils d'analyse.
- Reusable : les données sources, les mesures Fiji, les captures des paramètres et le notebook exécuté permettent de vérifier les analyses. La réutilisation reste conditionnée par la prise en compte des limites méthodologiques.

## 8. Reproductibilité et ressources

Les données sources et les résultats peuvent être vérifiés à partir des ressources suivantes :

- [Images originales](images/)
- [Rapport Northbridge](NORTHBRIDGE_REPORT.md)
- [Rapport Westhaven](WESTHAVEN_MEMO.md)
- [Mesures indépendantes](fiji_results.csv)
- [Données brutes](measurements_raw.csv)
- [Résultats nettoyés](results/measurements_clean.csv)
- [Tableau comparatif](results/comparison_all.csv)
- [Synthèse IHC](results/ihc_summary.csv)
- [Variation IHC](results/ihc_variation.csv)
- [Comparaison IF](results/if_comparison.csv)
- [Synthèse IF](results/if_summary.csv)
- [Synthèse de viabilité](results/viability_summary.csv)
- [Contrôle qualité](results/quality_control_issues.csv)
- [Captures Fiji](results/resultats%20fiji/captures/)
- [Exports Fiji (CSV)](results/resultats%20fiji/)
- [Notebook d'analyse exécuté](analysis_starter.ipynb)

Le notebook permet de reprendre les étapes de nettoyage, de comparaison, de calcul des moyennes et de génération des graphiques à partir des fichiers sources.

## 9. Utilisation de l'intelligence artificielle

L'intelligence artificielle a été utilisée comme outil d'assistance pour clarifier certaines étapes techniques et améliorer l'organisation et la rédaction du rapport. Les mesures Fiji, les données et les résultats présentés ont été vérifiés par les membres du groupe, qui restent responsables de leur interprétation.