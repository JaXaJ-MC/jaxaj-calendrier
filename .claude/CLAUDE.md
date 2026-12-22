# jaxaj-calendrier : consignes pour reprendre le projet

Service Node qui génère l'image (PNG ou SVG) du calendrier annuel du MC JaXaJ. À lire avec `README.md` (usage, adresses, configuration). Dépôt public `JaXaJ-MC/jaxaj-calendrier`. Il fait partie de l'outil de gestion (voir `jaxaj/jaxaj-infra/README.md`) mais vit hors du dossier `~/Projects/jaxaj/`. L'utilisateur l'a longtemps laissé de côté (« on n'y touche plus pour l'instant ») pour construire l'outil ; il n'a donc pas la même profondeur de tests que les applis Symfony.

## Architecture

- `serveur.js` : serveur HTTP (`/calendrier/…`), lecture de l'API publique des événements avec cache mémoire (clé = calendrier, année, jeton), rendu PNG avec resvg (`@resvg/resvg-js`), en-têtes de cache (`private` si jeton, sinon `public`). Ancien mode feuille Google (CSV) conservé quand `config.json` n'a pas de clé `evenements`.
- `calendrier.js` : tout le dessin du SVG (grille, week-ends, fériés, bandes, liseré, hachures, légende, titre) ; contient aussi la lecture de l'ancienne feuille et sa grammaire.
- `config.json` (non versionné, modèle `config.example.json`) : `evenements.url` / `defaut`, `hote`, `port`, `cacheSecondes`, `largeurPng`, `reglages`. Relu au démarrage seulement.
- `polices/` : Liberation Sans (mêmes métriques qu'Arial) pour que le PNG ne dépende pas des polices du serveur.
- `deploiement/` : scripts d'installation initiale historiques (utilisateur, Node, nginx). Le déploiement courant passe par la CI et `jaxaj-deployer calendrier`.
- Production : service systemd `calendrier-jaxaj` sur `127.0.0.1:8642`, Node 24 dans `/opt/node-v24.22.3-linux-x64` (le Node système est trop vieux), nginx (étape 70 de `jaxaj-infra`) envoie `/calendrier/` au service avec la zone `calendrier_jaxaj` (5 r/s, GET seulement).

## Décisions et options écartées

- **Aucun paramètre d'URL** n'est lu, hormis `?jeton=` pour un calendrier à adresse secrète (validé par expression régulière, transmis tel quel à l'API) : la présentation ne se règle que dans `config.json`.
- Le titre de l'image est **le titre du formulaire du calendrier + l'année**, sans préfixe ni cas particulier (les cas « club / béarn / euskadi » ont été supprimés : les calendriers de départ sont renommés « JaXaJ MC », « JaXaJ MC Béarn », « JaXaJ MC Euskadi » dans l'application).
- La légende donne les **noms complets** de l'annuaire, par ordre alphabétique ; la table `noms` (noms abrégés) est supprimée, la clé `noms` d'une vieille configuration est ignorée.
- Les couleurs viennent de la fiche de l'organisateur (héritage par « dépend de » calculé côté API) ; `reglages.couleurs` ne sert qu'à un organisateur sans couleur.
- **Rendez-vous mensuels : mêmes couleurs, hachures diagonales claires par-dessus** ; l'atténuation de couleur a été écartée (illisible). Les hachures ont été réglées deux fois (plus contrastées, puis un peu moins sur fonds sombres) : ne pas y retoucher sans regarder l'image sur fond clair et sombre.
- Les occurrences annulées sont écartées par l'image (l'API les renvoie avec le statut `annule`).
- Si l'API ne répond pas, la dernière version lue sert encore ; les 404 de l'API (calendrier inconnu ou mauvais jeton) deviennent des 404 qui listent les valeurs possibles, et ne sont pas mis en cache.
- Année acceptée : `2027`, `auto`, `suivante` ; chiffrée de deux ans avant à cinq ans après l'année en cours.

## Pièges

- Le serveur lit la **partie publique** de `jaxaj-api-evenements`, limitée en débit par nginx (5 r/s) : garder le cache ; ne jamais interroger l'API à chaque requête d'image.
- Modifier la sortie nécessite de regarder l'image : générer un PNG localement (`npm start`, puis ouvrir `/calendrier/2027/<calendrier>/calendrier.png`) plutôt que de supposer.
- `config.json` n'est pas dans le dépôt ; la CI le crée à partir de `config.example.json`. Le lien de la feuille de l'ancien mode donne accès en lecture : ne jamais le versionner.
- Node 24 : en local, `export PATH=~/.nvm/versions/node/v24.22.3/bin:$PATH` (le Node par défaut du Mac est trop ancien).

## Commandes

- `npm install`, `npm start` (port 8642), `npm test` (`node --test test/*.test.js`). Pour la source en local, mettre `evenements.url` à l'API locale (`http://127.0.0.1:8002/public` si lancée avec `php -S 127.0.0.1:8002 -t public` ; voir le CLAUDE.md de `jaxaj-api-evenements`).

## Règles de travail

- Français avec accents ; un paragraphe sur une seule ligne. Aucun secret ni donnée personnelle (dépôt public).
- **Demander avant de pousser** ; une poussée sur `main` déploie. Commits terminés par `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`, identité git `MaXo2`.

## État et suite

En production, lit les calendriers de `jaxaj-api-evenements`. Suite prévue côté outil (pas dans ce dépôt) : une **page web du calendrier** avec des liens d'inscription cliquables, puis les inscriptions. Cette image restera la version imprimable. Retrait possible de l'ancien mode feuille quand plus personne ne s'en sert.
