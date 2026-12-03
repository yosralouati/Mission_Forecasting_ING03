# ING-03 — Prévision du nombre de missions par zone

Test technique pour un stage PFE : prévoir, à partir de trois mois d'historique, le **nombre de missions de la semaine suivante pour chaque zone géographique**, avec des méthodes statistiques simples (Python + Pandas).

> **Les données sont entièrement fictives** (générées aléatoirement avec une loi de Poisson). Aucune donnée réelle n'est utilisée.

## 1. Objectif du test

Démontrer :
- la maîtrise des bases de Python et de Pandas ;
- la préparation et le nettoyage des données ;
- l'analyse exploratoire (EDA) ;
- l'agrégation hebdomadaire par zone ;
- l'implémentation de deux méthodes statistiques de prévision ;
- l'évaluation des prévisions (backtesting, MAE) ;
- la visualisation et l'interprétation des résultats.

## 2. Données

| Élément | Valeur |
|---|---|
| Période | du 01/09/2026 au 30/11/2026 (91 jours) |
| Zones | A, B, C, D, E |
| Moyennes de référence | A : 8, B : 6, C : 5, D : 4, E : 3 missions par jour ouvrable |
| Loi de génération | Poisson, graine aléatoire `42` (résultat reproductible) |
| Week-end | moyenne multipliée par 0,5 |
| Colonnes | `date`, `heure`, `zone` (une ligne = une mission) |
| Volume | **2 082 missions** |

Répartition par zone : A = 581 (27,9 %), B = 516 (24,8 %), C = 432 (20,7 %), D = 318 (15,3 %), E = 235 (11,3 %).

## 3. Technologies

Python 3, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn (uniquement `mean_absolute_error`, pour vérifier le calcul du MAE). Développé pour Google Colab / Jupyter.

## 4. Architecture du projet

```
Mission_Forecasting_ING03/
├── data/
│   ├── missions.csv                  # données brutes fictives
│   ├── missions_clean.csv            # données nettoyées
│   ├── weekly_missions_all.csv       # agrégation hebdomadaire (toutes semaines)
│   ├── weekly_missions_complete.csv  # semaines complètes uniquement
│   ├── evaluation_previsions.csv     # résultats du backtesting
│   ├── comparaison_mae.csv           # MAE global et par zone
│   └── previsions_finales.csv        # prévisions du 07/12 au 13/12/2026
├── notebooks/
│   └── Mission_Forecasting_ING03.ipynb
├── graphs/
│   ├── missions_par_zone.png
│   ├── evolution_quotidienne.png
│   ├── comparaison_mae.png
│   └── previsions_par_zone.png
└── README.md
```

## 5. Méthodologie

### Nettoyage
Vérification des valeurs manquantes, des types, des zones autorisées et de la période, puis tri chronologique. Résultat : aucune ligne retirée.

**Doublons.** Il n'y a pas d'identifiant unique de mission. Deux lignes identiques (même date, heure et zone) peuvent être une saisie en double ou deux vraies missions à la même minute. Le notebook les **mesure** (8 lignes concernées, soit 4 répétitions, 0,19 % des missions) mais **ne les supprime pas**.

### Agrégation hebdomadaire
- Les semaines vont du **lundi au dimanche**.
- Les combinaisons jour/zone sans mission sont complétées avec **0** (sinon les totaux et moyennes seraient faussés).
- Deux semaines sont **partielles** et exclues des prévisions : 31/08 → 06/09 (6 jours observés) et 30/11 → 06/12 (1 jour observé).
- Il reste **12 semaines complètes** : du 07/09/2026 au 29/11/2026.

### Les deux méthodes (calculées séparément pour chaque zone)

| Méthode | Règle |
|---|---|
| **Naïve** | prévision = valeur de la dernière semaine complète |
| **MA4** | prévision = moyenne des 4 dernières semaines complètes |

