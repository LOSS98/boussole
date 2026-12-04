# Boussole : rapport de projet

Projet Flutter, thème « Investment Companion »
INSA Hauts-de-France, cycle ingénieur Informatique et Cybersécurité
Module « Compilation et développement d'applications mobiles », année 2025-2026
Auteur : Khalil MZOUGHI

Code source : https://github.com/LOSS98/boussole
Documents légaux publics : https://loss98.github.io/boussole/site/
Application sur l'App Store : https://apps.apple.com/us/app/boussole-learn-risk/id6835109118

---

## Table des matières

1. Concept, utilisateur cible et objectifs
2. Fonctionnalités prévues et réalisées
3. Écrans principaux
4. Architecture logicielle
5. Gestion des états
6. Persistance et modèle de données
7. Cache, invalidation et actualisation
8. API utilisées et données exploitées
9. Traitements et calculs métier
10. Animations
11. Scoring et recommandation
12. Tests
13. Publication sur l'App Store
14. Utilisation de l'intelligence artificielle
15. Difficultés rencontrées, limites et améliorations

---

## 1. Concept, utilisateur cible et objectifs

### 1.1 Le problème

Quand un débutant s'intéresse à l'investissement, il regarde presque toujours le rendement : « cette action a gagné 18 % cette année ». Il voit beaucoup moins le risque qui va avec. Les fortes baisses, l'irrégularité d'un cours et l'effet de la durée de détention sont des notions abstraites tant qu'on les lit dans un cours, mais elles deviennent évidentes dès qu'on les observe sur de vraies courbes. Le sujet demande d'ailleurs de faire apprendre par l'interaction avec les données plutôt que par un cours classique. Boussole part de cette idée.

### 1.2 L'utilisateur cible

Boussole s'adresse à un étudiant ou à un jeune actif de 18 à 30 ans, qui envisage d'investir de petites sommes dans des ETF, des actions ou des cryptomonnaies, sans formation financière. Cette personne apprécie les applications courtes et ludiques, dans l'esprit de Duolingo, et retient mieux ce qu'elle manipule que ce qu'elle lit.

### 1.3 Objectifs pédagogiques

Après quelques sessions, l'utilisateur doit pouvoir répondre à trois questions, chacune traitée par un module :

| Question | Module |
|---|---|
| Comment reconnaître un actif risqué en regardant son historique ? | Guess the curve (quiz) |
| Pourquoi la durée d'investissement change-t-elle la probabilité de perdre de l'argent ? | Risk clock |
| Que se passe-t-il si je vends dans la panique pendant une chute ? | Panic button |

