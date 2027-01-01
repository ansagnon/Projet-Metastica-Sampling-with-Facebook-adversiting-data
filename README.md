# Projet Metastica – Échantillonnage à partir des données publicitaires Facebook

## 1. Présentation du projet

**Metastica** est un projet de recherche visant à explorer l'utilisation des données publicitaires de Facebook comme source alternative d'information pour l'estimation des populations à une échelle géographique fine, notamment au niveau des communes du Burkina Faso.

Le projet repose sur l'exploitation des estimations d'audience proposées par Facebook Ads afin de produire des informations démographiques et comportementales susceptibles de contribuer à l'amélioration des dispositifs d'échantillonnage statistique.

L'objectif est notamment d'explorer comment les données issues des plateformes numériques peuvent compléter les sources démographiques traditionnelles, particulièrement dans les zones où les données de population sont obsolètes, incomplètes ou difficiles à collecter.

## 2. Principe de fonctionnement

Lorsque vous souhaitez promouvoir une publication sur Facebook, la plateforme vous permet de définir précisément les caractéristiques de la population que vous souhaitez cibler.

Vous pouvez, par exemple, choisir de cibler :
- Des femmes âgées de 18 à 35 ans ;
- Résidant à Bobo-Dioulasso ;
- Utilisant un téléphone de type iPhone 14.

Une fois ces critères définis, Facebook fournit une estimation du nombre de personnes susceptibles d'être atteintes par votre publication.

Cette estimation constitue, a priori, une approximation du nombre d'utilisateurs de Facebook correspondant aux caractéristiques géographiques, démographiques et comportementales spécifiées.

**L'idée de Metastica est de récupérer ces estimations d'audience de manière programmatique, à l'aide de l'API Meta Marketing Graph, afin de constituer une base de données exploitable à des fins statistiques.**

À titre d'illustration, les informations recherchées pourraient prendre les formes suivantes :
- Nombre de femmes âgées de 18 à 35 ans résidant à Banfora ;
- Nombre d'hommes âgés de 25 à 45 ans résidant à Ouagadougou ;
Ces informations permettraient de constituer une source de données numériques désagrégées selon plusieurs critères de population.

## 3. Objectifs

- Automatiser l'extraction des estimations d'audience à partir de l'API Meta Marketing Graph.
- Constituer une base de données structurée et actualisable des audiences numériques par zone géographique et caractéristiques de population.
- Explorer le potentiel des données publicitaires pour l'estimation démographique à petite échelle géographique.
- Évaluer la représentativité et les limites des données issues des audiences numériques.
- Développer des méthodes mathématiques et statistiques d'inférence permettant de corriger les biais potentiels et d'améliorer les estimations de population.
- Exploiter les estimations produites pour contribuer à la conception de plans d'échantillonnage et d'enquêtes statistiques, notamment dans le secteur humanitaire.

## 4. Approche méthodologique

Le projet s'articule autour de cinq composantes principales :

1. **Extraction des données :** récupération automatisée des estimations d'audience via l'API Meta Marketing Graph, selon différents paramètres géographiques, démographiques et comportementaux.

2. **Gestion et structuration des données :** centralisation des informations extraites dans une base de données permettant leur historisation, leur comparaison et leur actualisation.

3. **Analyse exploratoire et statistique :** étude des distributions, de la couverture géographique, des relations entre les différentes caractéristiques de population et des éventuelles sources de biais.

4. **Inférence statistique et estimation démographique :** développement de méthodes mathématiques et statistiques permettant de tenir compte des limites intrinsèques aux données publicitaires numériques, de corriger les biais de sélection et de produire des estimations de population aussi fiables que possible.

5. **Application à l'échantillonnage :** exploitation des estimations obtenues pour améliorer la connaissance des populations cibles et contribuer à la conception de plans de sondage et d'enquêtes auprès des ménages.

## 5. Biais, limites et inférence statistique

Les données issues des audiences publicitaires de Facebook présentent certaines limites intrinsèques. Les utilisateurs de la plateforme ne constituent pas nécessairement un échantillon représentatif de la population résidente.

Les estimations peuvent notamment être influencées par :
- Les disparités d'accès à Internet ;
- Les différences de possession et d'utilisation des smartphones ;
- Les caractéristiques démographiques des utilisateurs ;
- Les habitudes d'utilisation des réseaux sociaux ;
- Les disparités géographiques de couverture numérique ;
- Les déplacements de population et les éventuelles imprécisions de localisation.

**Ces limites sont connues et constituent une dimension centrale de la démarche scientifique de Metastica.** Le projet ne considère pas les estimations d'audience publicitaire comme des mesures directes de la population réelle, mais comme des observations numériques indirectes susceptibles de fournir une information statistique complémentaire.

L'ambition est précisément de développer et de mobiliser des méthodes mathématiques et statistiques d'inférence, de correction et de calibration permettant de prendre en compte ces limites et les biais potentiels associés aux données.

La fiabilité des estimations finales devra être évaluée à partir de sources démographiques de référence et d'indicateurs statistiques adaptés, notamment pour mesurer l'incertitude des estimations produites.

## 6. Architecture technique

Les technologies initialement envisagées pour le développement du projet sont :

- **Python :** extraction, traitement et automatisation des données.
- **Django REST Framework :** développement du backend et gestion des API.
- **Meta Marketing Graph API :** source des estimations d'audience numérique.

## 7. Résultats attendus

- Une base de données structurée des estimations d'audience Facebook.
- Des processus automatisés d'extraction et de traitement des données.
- Des méthodes statistiques d'évaluation, de correction et de calibration des audiences numériques.
- Des estimations démographiques à l'échelle communale.
- Des indicateurs de qualité et d'incertitude associés aux estimations produites.
- Des données exploitables pour appuyer la conception de plans d'échantillonnage et les évaluations humanitaires.

## 8. État d'avancement

Contact : ansagnon10@gmail.com