Ce sont de simples formules statistiques : **il n'y a aucun entraînement**, ce ne sont pas des modèles de Machine Learning.

### Backtesting et MAE
- **Backtesting** : pour chacune des **4 dernières semaines complètes** (02/11, 09/11, 16/11, 23/11), on prévoit la semaine en n'utilisant que les semaines **strictement antérieures**, puis on compare à la valeur réelle. Il n'y a donc pas de fuite de données.
- **MAE** = moyenne des erreurs absolues `|réel − prévision|`, en nombre de missions par semaine. Le MAE global porte sur 20 points (4 semaines × 5 zones).

## 6. Résultats

### MAE (backtesting)

| Méthode | MAE global | Zone A | Zone B | Zone C | Zone D | Zone E |
|---|---|---|---|---|---|---|
| Naïve | **7,45** | 5,25 | 13,75 | 6,50 | 9,00 | 2,75 |
| MA4 | **5,60** | 6,00 | 8,75 | 3,75 | 6,06 | 3,44 |

**Méthode retenue : MA4** (MAE global le plus faible, 5,60 contre 7,45). Par zone, la Naïve fait mieux sur A et E ; la MA4 fait mieux sur B, C et D.

### Prévisions finales — semaine du 07/12/2026 au 13/12/2026

| Zone | Naïve | MA4 | **Prévision retenue (MA4)** | Arrondie |
|---|---|---|---|---|
| A | 37,0 | 44,75 | **44,75** | 45 |
| B | 34,0 | 39,25 | **39,25** | 39 |
| C | 40,0 | 34,25 | **34,25** | 34 |
| D | 29,0 | 24,75 | **24,75** | 25 |
| E | 16,0 | 17,00 | **17,00** | 17 |
| **Total** | 156,0 | 160,00 | **160,00** | 160 |

### Graphiques

![Missions par zone](graphs/missions_par_zone.png)

![Évolution quotidienne](graphs/evolution_quotidienne.png)

![Comparaison du MAE](graphs/comparaison_mae.png)

![Prévisions par zone](graphs/previsions_par_zone.png)

### Lecture de l'EDA
- Le week-end compte environ moitié moins de missions que la semaine (13,85 contre 26,49 par jour en moyenne, rapport 0,52), conformément à la génération.
- Aucune tendance nette n'apparaît sur la moyenne mobile 7 jours : c'est attendu, car les données sont stables par construction.

## 7. Limites et pistes d'amélioration

**Limites**
- Seulement **12 semaines complètes** et **4 semaines de test** : le classement des méthodes peut changer avec un autre échantillon, et l'avantage de la MA4 n'est pas démontré de façon robuste.
- Les données sont fictives et stables (pas de tendance ni de saisonnalité) ; sur des données réelles, les résultats seraient différents.
- Le backtesting mesure des prévisions **à une semaine**. La semaine cible (07/12) est **à deux semaines** de la dernière semaine complète (29/11), la semaine du 30/11 n'étant observée que sur un jour. L'erreur réelle à cet horizon peut être un peu plus grande que le MAE mesuré.
- Les prévisions sont des valeurs moyennes, sans intervalle d'incertitude.
- Les doublons ne peuvent pas être tranchés faute d'identifiant unique.

**Pistes d'amélioration**
- Ajouter un intervalle de prévision (à partir de l'écart-type des erreurs).
- Tester d'autres fenêtres (MA2, MA3, MA6) et une méthode saisonnière.
- Disposer de plus d'historique pour un backtesting plus robuste.

## 8. Installation et exécution

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
cd notebooks
jupyter notebook Mission_Forecasting_ING03.ipynb
```

Puis « Exécuter toutes les cellules » : le notebook charge `data/missions.csv` s'il existe, sinon le génère avec la graine 42, puis recrée tous les fichiers de `data/` et de `graphs/`.

Sur **Google Colab** : importer le notebook et l'exécuter de haut en bas ; les dossiers `data/` et `graphs/` sont créés à côté du notebook.
