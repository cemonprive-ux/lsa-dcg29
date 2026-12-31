# Règles du dépôt lsa-dcg29

## Tests en ligne : surveillance renforcée (règle de l'auteur, 17/12/2026)

Tout test ou évaluation en ligne proposé aux élèves depuis cette application (carte de la rubrique Tests qui ouvre un
serveur de test Cloudflare, ou évaluation intégrée à une page du site) applique la surveillance renforcée, sans la redemander :

- module unique `surveillance.js` (référence : projet claude.ai « Web-app BTS SIO », `sio-server/src/surveillance.js`
  et `SURVEILLANCE.md` ; aussi dans les compétences « test-anglais-en-ligne-sio » et « test-co-en-ligne »,
  dossier `references/`), inclus avant le script de la page élève ;
- plein écran demandé au clic « Commencer le test » ;
- quatre incidents enregistrés (heure, durée, nature) et envoyés aussitôt à l'enseignant : page quittée, perte de focus
  (autre fenêtre ou application touchée), fenêtre réduite (écran partagé, fenêtre flottante), sortie du plein écran ;
- question masquée par l'écran « Test en pause » pendant l'incident ;
- à chaque incident, message **en rouge** : « … ce problème vient d'être signalé à votre enseignant », puis bandeau rouge
  permanent « Incident signalé à l'enseignant : <nature> · N incidents au total » ;
- écran maintenu allumé, filigrane au nom de l'élève ; console enseignant : natures, durées, incident en cours, alerte
  au-delà de 2 incidents ;
- console enseignant : alerte sonore à chaque nouvel incident (module `alerte-console.js`, même référence : trois bips,
  bandeau rouge « Nouvel incident : NOM (nature) », 🔔 dans le titre de l'onglet, bouton « Alerte sonore »,
  actualisation toutes les 5 s pendant le test) ; pas de sirène sur le téléphone de l'élève ;
- rappeler à l'enseignant l'essai réel avant un test noté (Android dont Samsung, iPhone, ordinateur).

Modifier ce fichier ne change pas le site : ne pas toucher à `version.json` pour cela.

## Écran d'accès (identification des étudiants, 24/12/2026)

La web app s'appelle « DCG » (et non plus « DCG 29 ») : porte d'entrée unique pour toutes les promotions DCG.
Toutes les pages sauf `coach-grammaire.html` chargent `assets/auth-gate.js` avant `assets/app-nav.js`. Le script
interroge le Worker Cloudflare `lsa-dcg-acces` (https://lsa-dcg-acces.cemonprive.workers.dev, base D1 `lsa-dcg-acces`).
Classes au 24/12/2026 : « DCG28 » et « DCG29 » ; une nouvelle promotion s'ajoute par import dans la console (nouvelle
classe), une promotion sortante se supprime depuis la console. Console enseignant « DCG-Prof » :
https://lsa-dcg-acces.cemonprive.workers.dev/prof. Sources du Worker : dossier `worker-acces/` (pas de `version.json`
pour une modification limitée à ce dossier). Secrets `ADMIN_PASSWORD` et `HASH_SECRET` : uniquement dans Cloudflare,
jamais dans le dépôt. Toute nouvelle page HTML du site doit inclure `<script src="assets/auth-gate.js?v=3"></script>`
juste avant le script `app-nav.js`. L'adresse du site reste `cemonprive-ux.github.io/lsa-dcg29/` (changer le nom du
dépôt casserait les applications déjà installées sur les écrans d'accueil).

## Temps par rubrique (31/12/2026)

`auth-gate.js` envoie à `/api/session` la rubrique de chaque page (`rubrique`) : « Accueil » pour `index.html`, sinon la
catégorie (`ct`) de la ressource cliquée dans `ALL` de l'accueil, mémorisée dans `sessionStorage` (clé `lsa-rub`).
La base D1 a une colonne `consultations.rubrique` ; la console (onglet Journaux) affiche le temps par élève et par
rubrique et l'export Excel a une feuille « Temps par rubrique ».
