# Bricomat — Analyse de performance commerciale

Projet Power BI (format PBIP) d'analyse de la performance commerciale d'une chaîne de quincaillerie/rénovation fictive (Bricomat), réalisé dans le cadre d'un cas pratique de formation à l'analyse de données. Le dépôt contient le modèle sémantique, le rapport Power BI, les données sources, et les livrables destinés à une direction (rapport Word + présentation PowerPoint).

## Contenu du dépôt

```
Bricomat/
├── Bricomat.pbip                      Fichier projet Power BI (à ouvrir dans Desktop)
├── Bricomat.pbix                      Version packagée du même rapport
├── Bricomat.SemanticModel/            Modèle sémantique (TMDL) : tables, relations, mesures DAX
├── Bricomat.Report/                   Définition du rapport (PBIR) : pages et visuels
├── Dimensions/                        Fichiers sources des référentiels (magasins, produits, clients, etc.)
├── Ventes/                            28 fichiers Excel mensuels de transactions (juin 2022 – décembre 2024)
├── Livrables_Direction/               Rapport Word et présentation PowerPoint pour la direction
├── M1-Caspratique Bricomat.pdf        Énoncé du cas pratique
├── Calendrier.csv, Employes.xlsx      Fichiers fournis mais non utilisés par le modèle actuel
└── _Archive_fichiers_non_utilises_WWI/  Fichiers incompatibles trouvés dans le projet d'origine (voir plus bas)
```

## Ouvrir le projet

1. Installer [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Ouvrir `Bricomat.pbip`.
3. Actualiser le modèle (`Accueil > Actualiser`) — les sources pointent vers les dossiers `Dimensions/` et `Ventes/` de ce dépôt.

## Modèle de données

Schéma en étoile : une table de faits (`FaitsVentes`, 1,36 million de lignes sur 28 mois) reliée à 6 dimensions (`DimProduit`, `DimMagasin`, `DimBanniereMag`, `DimCategProd`, `DimTypeMag`, `DimClients`) et une table de calendrier (`DimCalendrier`). 27 mesures DAX regroupées dans une table de mesures dédiée, couvrant chiffre d'affaires, marge, comparaisons N-1, impact des promotions et un indicateur de classement client paramétrable.

## Historique des corrections apportées

Le fichier `.pbix` original comportait plusieurs problèmes identifiés et corrigés au cours de ce projet :

- **Sources de données** : le modèle pointait vers un dossier externe au projet (`Power BI1\Cas pratique final`) au lieu des fichiers locaux ; les vraies sources ont été replacées dans `Dimensions/` et `Ventes/` et les requêtes Power Query repointées en conséquence.
- **Fichiers non pertinents** : les fichiers `Clients.csv`, `Produits.csv`, `Ville.csv` et les fichiers de `Ventes/` initialement présents dans le dossier provenaient en réalité du jeu de données d'exemple Microsoft *Wide World Importers* — incompatibles avec le modèle, ils ont été archivés dans `_Archive_fichiers_non_utilises_WWI/`.
- **Mesures DAX** : correction d'une erreur de calcul sur `Marge brute %` (un `-1` erroné inversait le signe du résultat), et sécurisation de 6 mesures par `DIVIDE()` pour éviter les erreurs de division par zéro.
- **Rapport** : graphique "Nombre de ventes par jour" reconfiguré (il affichait par jour de semaine au lieu de la date réelle), filtres harmonisés sur les 5 pages de contenu, textes alternatifs ajoutés sur les 79 visuels, rôle manquant corrigé sur la carte géographique, incohérences de thème et de filtres dupliqués corrigées.
- Détail complet de l'audit disponible dans l'historique des échanges ayant mené à ce dépôt.

## Principaux constats de l'analyse

- Croissance du chiffre d'affaires de **+28,3 %** (période comparable jan-sept 2023 vs jan-sept 2024), portée entièrement par le panier moyen — le nombre de transactions est resté stable (**-0,4 %**).
- Les promotions (37 % du CA, de façon constante sur 28 mois) ne montrent **aucun effet mesurable** sur le volume acheté.
- Le programme de fidélité ne différencie pas la valeur des clients (écart de CA moyen de seulement 3 % entre le statut le plus élevé et l'absence de statut).
- 11 des 17 catégories de produits sont sous la marge moyenne du portefeuille (39,0 %).
- Ni la taille du magasin ni la bannière n'expliquent les écarts de performance entre magasins.

Analyse détaillée, chiffrage du coût de l'inaction et recommandations priorisées dans les livrables ci-dessous.

## Livrables

| Fichier | Description |
|---|---|
| `Livrables_Direction/Bricomat_Rapport_Direction.docx` | Rapport détaillé (12 pages) : performance, catégories, clients, promotions, coût de l'inaction, recommandations |
| `Livrables_Direction/Bricomat_Presentation_Direction.pptx` | Présentation de synthèse (11 slides) pour la direction |

## Limites connues

- Les données 2022 (juin-décembre) et 2024 (jan-décembre selon les analyses) ne couvrent pas des années calendaires complètes et comparables terme à terme ; les comparaisons de croissance présentées utilisent des périodes strictement équivalentes.
- L'analyse de l'effet des promotions est corrélationnelle (comparaison de moyennes), pas un test contrôlé.
- Ce jeu de données provient d'un exercice de formation ; certaines valeurs mériteraient une vérification métier avant toute décision opérationnelle réelle.
