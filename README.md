# Gurs — Mémoire d'un lieu

Parcours web historique avec une scène 3D consacrée au camp d'internement de Gurs (Pyrénées-Atlantiques), ouvert en 1939 et dissous en 1945.

## Lancer le site

Le site est statique : ouvrir `index.html` depuis un serveur HTTP local ou publier le dépôt avec GitHub Pages. La scène utilise Three.js 0.160.0 depuis jsDelivr ; une connexion internet est nécessaire pour charger la bibliothèque. La visite démarre directement en vue subjective, à l'entrée du camp, sur l'état de 1939.

Pour activer GitHub Pages : **Settings → Pages → Deploy from a branch → main → /(root)**.

## Commandes

- **W / Z** : avancer
- **S** : reculer
- **A / Q** : aller à gauche
- **D** : aller à droite
- **Maj** : accélérer
- **Clic dans la scène** : capturer la souris
- **Souris** : regarder autour de soi
- **Échap** : libérer la souris
- **Clic sur un repère historique** : ouvrir une fiche courte ; cliquer hors d'un repère pour capturer la souris
- **Sur mobile** : boutons directionnels et glissement du doigt pour regarder.

## Interface et ambiance

- Aucun panneau permanent, écran d'introduction ou sélecteur de périodes ne masque la scène.
- Les fiches historiques s'ouvrent uniquement au clic sur un point d'intérêt.
- Éclairage gris de ciel couvert et terrain humide avec flaques stylisées ; ces détails d'ambiance ne sont pas des relevés photographiques.
- Aucun personnage ni contenu sonore.

## Reconstruction 3D

La scène a été reconstruite à partir du plan de 1939 reproduit par les Archives départementales de la Creuse, du plan comparatif fourni dans cette conversation et des descriptions documentaires publiées par l'Amicale du camp de Gurs. Les centres des îlots et les principaux repères ont fait l'objet d'un premier recalage proportionnel sur la vue 1939 et sa barre graphique de 400 m. La lecture donne un facteur de travail d'environ 1,8 m par pixel sur la reproduction photographique ; la perspective, la résolution et les déformations du papier empêchent d'en faire un relevé géodésique.

- Organisation des treize îlots en deux rangées de part et d'autre de la route centrale, avec un espacement recalé sur le plan 1939 fourni.
- Déplacements bloqués par les volumes des baraques et des bâtiments de service, ainsi que par le périmètre extérieur ; l'entrée occidentale reste franchissable.
- Fils de clôture représentés par trois rangs de fil, chemins de desserte en terre, relief discret et flaques procédurales.
- Bâtiments de service dotés de volumes sobres et de toitures inclinées, à titre de restitution visuelle non architecturale.
- Échelle de travail en mètres.
- Dimensions publiées des îlots standards : 162 × 89 m.
- Dimensions publiées des baraques d'internés : 24 × 6 m, hauteur 2,50 m.
- Modèle architectural de baraque inspiré du type Adrian.
- Repères pour l'intendance, les hôpitaux, le poste de garde, le réservoir, le terrain de sports, l'îlot de représailles, le cimetière et le four à chaux.

## Précision historique

Le projet est une **reconstruction fondée sur des plans et des sources historiques**, avec une ambiance visuelle plus naturelle, mais pas encore un rendu photoréaliste ni une restitution exacte au mètre près. Les dimensions et l'ordre des îlots sont documentés ; les centres et équipements ont été recalés visuellement. La répartition des baraques à l'intérieur des îlots reste régulière et les contours de clôture sont encore schématiques : une numérisation individuelle sur un scan orthorectifié reste nécessaire. Les limites et divergences documentaires sont décrites dans [SOURCES.md](SOURCES.md).

## Sources

Voir [SOURCES.md](SOURCES.md) pour les liens, les mesures utilisées et les limites de précision.
