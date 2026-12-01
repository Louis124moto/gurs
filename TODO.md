# TODO — Gurs, reconstitution du camp en 1939

## Référence et règles
- Le plan photographié fourni dans la conversation est la référence pour la géométrie générale ; seule sa vue supérieure « Le camp de Gurs en 1939 » est utilisée.
- Les plans 1940, 1942 et 1944 ne doivent pas contaminer la scène 1939.
- Les mesures publiées dans SOURCES.md priment sur une estimation visuelle lorsqu'elles sont disponibles.
- Toute coordonnée lue sur la reproduction photographique reste une approximation ; ne jamais annoncer une précision cadastrale.
- Ne pas inventer de bâtiments, d'occupants, de sons ou d'événements historiques.
- Conserver le démarrage à l'entrée, la vue FPS, l'absence de personnages et l'absence de son.
- Travailler exclusivement sur main et vérifier les derniers commits avant toute modification.

## TODO de cette passe

### A. Recalage spatial
- [x] Reprendre l'échelle et les coordonnées depuis la barre graphique 0–200–400 m du plan fourni (calage visuel initial, environ 1,8 m par pixel sur la reproduction ; incertitude photographique conservée).
- [x] Replacer les treize îlots selon leurs centres relatifs visibles, avec la route centrale entre les deux rangées (premier recalage visuel ; implantation individuelle des baraques non numérisée).
- [x] Replacer les quartiers 1 à 4, les services, le terrain de sports, le réservoir, l'îlot de représailles, le cimetière et le four à chaux selon leur position relative sur la vue 1939.
- [x] Corriger l'emprise générale, l'ouverture occidentale et les principaux chevauchements entre services et îlots (périmètre encore schématique, à vectoriser précisément).
- [x] Documenter les hypothèses de conversion pixels/mètres et leurs incertitudes.

### B. Géométrie et ambiance
- [x] Améliorer les fils de clôture (segments jointifs, trois rangs) et conserver l'ouverture d'entrée.
- [x] Ajouter des chemins de desserte entre la route centrale et les rangées d'îlots ; tracés encore schématiques.
- [x] Ajouter un relief très léger et déterministe au terrain, des variations de texture et des flaques stylisées.
- [x] Donner aux bâtiments de service des volumes sobres avec toitures inclinées ; géométries illustratives, pas des relevés architecturaux.
- [ ] Améliorer les baraques avec détails extérieurs sobres compatibles avec les descriptions historiques ; éviter les détails non sourcés présentés comme certains.
- [ ] Améliorer lisibilité et placement des repères interactifs.

### C. Gameplay et fiabilité
- [x] Corriger la sélection des baraques instanciées : le clic identifie l'instance et affiche une fiche générique propre à cette baraque.
- [x] Ajouter collision contre les volumes de service, les limites et la clôture extérieure, avec entrée franchissable (clôtures internes d'îlots non bloquantes).
- [ ] Corriger la navigation souris/tactile pour éviter qu'un clic de sélection déclenche aussi la capture souris.
- [x] Ajouter un retour visuel discret par curseur interactif.
- [ ] Vérifier les commandes clavier et mobile, le retour à l'entrée et le redimensionnement.

### D. Vérifications et documentation
- [ ] Contrôler syntaxe HTML/JavaScript et les identifiants DOM.
- [ ] Vérifier les nombres d'îlots et de baraques générés et les dimensions des géométries.
- [ ] Vérifier les collisions et la cohérence des coordonnées par tests statiques.
- [ ] Tester le rendu dans un navigateur réel si l'environnement le permet ; ne pas prétendre l'avoir fait sinon.
- [ ] Mettre à jour README.md et SOURCES.md avec les changements et limites exactes.

## Déjà présent avant cette passe
- [x] Visite en vue subjective, période 1939, sans personnages ni son.
- [x] Treize îlots A à M et baraques de dimensions documentées (24 × 6 × 2,50 m).
- [x] Première passe de textures procédurales, lumière couverte et flaques.
- [x] Déplacements clavier/souris et commandes tactiles.
- [x] Fiches historiques contextuelles et bouton de retour à l'entrée.
- [x] Documentation des sources et des incertitudes historiques.

## Limites à conserver
- Le plan fourni est une photographie d'une reproduction imprimée, avec perspective et déformation ; le recalage visuel n'est pas un relevé géodésique.
- Les positions individuelles des baraques ne sont pas toutes mesurées à partir de coordonnées d'archive ; leur implantation dans chaque îlot reste un modèle régulier de reconstruction.
- Le navigateur et la performance sur les appareils de l'utilisateur ne sont pas validés depuis GitHub seul.


## Restant après cette passe
- [ ] Numériser chaque baraque, segment de clôture et contour d'îlot sur une image orthorectifiée ou un scan de meilleure qualité ; la répartition actuelle des baraques reste régulière.
- [ ] Vectoriser le périmètre historique irrégulier plutôt que le rectangle de travail actuel.
- [ ] Vérifier les positions des installations et quartiers avec une source cartographique plus précise ; les positions de la scène restent proportionnelles et approximatives.
- [ ] Ajouter les ouvertures de clôtures internes si leur position est confirmée par le plan ou une source complémentaire.
- [ ] Améliorer les détails extérieurs des baraques à partir de photographies datées de 1939, sans mélanger les états postérieurs.
- [ ] Effectuer un test visuel réel dans navigateur et mesurer les performances sur ordinateur et mobile.
