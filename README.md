# Analyse exploratoire des personnages Marvel et DC : visibilité, camp et représentation

**Équipe :** Yannis Kassy · Statistiques exploratoires · *17 décembre 2026*

**Jeu de données :** Personnages de bandes dessinées Marvel et DC (`super_heros`) ([fiche](catalogue/super_heros/FICHE.md))

## Question

Ce projet explore la structure des univers Marvel et DC à travers plus de 20 000 personnages de comics. Trois questions guident l’analyse : les personnages « gentils » cumulent-ils davantage d’apparitions que les « méchants » (et l’ancienneté explique-t-elle cet écart) ? La répartition des camps diffère-t-elle selon le sexe ? La part de personnages féminins a-t-elle progressé au fil des décennies de façon comparable chez Marvel et DC ?

## Jeu de données

Données collectées en 2014 par FiveThirtyEight à partir des wikis collaboratifs Marvel Wikia et DC Wikia (licence CC BY 4.0). Une ligne correspond à un personnage ; après nettoyage des colonnes très incomplètes (`yeux`, `cheveux`) et retrait des lignes sans nombre d’apparitions ou sans année de création, **21 146 personnages** (sur 23 272 bruts) ont été conservés.

## Reproduire l'analyse

```bash
git clone https://github.com/yanniskassy/stats-exploratoires-Kassy.git
cd stats-exploratoires-Kassy
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. **Les « gentils » apparaissent nettement plus que les « méchants », surtout chez les héros historiques :** médiane de **6** apparitions (moyenne **36,64**) pour les gentils contre **3** (moyenne **9,17**) pour les méchants (écart moyen **+27,48**, Welch $p = 1{,}07 \times 10^{-49}$, confirmé par Mann-Whitney). Toutefois, sur les créations récentes (`2001–2013`), la médiane devient identique (**4 vs 4**).
2. **Une association nette entre sexe et camp éditorial :** **50,6 %** des personnages féminins sont gentils (contre **33,8 %** chez les masculins, soit **+16,8 points**), tandis que **53,7 %** des personnages masculins sont méchants (contre **32,3 %** chez les féminins, soit **+21,4 points**) — test du khi-deux $\chi^2 = 612{,}13$, $p = 1{,}20 \times 10^{-133}$, $V$ de Cramér = **0,187**.
3. **Une progression réelle mais inachevée de la représentation féminine :** la part de personnages féminins passe de **10,7 %** dans les années 1940 à **32,4 %** dans les années 2000 (**31,5 %** sur 2010–2013), avec des trajectoires très proches chez DC (**33,7 %** en 2000) et Marvel (**31,6 %**), mais encore loin de la parité.

![Évolution de la part de personnages féminins par décennie et par univers](figures/part_femmes_decennie.png)

*La part de personnages féminins triple entre les années 1940 et les années 2000 chez Marvel comme chez DC, avant de plafonner autour de 30–33 %.*

## Limites

- **Biais de sélection des wikis collaboratifs :** les personnages majeurs sont bien mieux renseignés que les personnages secondaires ; le retrait des 9,1 % de fiches sans apparitions ou année accentue légèrement cet effet.
- **Aucune causalité :** les tests montrent des associations statistiques dans les choix éditoriaux, jamais un lien de cause à effet.
- **Variables absentes et données datées (2014) :** le rôle exact (tête d’affiche vs figurant) ou les changements de camp au fil du temps ne sont pas disponibles, et les évolutions postérieures à 2014 ne sont pas couvertes.

## Répartition du travail

Projet réalisé individuellement par **Yannis Kassy** (préparation des données, analyses univariées et bivariées, tests statistiques, rédaction des interprétations et du README).

## Usage de l'IA

Utilisation d’un assistant IA (Antigravity / Gemini) pour structurer la démarche pas à pas, obtenir de l’aide sur la syntaxe Python (`pandas`, `seaborn`, `scipy.stats`) et vérifier la conformité à la grille d’évaluation. Tout le code a été exécuté sur mon ordinateur, et l’ensemble des résultats et interprétations a été vérifié et rédigé par mes soins.

## Sources

- Données : FiveThirtyEight. *Comic Books Are Still Made By Men, For Men And About Men*, données `comic-characters`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Code : basé sur le modèle du cours et la documentation officielle de `pandas`, `seaborn` et `scipy.stats`.