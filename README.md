# Reproduction de MELGene : prédiction des associations maladie–gène par ensemble de modèles

Reproduction de l'article **MELGene: knowledge-enhanced multimodel ensemble learning for disease–gene association
prediction** (Tian, Yang, Liu *et al.*, *Briefings in Bioinformatics* 27(2):bbag172, 2026,
[doi:10.1093/bib/bbag172](https://doi.org/10.1093/bib/bbag172)).

Travail de **Mohamed Errahymy**, module *Explainable Artificial Intelligence (XAI)*, Master BIAM
(Bioinformatics & AI for Precision Medicine), Faculté des Sciences Dhar El Mahraz, Université Sidi Mohamed Ben Abdellah, Fès.

*English summary:* reproduction of MELGene (ensemble of KDGene and ComplEx with a model-aware importance network) on the
DisGeNET fold 1 of the KDGene repository, with lung, gastric and liver cancer case studies. The ensemble gain reported
in the paper is **not reproduced**. In the report, blue text marks where this experiment brings something additional.

## Résultats principaux

| Modèle | HR@1 | HR@3 | HR@10 | HR@50 |
|---|---|---|---|---|
| KDGene | 0,194 | 0,307 | 0,428 | 0,574 |
| ComplEx | 0,147 | 0,235 | 0,339 | 0,501 |
| Moyenne à poids égaux | 0,183 | 0,286 | 0,402 | 0,566 |
| MELGene | 0,194 | 0,307 | 0,428 | 0,574 |

- **MELGene est identique à KDGene** : le réseau de pondération attribue un poids de 7,70 à KDGene et de 0,00 à ComplEx.
  Le gain de 1,60 % en HR@1 annoncé par l'article n'est pas reproduit.
- Les études de cas sont cohérentes avec l'article : recouvrement du top-20 de 70 % (15/20 poumon, 12/20 estomac,
  15/20 foie), enrichissement KEGG dans les voies du cancer, regroupement PPI significatif (permutations, p ≥ 0,001).
- Les valeurs absolues ne sont pas comparables à celles de l'article (graphe réduit, un seul pli, classement filtré,
  définition de MAP différente). Détails dans le rapport.

## Structure

```
.
├── README.md
├── LICENSE
├── report/
│   ├── report.pdf        rapport (6 pages, en français)
│   ├── report.tex        source LaTeX
│   └── *.png             figures et logos
├── code/
│   └── melgene_reproduction.ipynb
└── results/              sorties de l'exécution complète
    ├── run_summary.json          configuration, durées, métriques, poids appris
    ├── performance_comparison.csv / .png
    ├── top20_{lung,gastric,liver}_cancer.csv
    ├── kegg_*.csv, kegg_enrichment.png
    ├── figure5_*.png, ppi_permutation.png
    └── explanation_*.csv / .png
```

## Ce qui est implémenté

- Modèles de base pré-entraînés : **KDGene** et **ComplEx**.
- Réseau d'importance (MIN) : normalisation min–max, statistiques (moyenne, variance, proportion > 0,8), perceptron à
  une tête par modèle, somme pondérée des scores ; perte duale (marge + entropie croisée pondérée), 3 époques.
- Évaluation HR@K et MAP@K, études de cas (PubMed, KEGG, test de permutation PPI) pour les cancers du poumon,
  de l'estomac et du foie.

**Non implémenté :** SimKGC, NBFNet, balayage d'hyperparamètres, ablation des combinaisons de modèles, validation MalaCards.

## Reproduire

1. Ouvrir `code/melgene_reproduction.ipynb` sur Kaggle (« Save & Run All »), accélérateur **GPU**, **Internet activé**.
   Le notebook clone les données de [KDGene](https://github.com/2020MEAI/KDGene).
2. Lancer d'abord avec `QUICK = True` (test de quelques minutes), puis `QUICK = False` (exécution complète,
   environ 3 h 54 : 13 933 s de pré-entraînement, 42 s pour l'ensemble).
3. Tous les résultats sont regroupés dans un zip en sortie du notebook.

Le code officiel des auteurs : <https://github.com/thy0621/MELGene>.

**Compiler le rapport :**

```bash
cd report && latexmk -pdf report.tex
```

Prérequis : TeX Live avec `babel`, `tcolorbox`, `booktabs`, `tabularx`, `microtype`. Si `babel-french` est absent,
utiliser `\usepackage[provide=*,french]{babel}` (déjà le cas dans `report.tex`).

## Licence

Code et résultats : licence MIT (`LICENSE`). Le PDF de l'article original n'est pas inclus : se référer au DOI.
