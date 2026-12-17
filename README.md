# Les films qui réussissent le test de Bechdel ont-ils moins de budget et rapportent-ils moins ?

**Équipe :** Meryem Lizoul (seule) · Statistiques exploratoires · 17/12/2026

**Jeu de données :** bechdel — Films et test de Bechdel ([fiche](catalogue/bechdel/FICHE.md))

## Question

Un film réussit le test de Bechdel s'il contient au moins deux personnages féminins nommés qui se parlent d'autre chose que d'un homme. J'ai voulu savoir si la réussite à ce test est liée à l'argent investi dans un film et à ce qu'il rapporte :

1. Un film qui passe le test a-t-il en général un budget moins élevé qu'un film qui l'échoue ?
2. Entre 1970 et 2013, la proportion de films qui passent le test a-t-elle progressé d'une décennie à l'autre ?
3. Rapporté à son budget, un film qui passe le test gagne-t-il autant qu'un film qui l'échoue ?

## Jeu de données

FiveThirtyEight, à partir de BechdelTest.com (résultat du test, saisi par des volontaires) et The-Numbers.com (budgets et recettes, en dollars de 2013), licence CC BY 4.0. Une ligne = un film sorti entre 1970 et 2013. 1 794 films au départ, **1 783 gardés** après la préparation (11 films sans recettes mondiales retirés, soit 0,6 %).

## Reproduire l'analyse

```bash
git clone https://github.com/meryemlizoul/stats-exploratoires-lizoul.git
cd stats-exploratoires-lizoul
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. **Les films qui passent le test ont un budget plus faible** : budget médian de 31,7 M USD contre 44,9 M USD pour ceux qui l'échouent. Le test de Welch sur log10(budget) est significatif (p = 2,4 × 10⁻⁷), confirmé par un test par permutation, mais l'effet est faible (d de Cohen = 0,25) et l'écart n'apparaît qu'à partir des années 1990.
2. **La part de films qui passent le test a progressé** de 26,4 % dans les années 1970 à 48,6 % dans les années 2000, avant de reculer à 44,8 % sur 2010-2013 (khi-deux : p = 6,7 × 10⁻⁵, V de Cramér = 0,12, lien faible).
3. **Le rendement est le même** : un film typique rapporte environ 2,7 fois son budget, que le film passe le test (2,7) ou non (2,6) ; aucune différence détectée (Mann-Whitney : p = 0,592). Ces films coûtent moins cher, mais rapportent autant par dollar investi.

![Budget selon la réussite au test](figures/budget_selon_test.png)

*Lecture :* la boîte des films qui passent le test (« oui ») est plus basse que celle des films qui l'échouent : budget médian de 31,7 contre 44,9 M USD. Les deux boîtes se recouvrent toutefois largement : le budget ne permet pas de deviner, film par film, s'il passe le test.

## Limites

- **Biais de sélection** : les films ne sont pas tirés au hasard. Ils ont été notés par des volontaires et ont un budget connu ; les films récents et grand public sont surreprésentés (47 % datent des années 2000, 3 % des années 1970).
- **Corrélation n'est pas causalité** : des variables absentes du fichier, comme le genre du film (action, science-fiction) ou le fait d'être une suite, peuvent expliquer à la fois un gros budget et l'échec au test. La décennie modifie déjà le lien budget–test (partie 4.5).
- **Significatif ne veut pas dire important** : avec 1 783 films, de petits écarts deviennent significatifs ; les tailles d'effet restent faibles (d = 0,25, V = 0,12).

## Répartition du travail

Projet réalisé seule : toutes les parties du notebook, le README et la relecture.

## Usage de l'IA 
Claude  a été utilisé pour m'expliquer les notions du cours (types de variables, lecture d'un Q-Q plot, choix entre Student, khi-deux et Mann-Whitney, taille de l'effet), compléter quelques cellules de code du modèle et corriger des erreurs. 

J'ai rédigé les interprétations moi meme à partir des sorties . J'ai choisi les questions, les décisions de préparation (suppression des 11 films, conservation des années 1970) et les conclusions.

## Sources

- Données : FiveThirtyEight. *The Dollar-And-Cents Case Against Hollywood's Exclusion of Women*, données `bechdel/movies.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Code repris : squelette du modèle de notebook fourni par le cours ; aucun code repris d'un autre site.
