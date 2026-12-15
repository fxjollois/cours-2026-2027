# Cours 2026-2027

Ce site regroupe l'ensemble des documents que j'utilise dans mes cours.

## IUT Paris Rives de Seine - Master Marketing Digital et Responsable

### Séquence 1 - Décembre 2026

- [CM1 - Introduction et Manipulation de données](cm1--manip.html)
  - [TD1 - Manipulation de données](td1--manip.html)
    - [Fichier `WGI.csv`](WGI.csv)
    - [Fichier `country_continent.csv`](country_continent.csv)
    - [**Correction**](td1--correction.html)
  - [Travail à la maison](tm--Rmarkdown.html)
    - [**Correction** (source de la correction du TD1)](https://drive.google.com/file/d/1s5_SNqipigm6zgdI_xhE8O5Pbt7fKPNp/view?usp=drive_link) 
- [CM2 - Statistiques Descriptives](cm2--stats.html)
  - [TD2 - Statistiques Descriptives](td2--stats.html)
    - [**Correction**](td2--correction.html)
<!-- - [CM3 - Statistique inférentielle](cm3--stat-inf.html) -->
<!-- - [TP Bank - Récapitulatif](tp1--bank.html) -->

#### Travail à réaliser pour la prochaine séquence

Reprenez vos données récoltés sur votre questionnaire en M1 pour refaire des calculs de stats et des graphiques que vous avez déjà fait et de nouveaux si possible. Pour importer les données d'un fichier Excel, vous pouvez utiliser la fonction `read_excel()` de la librairie `readxl`. 

```
library(readxl)
donnees = read_excel("mon_fichier.xlsx")
```

Par défaut, c'est la première feuille qui est récupéré. Pour en sélectionner une autre, on utilise le paramètre `sheet` qui prend soit la position de la feuille à prendre, soit son nom.

```
donnees = read_excel("mon_fichier.xlsx", sheet = 2)
```

Rendu à faire en binôme par mail `francois-xavier.jollois` [at] `u-pariscite.fr`

### Séquence 2 - Février 2027

A venir

