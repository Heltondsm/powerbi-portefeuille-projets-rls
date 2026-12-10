# 📊 Pilotage d'un portefeuille de 104 projets : détection des dérives et sécurité des accès

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyBmaWxsPSIjMDAwMDAwIiByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU+UG93ZXIgQkk8L3RpdGxlPjxwYXRoIGQ9Ik0xMCAxMmExIDEgMCAwIDEgMSAxdjExSDRhMSAxIDAgMCAxLTEtMVYxM2ExIDEgMCAwIDEgMS0xaDZabS0yLS41VjdhMSAxIDAgMCAxIDEtMWg2YTEgMSAwIDAgMSAxIDF2MTdoLTQuNVYxM2ExLjUgMS41IDAgMCAwLTEuNS0xLjVIOFptNS02VjFhMSAxIDAgMCAxIDEtMWg2YTEgMSAwIDAgMSAxIDF2MjJhMSAxIDAgMCAxLTEgMWgtMy41VjdBMS41IDEuNSAwIDAgMCAxNSA1LjVoLTJaIi8+PC9zdmc+)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyBmaWxsPSIjZmZmZmZmIiByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU+TWljcm9zb2Z0PC90aXRsZT48cGF0aCBkPSJNMCAwdjExLjQwOGgxMS40MDhWMHptMTIuNTk0IDB2MTEuNDA4SDI0VjB6TTAgMTIuNTk0VjI0aDExLjQwOFYxMi41OTR6bTEyLjU5NCAwVjI0SDI0VjEyLjU5NHoiLz48L3N2Zz4=)
![Power Query](https://img.shields.io/badge/Power%20Query-2ea44f?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyBmaWxsPSIjZmZmZmZmIiByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU+TWljcm9zb2Z0PC90aXRsZT48cGF0aCBkPSJNMCAwdjExLjQwOGgxMS40MDhWMHptMTIuNTk0IDB2MTEuNDA4SDI0VjB6TTAgMTIuNTk0VjI0aDExLjQwOFYxMi41OTR6bTEyLjU5NCAwVjI0SDI0VjEyLjU5NHoiLz48L3N2Zz4=)
![RLS](https://img.shields.io/badge/Row--Level%20Security-3b82f6?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-22c55e?style=flat-square)

104 projets IT et Marketing, 52 pays, 4 régions, et trois niveaux de direction qui n'ont pas le droit de voir les mêmes lignes. **L'enjeu central : garantir que chaque direction ne voie que son périmètre, avec une sécurité au niveau des lignes plutôt qu'un simple filtre.**

![Vue globale](captures/02-vue-globale.png)

---

## 📖 Contexte

Sanitoral (cas fictif) fabrique des produits dentaires et pilote un portefeuille de projets dans 4 régions du monde. La responsable du bureau de gestion de projets pose le problème en une phrase : *« Beaucoup de données, mais ne sait pas comment les exploiter. »*

Deux familles de projets coexistent sans jamais se croiser :

- **IT** : 6 phases nommées A à F, qui se succèdent dans cet ordre
- **Marketing** : 4 phases numérotées 1 à 4

Trois indicateurs pilotent l'activité : les **coûts**, les **durées**, les **livrables**. Un écart de plus de **15 %** entre le prévu et le réel, sur l'un des trois, doit alerter les directeurs.

Et trois profils lisent le même rapport sans voir la même chose :

| Rôle | Ce qu'il décide | Ce qu'il voit |
|---|---|---|
| Directeur Général | Arrêter ou poursuivre un projet | Tous les projets, toutes régions |
| Directeur Régional | Intervenir auprès des pays de sa région | Les projets de sa région |
| Directeur Pays | Prendre les mesures correctives | Les projets de son pays |

---

## 🎯 Ce que j'ai fait

- Modélisé **7 tables Excel** reliées par une clé composite projet + phase
- Écrit **25 mesures DAX** : les 3 écarts, les alertes et statuts, les compteurs, les couleurs conditionnelles, un score de retard par pays
- Mis en place la **sécurité au niveau des lignes sur 3 rôles**, appliquée à l'identité de connexion
- Construit **9 onglets** dont une page d'analyse qui ne montre pas de données mais propose 3 décisions chiffrées
- Livré **les deux éléments optionnels du cahier des charges** : diagramme de Gantt et infobulles enrichies
- Rédigé un **guide d'utilisation intégré au rapport**, procédure de mise à jour en 5 étapes comprise

---

## 🔒 La décision qui structure tout : RLS, pas un filtre

Le réflexe naturel pour « chaque directeur voit sa région » est de poser un segment sur la région. C'est faux, et c'est le cœur du sujet.

Un segment est un filtre : l'utilisateur peut le décocher, ou cliquer sur la carte d'un autre pays, et il voit tout. Ce n'est pas de la confidentialité, c'est une vue par défaut.

J'ai donc utilisé la **sécurité au niveau des lignes**, ou RLS pour *row-level security*. Le filtrage est appliqué par le moteur à la connexion, en fonction de l'identité de l'utilisateur. Il n'existe aucun geste dans l'interface qui permette d'en sortir : les lignes hors périmètre ne sont pas masquées, elles ne sont jamais chargées.

Concrètement, trois rôles sont définis dans le modèle. Un directeur pays ouvrant le rapport voit les mêmes 9 onglets, les mêmes visuels, mais chaque agrégat est recalculé sur son seul périmètre.

![Guide d'utilisation](captures/08-guide-utilisation.png)

---

## 🔍 Résultats clés

### 1️⃣ Un seul projet fausse la lecture de tout le portefeuille

![Budget](captures/03-budget.png)

**La Phase D (Testing) affiche +401,3 % d'écart budgétaire.** La phase suivante la plus dégradée est à **+19 %**. Ce n'est pas une tendance, c'est un point isolé, et il déforme la moyenne du portefeuille.

C'est pour ça que la page Budget classe les écarts par phase au lieu d'afficher un pourcentage global : un seul chiffre agrégé aurait laissé croire à un dérapage généralisé, alors que 9 phases sur 10 sont sous les 20 %.

Le portefeuille pèse **56,11 M$ prévus contre 60,2 M$ dépensés**.

### 2️⃣ Les projets vont plus vite que prévu, coûtent plus cher, et livrent moins

Trois chiffres à lire ensemble, et pas séparément :

| Indicateur | Écart |
|---|---|
| Coûts | **+7,3 %** |
| Durées | **−13,4 %** |
| Livrables | **−10,5 %** |

Les durées sont raccourcies et les livrables manquants. Pris isolément, « −13,4 % sur les durées » ressemble à une bonne nouvelle. Mis à côté de « −10,5 % de livrables » et de « +7,3 % de coûts », la lecture change : les projets sont écourtés, livrent moins que prévu, et coûtent davantage.

C'est la raison pour laquelle le seuil d'alerte porte sur **les trois indicateurs à la fois**, et qu'un seul suffit à déclencher l'alerte.

### 3️⃣ Le problème n'est pas mondial, il est régional

![IT vs Marketing](captures/05-it-vs-marketing.png)

**32 projets sur 104 sont en alerte, soit 30,8 % du portefeuille.** Mais ils ne sont pas répartis au hasard :

- **La région CEMEA concentre 19 de ces 32 alertes**, soit 59 %
- Dans cette région, **12 des 19 projets en alerte sont des projets Marketing**
- Sur l'ensemble du portefeuille, le déséquilibre se confirme : **19 alertes Marketing (59 %) contre 13 IT (41 %)**

Sur les 52 pays : 25 sous contrôle, 23 en alerte, 4 à surveiller.

La carte de la page Vue Globale existe pour ça. Une liste triée aurait donné les mêmes chiffres, mais elle n'aurait pas montré que les alertes se concentrent géographiquement.

---

## 💡 Conclusion

Un tableau de bord qui s'arrête au constat laisse la décision à quelqu'un d'autre. L'onglet **Axe d'amélioration stratégique** ne contient aucun graphique : il transforme les trois constats ci-dessus en trois décisions chiffrées.

![Axe d'amélioration](captures/06-axe-amelioration.png)

1. **Audit d'urgence de la Phase D**, avec blocage de toute dépense non validée au-delà de +50 %
2. **Point mensuel obligatoire en région CEMEA**, avec un seuil d'alerte interne abaissé de 15 % à 10 %
3. **Réalignement des enveloppes Marketing** sur les livrables réellement produits

Objectif affiché : **ramener le taux d'alertes de 30,8 % à moins de 15 %**.

---

## 🗂️ Les données

![Modèle des données](captures/07-modele-donnees.png)

**7 tables sources**, un seul fichier Excel, reliées autour de `Projects_plans`.

La table centrale porte une **clé composite** `Project_ID` + `Project_phase`, parce qu'un projet existe en autant de lignes que de phases. C'est cette clé qui permet de relier le réel au planifié phase par phase :

| Table | Relation | Via |
|---|---|---|
| `Actual_Costs` | 1:1 | `Project_phase` |
| `Actual_Duration` | 1:1 | `Project_phase` |
| `Actual_Delivrable` | 1:1 | `Project_phase` |
| `Projects_Locations` | *:1 | `Project_ID` |
| `Country_Profiles` | *:1 | `Country`, via `Projects_Locations` |
| `Project type` | 1:1 | `Project_ID`, via `Projects_Locations` |

Une table `Mesures` isole les calculs DAX du reste du modèle. **25 mesures** alimentent les visuels :

- **Les agrégats** : `Coût Planifié Total`, `Coût Réel Total`, `Durée Planifiée (h)`, `Durée Réelle (h)`, `Livrables Planifiés`, `Livrables Réels`, `Nb Projets Total`, `Nb Projets En Alerte`
- **Les écarts** : `Écart Coûts %`, `Écart Durées %`, `Écart Livrables %`
- **Les alertes et statuts** : `Alerte Coûts`, `Alerte Durées`, `Alerte Livrables`, `Statut Coûts`, `Statut Durées`, `Statut Livrables`, `Projet En Alerte`, `Statut Projet`, `% Projets En Alerte`
- **Le score** : `Score Retard Pays`
- **Les couleurs conditionnelles** : `Couleur Alerte Globale`, `Couleur Coûts`, `Couleur Durées`, `Couleur Livrables`

Deux colonnes calculées complètent le modèle dans `Country_Profiles` : `Statut Pays`, et `Ordre Statut` qui trie les statuts sur la carte.

Les couleurs sont des mesures, pas une mise en forme cliquée visuel par visuel. Le code à trois niveaux, vert sous 10 %, orange entre 10 et 15 %, rouge au-delà, est porté par `Couleur Coûts`, `Couleur Durées` et `Couleur Livrables`. `Couleur Alerte Globale` est volontairement binaire : un projet est en alerte ou il ne l'est pas.

---

## 🧮 Trois mesures qui portent la logique

### L'écart, avec le zéro traité

```dax
Écart Coûts % =
DIVIDE(
    [Coût Réel Total] - [Coût Planifié Total],
    [Coût Planifié Total],
    0
)
```

`DIVIDE` plutôt que l'opérateur `/` : un projet sans budget planifié renverrait une erreur qui se propagerait à tout le visuel. Le troisième argument fixe le résultat de repli à 0. Les trois écarts, coûts, durées et livrables, suivent exactement la même forme.

### Le statut d'un pays : un second seuil, à un autre niveau

```dax
-- colonne calculée de la table Country_Profiles
Statut Pays =
VAR Pct = CALCULATE([% Projets En Alerte])
RETURN
SWITCH(TRUE(),
    Pct < 0.25, "Sous contrôle",
    Pct < 0.5,  "À surveiller",
    Pct >= 0.5, "En alerte",
    "Aucun projet"
)
```

C'est ici que se joue la distinction la plus importante du rapport, et elle échappe à la lecture rapide : **il y a deux seuils, à deux niveaux différents.**

- **15 % d'écart** qualifie **un projet** en alerte, sur n'importe lequel des trois indicateurs
- **La part de projets en alerte** qualifie ensuite **un pays** : moins de 25 % sous contrôle, jusqu'à 50 % à surveiller, au-delà en alerte

Sans ce second seuil, un pays avec un seul projet dérapant passerait rouge sur la carte au même titre qu'un pays où la moitié du portefeuille est en difficulté. Le `SWITCH(TRUE(), ...)` remplace une cascade de `IF` imbriqués : les conditions se lisent de haut en bas, la première vraie l'emporte.

### La couleur comme donnée, pas comme mise en forme

```dax
Couleur Alerte Globale =
IF([Nb Projets En Alerte] > 0, "#E84040", "#00B388")
```

La mesure renvoie un code hexadécimal, branché sur la mise en forme conditionnelle des visuels. Une seule définition, propagée partout : changer la nuance de rouge se fait à un endroit et non sur chaque graphique.

---

## 🧭 Les 9 onglets

| # | Onglet | Ce qu'on y trouve |
|---|---|---|
| 1 | [Accueil](captures/01-accueil.png) | Navigation par boutons, volumétrie du portefeuille |
| 2 | [Vue Globale](captures/02-vue-globale.png) | Carte mondiale par statut, projets en alerte, écarts coûts et délais |
| 3 | [Budget](captures/03-budget.png) | Prévu contre réel par pays, écart budgétaire par phase |
| 4 | [Délais](captures/04-delais.png) | Diagramme de Gantt par phase, retard par phase |
| 5 | [IT vs Marketing](captures/05-it-vs-marketing.png) | Alertes par pays et par région, comparaison des deux familles |
| 6 | [Axe d'amélioration](captures/06-axe-amelioration.png) | Constats, recommandations, impact attendu |
| 7 | [Modèle des données](captures/07-modele-donnees.png) | Le modèle de données documenté dans le rapport lui-même |
| 8 | [Guide d'utilisation](captures/08-guide-utilisation.png) | Indicateurs, alertes, filtres, rôles, procédure de mise à jour |
| 9 | [Mise à jour](captures/09-mise-a-jour.png) | Le cadrage d'origine et les 9 user stories |

Une [page d'infobulle](captures/10-infocarte.png) dédiée enrichit le survol de la carte : pays, score de retard, nombre de projets en alerte.

---


## 🛠️ Technologies utilisées

Power BI Desktop · DAX · Power Query · modèle à clé composite · sécurité au niveau des lignes (RLS) · mise en forme conditionnelle par mesures · visuel personnalisé (Gantt) · page d'infobulle

---
## 🚀 Ouvrir le rapport

Le fichier `.pbix` s'ouvre avec [Power BI Desktop](https://powerbi.microsoft.com/desktop/), gratuit, sous Windows.

```
1. Télécharger portefeuille-projets-sanitoral.pbix
2. L'ouvrir dans Power BI Desktop
3. Naviguer depuis la page Accueil, chaque bouton mène à un onglet
```

Les données sont embarquées dans le fichier : aucune source externe à connecter, aucun identifiant à saisir.

Pour voir la sécurité par rôle en action : **Modélisation → Afficher en tant que**, puis choisir un des 3 rôles. Les agrégats se recalculent sur le périmètre choisi.

---
## 📂 Structure du dépôt

```
captures/                              une image par onglet du rapport
portefeuille-projets-sanitoral.pbix    le rapport complet, données embarquées
```

---
## 📈 Compétences démontrées

### Modélisation
- ✅ Modèle de données construit à partir de 7 tables plates, relié par une clé composite
- ✅ Clé composite `Project_ID` + `Project_phase` pour relier le réel au planifié phase par phase
- ✅ Table de mesures isolée du modèle physique
- ✅ `DIVIDE` avec résultat de repli plutôt que l'opérateur de division, pour éviter la propagation d'erreurs

### Sécurité et gouvernance
- ✅ Sécurité au niveau des lignes sur 3 rôles, appliquée à la connexion et non par un filtre
- ✅ Périmètre de chaque directeur défini dans le modèle, impossible à élargir depuis l'interface
- ✅ Procédure de mise à jour documentée dans le rapport, pour qu'il survive à son auteur

### Restitution
- ✅ Deux seuils à deux niveaux : 15 % d'écart qualifie un projet, la part de projets en alerte qualifie un pays
- ✅ `SWITCH(TRUE(), ...)` plutôt qu'une cascade de `IF` imbriqués
- ✅ Code couleur porté par des mesures DAX, pas par une mise en forme manuelle
- ✅ Une page d'analyse sans aucun graphique, qui transforme les constats en 3 décisions chiffrées
- ✅ Les deux éléments optionnels du cahier des charges livrés : Gantt et infobulles enrichies

### Lecture des données
- ✅ Écart isolé de +401,3 % identifié comme point aberrant et non comme tendance
- ✅ Trois indicateurs lus ensemble plutôt que séparément, ce qui inverse la conclusion
- ✅ Concentration géographique des alertes mise en évidence par la carte, pas par un classement

---

## 📧 Contact

**Helton Dos Santos Moreira**
Data Analyst | 10 ans d'expérience business (retail et e-commerce)

- 📧 Email : heltonmail8@gmail.com
- 💼 LinkedIn : [in/helton-dsm-data](https://linkedin.com/in/helton-dsm-data)
- 🐙 GitHub : [Heltondsm](https://github.com/Heltondsm)
- 🌐 Portfolio : [heltondsm.github.io](https://heltondsm.github.io/)

---

## 🔗 Autres projets

- [Détection de faux billets : 4 modèles comparés, une application livrée](https://github.com/Heltondsm/python-detection-faux-billets), qualité des données (37 valeurs manquantes estimées, valeurs extrêmes gardées), régression logistique à 98 faux sur 100 et aucun vrai billet bloqué
- [Pilotage financier d'une PME : trésorerie, impayés et comparaison au secteur](https://github.com/Heltondsm/pilotage-financier-pme), Airflow, dbt, BigQuery et Power BI, prévision de trésorerie à 4,8 % du réel à 30 jours, 43 contrôles dbt
- [CRM data et agents IA : centraliser opportunités, contacts et échanges](https://github.com/Heltondsm/crm-data-agents-ia), PostgreSQL alimenté par des API, collecte Python planifiée, opportunités notées par IA, testé automatiquement à chaque push
- [Étude de marché par clustering : choisir les pays où exporter de la volaille bio](https://github.com/Heltondsm/python-etude-marche-clustering-pays), ACP, CAH et k-means sur 170 pays, 4 familles, 3 marchés prioritaires
- [Tableau de bord Power BI : aide à la décision sur l'eau potable](https://github.com/Heltondsm/powerbi-aide-decision-eau-potable), 5 sources OMS et FAO, curseur de stabilité politique qui change la recommandation en direct
- [Tendances du streaming musical](https://github.com/Heltondsm/analyse-streaming-musical), 114 000 morceaux, tests statistiques et calendrier de sortie
- [Pipeline dbt : profils sociodémographiques](https://github.com/Heltondsm/dbt-demographics-pipeline), Snowflake et DuckDB, 26 tests, reproductible en une commande
- [Pipeline de veille du marché de l'emploi](https://github.com/Heltondsm/job-market-pipeline), APIs France Travail et INSEE Sirene, 787 offres et 1 135 entreprises en 14 secondes
- [Audit qualité d'un catalogue e-commerce](https://github.com/Heltondsm/python-audit-donnees-catalogue), croisement de 3 sources, 276 859 € de stock immobilisé mis en évidence

---

**Projet réalisé entre mars et mai 2026**