L'application repose sur des données de marché réelles et sur un catalogue de 30 actifs : 10 actions, 10 ETF et 10 cryptomonnaies. Ce mélange est volontaire, car il couvre les trois familles qu'un débutant rencontre (le risque d'une entreprise seule, celui d'un panier diversifié, celui d'un actif très volatil) et il donne du sens aux indicateurs de risque.

Boussole ne demande aucun compte, ne se connecte à aucune banque et ne collecte aucune donnée. Aucune transaction réelle n'est possible, ce qui respecte le cadre du sujet. Chaque chiffre est présenté comme une donnée du passé et jamais comme une prévision.

### 1.4 Place par rapport aux pistes du sujet

Le sujet propose plusieurs idées d'application. Boussole emprunte surtout à Investment Companion pour la démarche pédagogique et à Risk Explorer pour les notions de volatilité, de baisse maximale et de stabilité. Le Risk clock s'approche d'un simulateur, puisqu'il rejoue toutes les dates de départ possibles. Les pistes du simulateur à versements réguliers et du score d'actif n'ont pas été retenues dans cette version (voir les sections 11 et 15).

---

## 2. Fonctionnalités prévues et réalisées

Le périmètre initial était celui de la proposition de projet remise avant le développement : un catalogue d'actifs avec favoris, trois modules d'apprentissage, des simulations sauvegardables et un fonctionnement hors ligne. Tout cela a été réalisé. Le développement a ajouté un glossaire, un thème sombre, l'affichage en euros et la gestion des documents légaux, ces deux derniers points s'étant révélés nécessaires pour la publication.

| Fonctionnalité | Statut | Commentaire |
|---|---|---|
| Catalogue de 30 actifs, recherche, filtre par type | Réalisé | Chargé depuis un fichier JSON embarqué, donc sans réseau |
| Fiche d'actif (courbe de 1 mois à 10 ans, indicateurs, explication) | Réalisé | Badge de risque, lecture de la date et du prix en touchant la courbe |
| Favoris | Réalisé | Persistés, avec animation |
| Quiz « Devine la courbe » | Réalisé | Score et série de jours, utilisable hors ligne |
| Risk clock | Réalisé | Curseur de 1 mois à 10 ans, histogramme animé |
| Panic button | Réalisé | Six krachs historiques, formulaire validé, comparaison avec l'inaction |
| Simulations sauvegardées | Réalisé | Liste, détail, suppression par balayage |
| Glossaire | Ajouté | Recherche, accès direct depuis chaque choix du Panic button |
| Affichage en euros | Ajouté | Conversion avec le taux de chaque date |
| Thème clair et sombre | Ajouté | |
| Documents légaux et acceptation | Ajouté | Imposé par l'App Store |
| Mode hors ligne | Réalisé | Voir la section 7 |
| Publication sur l'App Store | Ajouté | Voir la section 13 |
| Simulateur d'investissement mensuel | Non réalisé | Piste d'amélioration |
| Score d'actif explicable | Non réalisé | Piste d'amélioration |

---

## 3. Écrans principaux

Les captures ont été prises sur un simulateur d'iPhone avec des données réelles de Yahoo Finance. Les fichiers sont dans `docs/screenshots/` ; les versions aux formats de l'App Store sont dans `docs/store/screenshots/`.

| Écran | Fichier |
|---|---|
| Accueil et acceptation des documents légaux | `01_welcome.png` |
| Catalogue | `03_catalog.png` |
| Fiche d'un actif, indicateurs | `04_asset_detail.png`, `05_asset_detail_indicators.png` |
| Quiz, question puis réponse | `07_quiz_question.png`, `08_quiz_answer.png` |
| Risk clock et histogramme | `09_risk_clock.png`, `10_risk_clock_bars.png` |
| Panic button, réglage, partie, résultat | `11_panic_setup.png`, `12_panic_play.png`, `13_panic_result.png` |
| Simulations sauvegardées | `15_saved.png` |
| Réglages | `17_settings.png` |

*(Dans la version PDF ou Word remise, insérer ici ces images avec une légende par écran.)*

### Description des parcours

**Premier lancement.** L'écran d'accueil présente quatre points essentiels et les quatre documents légaux. Le bouton « Accepter et continuer » reste désactivé tant que la case « J'ai au moins 18 ans et j'ai lu et j'accepte » n'est pas cochée. L'acceptation est enregistrée avec la version des textes et la date. Si les textes changent, l'écran réapparaît.

**Explorer.** Le catalogue liste les 30 actifs, avec recherche par nom ou symbole, filtre par type et filtre des favoris. Un appui sur le cœur ajoute l'actif aux favoris. Un appui sur un actif ouvre sa fiche : courbe de prix, performance, volatilité, pire baisse, niveau de risque et explication adaptée au type d'actif (action, ETF ou cryptomonnaie). Un bandeau indique l'état des données (« Actualisation en cours » ou « Hors ligne : données du 6 oct. à 18:12 »).

**Quiz.** Une courbe anonyme d'un an, ramenée à 100 et sans axe ni nom, est affichée. L'utilisateur choisit parmi quatre actifs. La carte se retourne alors en 3D et révèle l'actif, ses dates, sa performance, sa volatilité et sa pire baisse. Une bonne réponse déclenche des confettis. Le quiz n'utilise que les historiques déjà en cache : au premier lancement, un bouton propose de télécharger les données de six actifs.

**Risk clock.** L'utilisateur choisit un actif puis règle, avec un curseur, une durée de détention de 1 mois à 10 ans. L'application affiche la probabilité historique de finir en perte après cette durée, accompagnée d'un histogramme de toutes les durées. Si l'historique est plus court que la durée choisie, la barre affiche « n/a » plutôt qu'un chiffre faux.

**Panic button.** L'utilisateur choisit l'un des six krachs et un montant fictif (obligatoire, numérique, entre 100 et 1 000 000). Il démarre au sommet précédant la chute avec tout investi. Chaque semaine, le vrai cours évolue et il décide : garder, tout vendre, acheter davantage (montant libre ou 5, 10, 25, 50 % de la mise) ou, une fois sorti du marché, rester en liquidités ou racheter. Le résultat compare son rendement à celui de l'inaction, indique la pire baisse du marché et le délai de récupération, et termine par une leçon qui dépend de ce qu'il a réellement fait.

---

## 4. Architecture logicielle

### 4.1 Vue d'ensemble

L'application suit une architecture en trois couches avec un sens de dépendance strict : la présentation dépend du domaine, la couche de données dépend du domaine, et le domaine ne dépend de rien.

```
 presentation  ──►  domain  ◄──  data
 (widgets et        (Dart pur :     (base Drift,
  providers          modèles et      source HTTP,
  Riverpod)          calculs)        repositories)
```

```mermaid
flowchart LR
  W[Widgets et écrans] -->|watch| P[Providers Riverpod]
  P -->|appellent| R[Repositories]
  P -->|calculent| D[Domain : calculs purs]
  R --> L[(Drift / SQLite)]
  R --> Y[API Yahoo Finance]
  L --- U[Tables utilisateur]
  L --- C[Tables de cache]
```

La couche **presentation** contient les écrans, les widgets, les providers et les contrôleurs Riverpod. Elle ne contient ni logique métier ni appel réseau. La couche **domain** contient les modèles et les fonctions de calcul, écrites en Dart pur : aucun import de Flutter, aucune entrée ou sortie. La couche **data** regroupe le stockage local (Drift), la source distante (HTTP) et les repositories, qui sont les seules classes que le reste de l'application utilise pour obtenir des données. Un dossier **core** rassemble les éléments transverses : thème, routeur, formateurs, widgets partagés, textes légaux.

### 4.2 Composants principaux

| Composant | Rôle |
|---|---|
| `MarketRepository` | Décide, pour chaque historique de prix, s'il vient du cache ou du réseau |
| `PriceCacheStore` et `UserStore` | Accès à la base : cache d'un côté, données de l'utilisateur de l'autre |
| `PriceSource` et `RatesSource` | Interfaces d'accès aux prix et aux taux ; `YahooFinanceSource` les implémente |
| `AssetAnalysis` | Regroupe performance, volatilité, pire baisse et niveau de risque d'un actif |
| `PanicSimulation` | Simulation immuable : unités détenues, liquidités et actions hebdomadaires |
| `QuizController`, `RiskClockController`, `PanicController` | État de chaque module |
| Routeur `go_router` | Navigation à cinq onglets (`StatefulShellRoute`) et redirection vers l'acceptation légale |

### 4.3 Organisation du code

```
lib/
  core/           config, glossaire, textes légaux, routeur, thème, widgets partagés
  domain/         models/ et calculations/
  data/           local/ (Drift), remote/ (Yahoo), repositories/
  presentation/   providers/, catalog/, asset_detail/, quiz/, risk_clock/,
                  panic/, glossary/, simulations/, settings/, legal/, shell/
assets/data/      catalog.json (30 actifs) et crash_*.json (6 krachs)
test/             domain/, data/, presentation/
```

### 4.4 Justification

Isoler le domaine de Flutter permet de tester chaque calcul seul, sans interface, et de présenter la logique métier comme de simples fonctions. Concentrer la décision entre cache et réseau dans `MarketRepository` évite que chaque écran définisse sa propre politique de téléchargement. Enfin, passer par les interfaces `PriceSource` et `RatesSource` rend le fournisseur de données remplaçable : si Yahoo change, il suffit d'écrire une nouvelle classe, et les tests peuvent injecter une fausse source.

Cette organisation répond aussi à une question classique sur le cycle de vie des widgets. Quand un widget est reconstruit, rien de coûteux ne se produit, parce que les calculs et les appels réseau vivent dans des providers, qui ne sont pas recréés par la reconstruction de l'interface.

---

## 5. Gestion des états

### 5.1 Choix de Riverpod

La gestion d'état repose sur Riverpod, pour trois raisons. D'abord, `AsyncValue` représente directement les trois situations d'une opération asynchrone (chargement, données, erreur), ce qui rend l'affichage cohérent partout. Ensuite, les providers se testent sans interface, ce qui permet de vérifier le comportement du cache sans lancer un seul widget. Enfin, l'état sort des widgets : il n'y a pas de `setState` dispersé ni de paramètres passés d'écran en écran.

### 5.2 Providers

| Provider | Type | Rôle |
|---|---|---|
| `catalogProvider` | `FutureProvider` | Les 30 actifs lus dans le JSON embarqué |
| `historyProvider((actif, granularité))` | `StreamProvider.family` | Émet l'historique en cache, puis la version actualisée |
| `usdEurRatesProvider` | `StreamProvider` | Taux de change pour l'affichage en euros |
| `chartRangeProvider` | `Notifier` | Période choisie sur la fiche |
| `assetViewProvider((actif, période))` | `Provider.family` | Historique découpé, converti si besoin, avec les indicateurs |
| `favoritesProvider`, `simulationsProvider` | `StreamProvider` | Vues en direct des tables utilisateur grâce au `watch` de Drift |
| `settingsProvider`, `legalProvider` | `AsyncNotifier` | Préférences et acceptation légale |
| `QuizController` | `AsyncNotifier` | Question en cours, réponse, score |
| `RiskClockController`, `PanicController` | `Notifier` | État de chaque simulation |

Les providers qui dépendent d'un paramètre utilisent `.family`, ce qui donne un état par actif et par période sans écrire de code supplémentaire.

### 5.3 États asynchrones

Pour une donnée de marché, les états possibles sont : initial, chargement, données à jour, données anciennes (hors ligne), actualisation en arrière-plan, erreur. La classe `HistoryStatus` (`fresh`, `refreshing`, `stale`) porte les trois états liés aux données, tandis que `AsyncLoading` et `AsyncError` portent les autres. Les nouvelles tentatives automatiques sont désactivées : l'utilisateur décide lui-même avec le bouton « Réessayer », ce qui évite de marteler un service externe en cas de panne.

### 5.4 États métier

| Module | États |
|---|---|
| Catalogue | favori ou non ; liste de favoris vide ou remplie |
| Quiz | question affichée, réponse choisie, réponse révélée (juste ou fausse) ; série en cours ou interrompue ; données insuffisantes |
| Risk clock | aucun actif choisi, calcul en cours, résultat affiché, résultat sauvegardé |
| Panic button | non configuré, partie en cours (semaine N), partie terminée, résultat sauvegardé |
| Légal | inconnu (écran d'attente), non accepté, accepté |

### 5.5 État éphémère et état persistant

Ce qui n'a de sens que pendant une session (la question du quiz en cours, une partie de Panic, la période affichée) vit dans Riverpod et disparaît avec l'application. Ce qui doit survivre (favoris, simulations enregistrées, score, préférences, acceptation légale) est écrit dans la base de données.

---

## 6. Persistance et modèle de données

### 6.1 Choix de SQLite avec Drift

La persistance utilise SQLite, accédée par Drift. Ce choix s'explique par la nature des données. Les historiques de prix représentent des milliers de lignes qu'il faut interroger par symbole et par date, ce qui convient mal à un stockage clé-valeur comme `SharedPreferences`. Drift apporte en plus des requêtes typées, vérifiées à la compilation, des flux réactifs (`watch`) qui rafraîchissent l'interface quand la base change, et une base en mémoire pour les tests.

La base est organisée en deux groupes de tables volontairement séparés : ce qui est précieux pour l'utilisateur et ne doit jamais être perdu, et ce qui n'est qu'une copie de données distantes qu'on peut retélécharger. Cette séparation permet par exemple d'effacer le cache sans toucher aux favoris.

### 6.2 Données de l'utilisateur

| Table | Colonnes | Contenu |
|---|---|---|
| `favorites` | `symbol` (clé), `added_at` | Actifs favoris |
| `simulations` | `id` (clé auto), `kind` (`riskClock` ou `panic`), `title`, `payload` (JSON), `created_at` | Résultats sauvegardés |
| `quiz_stats_rows` | `id` (toujours 1), `correct`, `answered`, `streak`, `best_streak`, `last_played` | Score et série quotidienne |
| `preferences` | `key` (clé), `value` | `themeMode`, `currency`, `legalVersion`, `legalAcceptedAt` |

### 6.3 Cache de l'API

| Table | Colonnes | Contenu |
|---|---|---|
| `cached_prices` | `symbol`, `granularity` (`daily` ou `weekly`), `date`, `close` ; clé composée des trois premières | Un enregistrement par point de prix. Le taux USD/EUR est stocké sous le pseudo-symbole `FX:USD-EUR` |
| `cache_meta` | `symbol`, `granularity` (clé), `fetched_at` | Date du dernier téléchargement |

Le champ `payload` des simulations est un JSON de couples libellé-valeur : il permet d'enregistrer deux types de résultats très différents dans une seule table, sans multiplier les colonnes.

### 6.4 Ce qui n'est pas stocké

Aucun compte, aucune adresse e-mail, aucun identifiant, aucune mesure d'audience. Toutes les données restent sur l'appareil. L'option « Supprimer toutes mes données » dans les réglages vide l'ensemble des tables.

---

## 7. Cache, invalidation et actualisation

### 7.1 Principe

`MarketRepository` est le seul endroit qui sait si une donnée provient du cache ou du réseau. Pour chaque couple symbole et granularité, il applique l'algorithme suivant :

```
lire le cache et la date de téléchargement
si le cache est frais (quotidien : moins de 24 h, hebdomadaire : moins de 7 jours)
   et que l'actualisation n'est pas forcée
      émettre le cache (statut fresh), sans appel réseau
sinon
   si le cache n'est pas vide : émettre le cache (statut refreshing)
   essayer
      télécharger seulement la partie manquante, depuis la dernière date en cache
      fusionner dans le cache (insertion ou mise à jour par date)
      mettre à jour la date de téléchargement
      émettre les données fusionnées (statut fresh)
   en cas d'échec
      si le cache est vide : émettre une erreur (bouton Réessayer)
      sinon : émettre le cache (statut stale) avec un message d'erreur
```

### 7.2 Durées de validité

| Granularité | Durée | Utilisée pour |
|---|---|---|
| Quotidienne | 24 heures | Périodes 1 mois et 3 mois, taux de change |
| Hebdomadaire | 7 jours | Périodes 6 mois à 10 ans, quiz, Risk clock |

Ces durées suivent le rythme de renouvellement des données : un point quotidien change chaque jour, un point hebdomadaire une fois par semaine. Interroger plus souvent n'apporterait aucune information nouvelle et ne ferait que charger inutilement le fournisseur.

### 7.3 Téléchargement incrémental

Lorsqu'un cache existe déjà, la requête demande seulement la partie manquante, avec `period1` égal à la dernière date en cache moins sept jours et `period2` égal à demain. La marge de sept jours permet de corriger le dernier point, qui peut avoir été modifié depuis. Le morceau reçu est ensuite fusionné par date dans la base. Le sujet demandait explicitement de ne pas télécharger plusieurs fois les mêmes historiques ; cette stratégie y répond, et son effet sur le volume transféré est important pour les séries de dix ans.

### 7.4 Actualisation

Quatre mécanismes coexistent. L'expiration par le temps déclenche l'actualisation lors de l'ouverture d'une fiche dont le cache est périmé. L'actualisation en arrière-plan affiche tout de suite les données connues puis les remplace, ce qui garde l'application fluide (c'est le principe *stale-while-revalidate*). Un bouton d'actualisation sur la fiche permet de forcer le téléchargement. Enfin, les réglages permettent d'effacer les prix téléchargés, sans toucher aux données de l'utilisateur.

Deux modules suivent une règle particulière. Le quiz n'utilise que le cache : il ne déclenche jamais de téléchargement tout seul, et propose un bouton explicite lorsqu'il manque de données. Le Panic button utilise des données embarquées dans l'application, donc il n'a besoin ni de réseau ni de cache.

### 7.5 Fonctionnement hors ligne

Après une fermeture complète de l'application et une coupure du réseau, les favoris, les simulations, le score et la série restent disponibles, car ils sont en base locale. Les fiches déjà visitées s'affichent avec un bandeau indiquant la date et l'heure de la dernière actualisation (« Hors ligne : données du 3 nov. à 15:02 »), comme le demande le sujet. Le quiz construit ses questions à partir du cache hebdomadaire et le Panic button est entièrement utilisable. Seul un actif jamais téléchargé affiche une erreur avec un bouton « Réessayer ».

Les tests du dépôt (section 12) vérifient ces comportements avec une fausse API.

---

## 8. API utilisées et données exploitées

### 8.1 Yahoo Finance, sans clé

L'application utilise une seule API externe : le point d'accès *chart* de Yahoo Finance. Il ne demande ni clé ni compte.

```
GET https://query1.finance.yahoo.com/v8/finance/chart/{SYMBOLE}?interval={1d|1wk}&range={1y|10y}
GET https://query1.finance.yahoo.com/v8/finance/chart/{SYMBOLE}?interval=...&period1={unix}&period2={unix}
```

| Usage | Symbole | Intervalle et étendue | Sert à |
|---|---|---|---|
| Actions et ETF | `AAPL`, `SPY`, `VT`… | hebdomadaire sur 10 ans | Fiche de 6 mois à 10 ans, quiz, Risk clock |
| Actions et ETF | idem | quotidien sur 1 an | Fiche 1 mois et 3 mois |
| Cryptomonnaies | `BTC-USD`, `ETH-USD`… | idem | idem |
| Taux de change | `EURUSD=X` (dollars pour 1 euro) | quotidien sur 10 ans | Affichage en euros, avec l'inverse du taux |

La méthode `YahooFinanceSource.parse` transforme le JSON reçu (les listes `timestamp` et `indicators.quote[0].close`) en objets `PricePoint`, composés d'une date et d'une clôture. Les clôtures nulles sont ignorées et il ne reste qu'un point par date. Les erreurs (absence de connexion, délai dépassé, code HTTP 429, symbole sans données) sont converties en une `ApiException` portant un message lisible.

### 8.2 Pourquoi ce choix

Les fournisseurs proposés en annexe du sujet exigent une clé ou limitent fortement leur offre gratuite. Or une clé placée dans une application publiée peut être extraite par n'importe qui. Un point d'accès sans clé simplifie la démonstration, la publication et la protection de la vie privée. Le prix à payer est la stabilité : ce point d'accès n'est ni officiel ni documenté et peut changer ou limiter les requêtes. C'est la raison pour laquelle la source est isolée derrière une interface et pourquoi le cache permet de continuer à fonctionner en cas de panne.

### 8.3 Données embarquées

| Fichier | Contenu |
|---|---|
| `assets/data/catalog.json` | Les 30 actifs : symbole, nom, type, description pédagogique |
| `assets/data/crash_*.json` | Les clôtures hebdomadaires réelles de six krachs, téléchargées une fois depuis le même service |

| Krach | Actif | Période | Semaines | Pire baisse |
|---|---|---|---|---|
| Covid 2020 | S&P 500 (`SPY`) | février à décembre 2020 | 47 | environ 32 % |
| Crise financière 2008 | S&P 500 (`SPY`) | octobre 2007 à décembre 2009 | 117 | environ 56 % |
| Bulle internet 2000 | Nasdaq 100 (`QQQ`) | mars 2000 à décembre 2002 | 148 | environ 83 % |
| Hiver crypto 2018 | Bitcoin (`BTC-USD`) | décembre 2017 à avril 2019 | 69 | environ 83 % |
| Hiver crypto 2022 | Bitcoin (`BTC-USD`) | novembre 2021 à décembre 2022 | 61 | environ 75 % |
| Choc douanier 2025 | S&P 500 (`SPY`) | février à août 2025 | 28 | environ 16 % |

Embarquer ces séries rend le Panic button reproductible et utilisable sans réseau.

### 8.4 Cours bruts et cours ajustés

Les prix utilisés sont des clôtures brutes, non corrigées des dividendes ni des divisions d'actions. Cette approche, que le sujet autorise pour un exercice pédagogique à condition d'en préciser les limites, peut sous-estimer la performance des actifs qui versent beaucoup de dividendes (une action comme Coca-Cola, par exemple) et fausser une série lors d'une division d'action. L'application l'indique dans son glossaire (« cours bruts et ajustés »).

---

## 9. Traitements et calculs métier

Tous les calculs sont écrits comme des fonctions pures dans `lib/domain/calculations/`. Ils ne dépendent ni de Flutter ni de la base, et chacun est testé avec ses cas limites.

### 9.1 Formules

La **performance** entre deux prix est `(prix final − prix initial) / prix initial`.

Le **rendement périodique** à la date t est `r(t) = p(t) / p(t−1) − 1`.

La **volatilité annualisée** est l'écart-type d'échantillon des rendements périodiques multiplié par la racine du nombre de périodes par an : `σ = écart-type(r) × √(périodes par an)`. Ce nombre (environ 252 jours de bourse ou 52 semaines) est déduit des dates elles-mêmes, ce qui permet d'utiliser la même fonction pour des données quotidiennes et hebdomadaires.

Le **drawdown maximal** est la plus forte baisse entre un sommet et le point bas qui le suit : `min sur t de (p(t) − sommet(t)) / sommet(t)`, où `sommet(t)` est le plus haut prix atteint jusqu'à t. La fonction renvoie aussi le sommet, le creux et l'indice de récupération, c'est-à-dire la première date où l'ancien sommet est retrouvé.

La **probabilité de perte** pour une durée de N mois se calcule en prenant chaque date de départ possible de l'historique. Le prix d'arrivée est le premier prix à partir de la date de départ augmentée de N mois. La probabilité est la part des fenêtres où le prix d'arrivée est inférieur au prix de départ.

La **série du quiz** est le nombre de jours consécutifs comportant au moins une bonne réponse.

### 9.2 Exemple de référence

L'annexe A du sujet donne la série 100, 110, 125, 115, 90, 105. Son sommet est 125 et son creux suivant est 90, d'où un drawdown de (90 − 125) / 125 = −28 %. Ce cas est un test unitaire.

### 9.3 Cas limites

| Calcul | Cas traités |
|---|---|
| Performance | prix initial nul ou négatif : résultat absent |
| Volatilité | moins de deux rendements : résultat absent ; prix précédent nul ignoré |
| Drawdown | liste vide ou point unique : résultat absent ; prix nuls ignorés ; sommet jamais retrouvé : pas de date de récupération |
| Probabilité de perte | durée plus longue que l'historique : résultat absent (affiché « n/a ») ; historique vide ; durée invalide |
| Simulation Panic | montant nul ou négatif, moins de deux prix, premier prix nul : refusés ; action non disponible : exception ; avancer une partie terminée : sans effet |
| Série | même jour, jour suivant, interruption, mauvaise réponse |

### 9.4 Niveau de risque

Le niveau de risque classe la volatilité annualisée : en dessous de 12 %, risque faible ; en dessous de 25 %, modéré ; en dessous de 45 %, élevé ; au-delà, très élevé. Ces seuils sont un repère pédagogique, pas une notation officielle, et le badge précise la période sur laquelle il a été mesuré.

### 9.5 La simulation du Panic button

Une partie est un objet immuable qui contient un nombre d'unités détenues et des liquidités. À chaque semaine, une action produit une nouvelle partie : garder ne change rien, vendre transforme toutes les unités en liquidités au cours de la semaine, acheter convertit des liquidités en unités, racheter fait de même après une vente. Une partie « ne rien faire » est calculée en parallèle sur la même série.

Le résultat compare des **rendements en pourcentage** et non des valeurs finales. La raison est que racheter ajoute de l'argent : une valeur finale plus élevée peut simplement venir du fait qu'on a investi davantage, ce qui ne dit rien sur la qualité de la décision. Un test vérifie ce point.

---

## 10. Animations

Le sujet demande au moins trois animations, dont deux codées. Boussole en contient six codées à la main et une fournie par Flutter. Chacune sert à faire apparaître une information au bon moment, pas à décorer l'écran.

| Animation | Où | Implémentation | Intérêt |
|---|---|---|---|
| Retournement 3D d'une carte | Quiz | `AnimationController`, `AnimatedBuilder` et `Matrix4.rotateY` (`flip_card.dart`) | Marque le passage de « deviner » à « comprendre » |
| Tracé progressif de la courbe | Résultat du Panic | `CustomPainter` piloté par une valeur de 0 à 1 et `PathMetric.extractPath` (`drawn_line_chart.dart`) | La chute et le rebond se déroulent comme en temps réel |
| Compteur du résultat | Résultat du Panic | `TweenAnimationBuilder`, couleur selon le signe (`animated_counter.dart`) | Rend l'écart entre tenir et vendre tangible |
| Barres de l'histogramme | Risk clock | `TweenAnimationBuilder` sur la hauteur de chaque barre et sur le grand pourcentage | Montre la probabilité de perte qui diminue avec la durée |
| Confettis | Quiz, bonne réponse | `CustomPainter` à particules soumises à la gravité (`confetti.dart`) | Récompense la régularité |
| Rebond du cœur | Catalogue et fiche | `AnimationController` et `TweenSequence` d'échelle (`favorite_button.dart`) | Retour visuel à l'ajout d'un favori |
| Transition `Hero` | Catalogue vers fiche | Widget `Hero` de Flutter sur la pastille de l'actif | Continuité visuelle entre deux écrans |

Les courbes de prix et celle du quiz utilisent la bibliothèque `fl_chart`. Le graphique animé du portefeuille est dessiné directement avec un `CustomPainter`, car il fallait contrôler le tracé progressif.

---

## 11. Scoring et recommandation

Boussole ne propose ni score global, ni classement, ni recommandation d'achat. Ce choix est volontaire. Une recommandation s'apparenterait à du conseil en investissement, ce que l'application exclut explicitement dans ses documents légaux, et il serait difficile de la justifier honnêtement à partir d'un seul historique de prix.

L'application propose à la place des indicateurs explicables : performance, volatilité, pire baisse et niveau de risque à quatre classes. L'utilisateur peut comprendre d'où vient chaque chiffre, grâce au glossaire et aux phrases d'explication de la fiche. Chaque indicateur est suivi de la mention « Cela décrit le passé. Ce n'est pas une prédiction. »

Un score de type Nutri-Score, combinant performance, stabilité, pire baisse et diversification avec des pondérations documentées, reste une piste d'amélioration (section 15).

---

## 12. Tests

La suite compte **63 tests, tous réussis**, et l'analyse statique (`flutter analyze`) ne signale aucun problème. Les tests se lancent avec `flutter test`.

| Fichier | Ce qui est vérifié |
|---|---|
| `test/domain/calculations_test.dart` | performance, drawdown (exemple du sujet à −28 %, récupération, liste vide, point unique, prix nul), volatilité, probabilité de perte, base 100, rééchantillonnage hebdomadaire, conversion en euros |
| `test/domain/panic_simulation_test.dart` | garder équivaut à la référence, vendre au plus bas, acheter pendant la baisse, racheter, montant choisi, comparaison en rendements, actions et départs invalides, rejeu d'une série |
| `test/domain/streak_test.dart` | règles de la série quotidienne |
| `test/domain/crash_scenarios_test.dart` | chaque fichier de krach est valide et contient une baisse d'au moins 15 % |
| `test/domain/legal_test.dart` | les documents légaux existent et ne sont pas vides |
| `test/domain/glossary_test.dart` | identifiants uniques, entrées renseignées, chaque action du Panic expliquée |
| `test/data/market_repository_test.dart` | premier téléchargement, absence d'appel réseau quand le cache est récent, fraîcheur quotidienne et hebdomadaire, actualisation et fusion (le paramètre `since` est transmis), données anciennes hors ligne, erreur sans cache, actualisation forcée |
| `test/data/yahoo_source_test.dart` | analyse du JSON de Yahoo, valeurs nulles, doublons, erreurs d'API, correspondance des symboles |
| `test/presentation/widgets_test.dart` | vue d'erreur avec bouton « Réessayer » fonctionnel, tuile de statistique |

La stratégie de test suit l'architecture. Le domaine, qui concentre la logique, est le plus testé, avec ses cas limites. Le cache est testé avec une fausse API injectée grâce à l'interface `PriceSource` et avec une base en mémoire : c'est précisément ce que l'abstraction de la source de données rend possible. Les données embarquées sont elles aussi testées, de sorte qu'un fichier de krach corrompu ferait échouer la suite. Les tests de widgets sont peu nombreux (deux) : la logique ayant été placée dans le domaine et les providers, il y a peu de comportement à vérifier dans les widgets eux-mêmes.

Les parcours complets ont été vérifiés manuellement sur simulateur, notamment pour produire les captures du rapport et de l'App Store.

---

## 13. Publication sur l'App Store

Le projet a été mené au-delà de la livraison scolaire : l'application a été préparée pour une diffusion publique.

### 13.1 App Store

Boussole est **disponible sur l'App Store** sous le nom « Boussole: Learn Risk » (https://apps.apple.com/us/app/boussole-learn-risk/id6835109118). L'identifiant de l'application est `com.boussole.boussole` et la signature est automatique, avec un compte développeur personnel. La version de production a été construite avec `flutter build ipa --release` puis envoyée depuis Xcode. La fiche App Store Connect a ensuite été complétée : captures aux formats 6,9 et 6,3 pouces, description, mots-clés, catégorie et notes à l'intention de l'équipe de validation.

Pour satisfaire aux exigences d'Apple, l'application embarque un manifeste de confidentialité (`PrivacyInfo.xcprivacy`) qui déclare l'absence de suivi et de collecte, et indique qu'elle n'utilise pas de chiffrement soumis à déclaration. L'écran de lancement par défaut de Flutter a été remplacé par le logo de l'application. Lors de la validation, Apple a demandé des informations complémentaires (directive 2.1) : les réponses ont précisé la finalité de l'application, l'absence de compte et le seul service externe utilisé, Yahoo Finance.

### 13.2 Aspects légaux et vie privée

L'App Store exige une politique de confidentialité accessible par une adresse web publique. Le projet publie donc ses quatre documents sur un site GitHub Pages, généré par `tool/generate_legal_site.dart` à partir des mêmes textes que ceux de l'application, afin de n'avoir qu'une seule source.

| Document | Contenu |
|---|---|
| Conditions d'utilisation | Objet, projet pédagogique, âge minimal de 18 ans, usage acceptable, données tierces, absence de garantie, droit applicable (droit français) |
| Avertissement financier | Information uniquement, le passé ne prédit pas l'avenir, simulations fictives, avertissement sur le risque, aucune responsabilité en cas de perte |
| Politique de confidentialité | Responsable du traitement, données conservées sur l'appareil, requêtes envoyées à Yahoo Finance (adresse IP et symbole), droits RGPD, CNIL, mineurs |
| Mentions légales | Éditeur, contexte académique, droits d'auteur, crédits |

L'acceptation est obligatoire au premier lancement et redemandée si la version des textes change. Le routeur interdit l'accès aux autres écrans tant que la version en vigueur n'est pas acceptée. Ces textes sont un modèle soigné pour un projet scolaire : une exploitation commerciale demanderait une relecture par un juriste.

---

## 14. Utilisation de l'intelligence artificielle

J'ai utilisé un assistant d'intelligence artificielle (Claude, d'Anthropic) au cours du projet. Cette section précise à quoi il m'a servi et quelle part du travail est restée la mienne.

### 14.1 Usages

**Rédaction des documents légaux.** L'IA a servi à rédiger les premières versions des conditions d'utilisation, de l'avertissement financier, de la politique de confidentialité et des mentions légales, nécessaires à la publication sur l'App Store. C'est un domaine que je ne maîtrisais pas et qui est loin du cœur du sujet.

**Réflexion sur le projet.** Je m'en suis servi pour confronter mes idées : comparaison des pistes du sujet, choix des trois modules, sélection des krachs historiques, composition du catalogue, définition des seuils de risque.

**Propositions de design.** L'IA a proposé des pistes pour l'interface, le thème, les animations et l'écran de lancement. J'ai choisi et ajusté.

**Écriture du code.** Elle m'a permis de coder plus vite, surtout pour les parties répétitives (modèles, providers, écrans), pour la configuration de la signature iOS et pour le générateur du site légal.

**Publication.** Elle m'a guidé étape par étape dans App Store Connect, et m'a aidé à rédiger les fiches et les réponses à la validation d'Apple.

### 14.2 Ce que l'IA ne remplace pas

L'IA ne m'a pas remplacé : elle m'a accompagné. Cela se voit d'abord sur les tests. Elle m'a aidé à définir ce qu'il fallait tester (les cas limites d'un calcul, les comportements attendus du cache, l'exemple du sujet) et à les écrire, mais ces tests servent de garde-fou précisément parce qu'ils fixent le comportement que je veux, et non celui que le code a par hasard.

Les décisions de conception m'appartiennent : le choix de Riverpod, de Drift, d'une API unique sans clé, de la comparaison en rendements, l'absence de recommandation. Elles sont justifiées dans ce rapport et je suis en mesure de les défendre en soutenance. Enfin, il m'a fallu relire, exécuter et vérifier ce qui était produit, ce qui a fait ressortir des erreurs que seule une exécution réelle révèle, comme les dimensions de captures refusées par l'App Store.

### 14.3 Précautions

Du code produit avec une aide n'a de valeur que si on le comprend. J'ai donc veillé à pouvoir expliquer chaque couche, le cycle de vie des états et la stratégie de cache. Les textes légaux et les explications financières peuvent contenir des erreurs : l'application les présente comme éducatifs et indique qu'elle reflète ma compréhension personnelle, fondée sur mon expérience et mes recherches.

---

## 15. Difficultés rencontrées, limites et améliorations

### 15.1 Difficultés

La principale difficulté est venue de la source de données. Le point d'accès de Yahoo n'est pas documenté et son comportement peut varier. J'ai répondu en l'isolant derrière une interface, en convertissant ses erreurs en messages lisibles et en m'appuyant sur le cache pour que l'application continue de fonctionner quand il ne répond pas.

La deuxième difficulté a été de rendre le Panic button honnête. Comparer la valeur finale d'un utilisateur qui a racheté des parts à celle d'un utilisateur qui n'a rien fait n'a pas de sens, puisque le premier a investi plus. Le passage à une comparaison en rendements a corrigé cela.

Les historiques courts de certaines cryptomonnaies (DOT, AVAX) ont posé un problème de présentation : il fallait afficher « n/a » plutôt qu'un pourcentage calculé sur une durée qu'elles n'ont jamais connue.

Enfin, la publication a demandé son propre travail : captures refusées par App Store Connect pour des dimensions incorrectes, envoi bloqué par un contrat Apple non activé, et un site GitHub Pages qui ne peut être servi que depuis la racine ou depuis `docs/`.

### 15.2 Limites

L'API utilisée n'est pas officielle et peut cesser de fonctionner ou limiter les requêtes. L'application montre alors les données en cache avec un bandeau explicite.

Les prix sont bruts, non ajustés des dividendes ni des divisions, ce qui peut sous-estimer certaines performances.

Les simulations ignorent les frais, les impôts, les écarts entre prix d'achat et de vente et la liquidité. Les décisions sont hebdomadaires et prises au cours de clôture.

La probabilité de perte est calculée à partir de fenêtres qui se chevauchent sur un seul historique : c'est une illustration, pas une prévision statistique.

L'application n'existe qu'en anglais, et ses explications reflètent ma compréhension personnelle de la finance.

### 15.3 Améliorations possibles

Un second fournisseur de données servirait de secours (l'interface le permet déjà). Un simulateur d'investissement mensuel répondrait à la question « et si j'avais investi 50 € par mois ». Un score d'actif explicable, avec des critères et des pondérations documentés, compléterait les indicateurs. D'autres scénarios de krach enrichiraient le Panic button. L'application pourrait être traduite en français. Enfin, une chaîne d'intégration continue lancerait automatiquement les tests et l'analyse à chaque modification.

---

© 2026 Khalil MZOUGHI. Projet scolaire, INSA Hauts-de-France. Usage éducatif uniquement, pas de conseil en investissement.
