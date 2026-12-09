# Guide d'intégration d'une application à MesAppsEPS Prof (eps-core.js v2.8)

Principe : toutes les applications hébergées sous `https://vinztoc.github.io/…` partagent la **même base locale** (IndexedDB « MesAppsEPS »), car le stockage du navigateur est lié au domaine, pas au dépôt. Une application enregistre donc ses données **directement** dans MesAppsEPS Prof, sans passer par un fichier. Le fichier .xlsx sert de sauvegarde et de transfert entre appareils.

## À faire dans chaque application

1. **Ajouter `eps-core.js` (v2.7)** à la racine du dépôt de l'application, le charger avant son propre script (`<script src="eps-core.js"></script>`) et l'ajouter à la liste de fichiers de son `sw.js` (usage hors ligne).
2. **Choisir un identifiant d'application** stable et sans espace, par exemple `orienrun`. Il doit être identique dans le code et dans `apps.json` (champ `id`).
3. **Lire les élèves** : `const eleves = await EPS.all();` (champs `id, nom, prenom, naissance, classe, regime`). Garder l'`id` de l'élève pour l'enregistrement. Si la liste est vide (appareil sans base), proposer un bouton « Charger la liste » : `await EPS.importFile(fichier)` accepte le .xlsx ou le .csv de MesAppsEPS Prof.
4. **Enregistrer** (au moment de valider une saisie, et via un bouton « 💾 Enregistrer dans MesAppsEPS Prof » avec message d'état) :
   - plusieurs saisies datées par élève (mode « lignes », recommandé) :
     `await EPS.addLigne('mon_app', eleve.id, { Date:'2026-10-31', Activité:'…', Résultat:'…' });`
     La date doit être au format `AAAA-MM-JJ`. Un clic répété n'ajoute pas de doublon.
   - une seule saisie par élève (mode « colonnes ») : `await EPS.setExt('mon_app', eleve.id, { champ:valeur });`
5. **Exporter** au format MesAppsEPS Prof :
   `EPS.downloadXLSX(await EPS.exportXLSX({ ids:[…], apps:['mon_app'] }), 'MonApp_2026-10-31.xlsx');`
   (`ids` et `apps` sont facultatifs : sans eux, tout le classeur compilé est exporté.)
6. **Déclarer l'application** dans `apps.json` du portail : `id`, `nom`, `url`, `icon`, `emoji`, et `"categorie"` (Performances, Réalisations ou Projets) pour le regroupement dans la fiche élève.

## Limites à connaître
- L'enregistrement direct ne marche que si le portail et l'application sont sur le **même domaine** et dans le **même navigateur** de l'appareil. Sur iPhone/iPad, une application ajoutée à l'écran d'accueil a son propre stockage, distinct de Safari : dans ce cas, utiliser l'export .xlsx puis l'import dans le portail.
- Une application sans élève sélectionné (saisie libre) ne peut pas être rattachée à MesAppsEPS Prof.

---

# Deux catalogues : « Applis pour le prof » et « Applis pour les élèves »

| | Applis pour le prof | Applis pour les élèves |
|---|---|---|
| Portail | MesAppsEPS Prof (`MesAppsEPS_Prof`) | MesAppsEPS Élève (`MesAppsEPS_Eleve`), partagé aux élèves par lien ou QR code |
| Catalogue | `apps.json` du portail prof | `apps.json` du portail élèves |
| Élèves | liste Pronote importée dans le portail (`EPS.all()`, `EPS.addLigne`…) | identification manuelle : nom, prénom, classe, ou rien (`ELEVE`, `eleve-core.js`) |
| Base locale | `MesAppsEPS` | `EPSEleves` (distincte) |

**Ajouter une application prof** : une ligne dans `apps.json` de `MesAppsEPS_Prof` (voir plus haut).
**Ajouter une application élève** : une ligne dans `apps.json` de `MesAppsEPS_Eleve` (`id`, `nom`, `url`, `icon` relatif à ce dépôt, `emoji`, `categorie`). Elle apparaît aussi dans la zone « Applis pour les élèves » du portail prof, qui lit ce catalogue.

## Dans chaque application élève
1. Charger `eps-core.js` (v2.2) puis `eleve-core.js` (le second appelle `EPS.useDB('EPSEleves')`). Ne **jamais** importer de liste d'élèves.
2. Pas de sauvegarde nécessaire → ne rien faire (aucune identification).
3. Sauvegarde nécessaire :
   - `await ELEVE.demander();` ouvre la fenêtre « Qui es-tu ? » si l'élève n'est pas encore identifié (une seule fois pour toutes les applis élèves du domaine). Retourne `null` s'il choisit « sans m'identifier ».
   - `await ELEVE.enregistrer('mon_app', {Date:'AAAA-MM-JJ', …})` (mode lignes) ou `ELEVE.enregistrerChamps('mon_app', {…})` ; retourne `false` si non identifié (rien n'est sauvegardé).
   - `ELEVE.bandeau(element)` affiche l'élève courant ; `ELEVE.exporter()` télécharge son .xlsx à remettre au professeur.
4. Le professeur importe ce fichier dans MesAppsEPS Prof : la feuille est rattachée à l'élève par **Nom + Prénom (+ Classe)** (la date de naissance n'étant pas saisie). Homonymes dans la même classe ou élève absent de la liste : lignes ignorées (le portail le signale).

## Limite de la séparation
Les deux portails sont publics sur GitHub Pages : « séparer » veut dire que le portail élèves ne propose ni ne cite aucune application prof, pas que celles-ci sont protégées par un mot de passe. Les données d'élèves, elles, ne sont jamais publiées (stockage local uniquement).

---

# Applis des collègues (FabrikApplis EPS)

Les collègues créent leurs applis avec la **FabrikApplis EPS** (https://vinztoc.github.io/Fabrique_Applis_EPS/) et les publient sur **leur propre compte GitHub**. Elles apparaissent dans le portail, dans la zone « 🧰 Applis pour le prof » ou « 🎒 Applis pour les élèves » selon le champ `cible` de leur fiche, avec le nom de l'auteur.

- Catalogue : `communaute.json` (tableau de fiches : `id, nom, desc, url, icon, emoji, couleur, categorie, cible, discipline, activite, niveau, besoin{pour, types, libelles, probleme, reussite, objectif}, auteur, etablissement, academie, depot, date, ticket`).
- Proposition : à l'étape 5 de la Fabrique, « Proposer à la communauté » crée un **ticket** sur ce dépôt (titre `[Communauté] …`) contenant la fiche JSON.
- Validation : tester l'appli, puis ajouter l'étiquette **`communaute-valide`** au ticket. L'action `.github/workflows/communaute.yml` ajoute (ou met à jour, même URL) la fiche dans `communaute.json`, relance GitHub Pages, commente et ferme le ticket. Refuser = fermer le ticket sans étiquette.
- Une appli hébergée sur un autre domaine (`xxx.github.io`) ne partage pas la base locale du portail : elle échange par fichiers (bouton « Charger la liste » avec le fichier compilé, export .xlsx à importer dans le portail).
- Une seule fois : créer l'étiquette `communaute-valide` (onglet Issues → Labels → New label) et vérifier que les Issues sont activées (Settings → General → Features → Issues).

# Fabrique et VinZ Apps (accueil)

- En bas de l'accueil, l'espace « Créez votre appli ici ! » ouvre la FabrikApplis EPS (adresse `FABRIQUE` dans `config.js`, logo `icons/icon-192-Fabrique.png`). Elle n'est plus une tuile de `apps.json`.
- Sous cet espace, un bouton « D'autres applications sur le portail VinZ Apps » ouvre le portail VinZ Apps (adresse `VINZAPPS` dans `config.js`, logo `icons/icon-192-VinZApps.png`). Les applis hors enseignement y sont déposées, pas dans ce portail.


## Sexe des élèves (eps-core.js v2.7)
Le portail lit la colonne « Sexe » (Masculin / Féminin) du CSV Pronote et la range en `sexe` (`'F'` ou `'M'`) sur la fiche élève. `EPS.getExt(appId)` renvoie ce champ `sexe` pour chaque élève (à utiliser pour les barèmes filles/garçons). `EPS.normSex(valeur)` normalise une valeur libre. La feuille « Élèves » de l'export XLSX contient une colonne « Sexe ». Un réimport sans colonne Sexe ne vide pas un sexe déjà connu.

## Carte « Installer l'appli sur cet appareil » (footer.js)
`footer.js` affiche, tant que l'appli n'est pas installée, la carte d'installation (même présentation que CreaTournoi) : bouton « Installer » sur Chrome / Edge / Android, rappel « Partager → Sur l'écran d'accueil » sur iPhone / iPad, « Plus tard » = masquée 7 jours pour cette appli. Nom et icône sont lus dans le manifeste (`short_name`, icône 192 px) : rien à coder dans l'appli.
- L'appli doit être installable : `manifest.webmanifest` (avec `short_name` et une icône 192) + service worker, et `footer.js` dans la liste du `sw.js`.
- `<div id="eps-install-ancre"></div>` place la carte à cet endroit ; sinon elle flotte en bas de l'écran (au-dessus d'une barre d'onglets fixe).
- `data-install="non"` sur la balise du footer désactive la carte (appli qui a déjà la sienne) ; `data-bandeau="non"` affiche la carte sans le bandeau VinZ Neuron.

## Sauvegarde automatique dans les applications (eps-core.js v2.8)
Rien à coder : dès que l'application charge `eps-core.js` v2.8, elle écrit la **même sauvegarde complète .json** que le portail dans le dossier choisi dans la tuile « De façon automatique les données du portail » (applis prof) ou dans « 🔁 Sauvegarde automatique » de MesAppsEPS Élève (applis élèves, qui chargent aussi `eleve-core.js`).
- Mêmes règles que le portail : écriture quelques secondes après chaque modification (localStorage ou base élèves), puis toutes les 30 s et à la fermeture si quelque chose a changé ; fichier `…_sauvegarde_auto.json` + une copie par jour, 7 jours conservés ; rien n'est écrit tant qu'aucun élève n'est présent sur l'appareil.
- Si le navigateur a retiré l'autorisation du dossier et que des données ne sont pas sauvegardées, un petit bandeau « 💾 Sauvegarde automatique en pause · Reprendre » s'affiche en bas à gauche de l'appli.
- Ordinateur (Chrome / Edge) uniquement : sur tablette ou téléphone, rien ne s'affiche.
- `EPS.sauvegarde.maintenant()` force une écriture (bouton « Enregistrer » de l'appli, par exemple) ; `EPS.sauvegarde.etat()` renvoie `{dispo, dossier, active, derniere, mode}`.
- Les portails chargent `<script src="eps-core.js" data-auto="non">` : ils gardent leur propre tuile de sauvegarde.
