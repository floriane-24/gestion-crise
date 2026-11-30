# Gestion de crise : mise en ligne

Appli web installable (PWA), sans serveur. Les données vivent sur chaque téléphone et se synchronisent dans un dossier Google Drive partagé. Chaque membre écrit dans son propre fichier `journal-<e-mail>.json` du dossier : les saisies s'additionnent, rien ne s'écrase.

## 1. Publier sur GitHub Pages

1. Sur GitHub (compte floriane-24), crée un dépôt public, par exemple `Gestion-crise`.
2. Dépose tous les fichiers de ce dossier à la racine du dépôt.
3. Settings › Pages › Source : *Deploy from a branch*, branche `main`, dossier `/ (root)`.
4. L'adresse sera de la forme `https://floriane-24.github.io/Gestion-crise/`.

## 2. Créer l'accès Google Drive

Dans Google Cloud Console, de préférence un projet dédié (par exemple « gestion-crise »), pour que l'écran de connexion affiche le bon nom à Eric.

1. API et services › Bibliothèque : active **Google Drive API**.
2. Écran de consentement OAuth : type *Externe*, nom « Gestion de crise », laisse en mode **Test**.
   Dans **Utilisateurs test**, ajoute ton adresse Gmail **et celle d'Eric**.
   Dans les champs d'application, ajoute `https://www.googleapis.com/auth/drive`.
3. Identifiants › Créer › **ID client OAuth** › Application Web.
   Origines JavaScript autorisées : `https://floriane-24.github.io` (sans chemin, sans barre finale).
4. Copie l'ID client et colle-le dans `config.js` à la place de `COLLE_ICI_TON_ID_CLIENT…`, puis enregistre le fichier sur GitHub.

Pourquoi l'accès Drive complet : Eric doit pouvoir lire le fichier que tu écris dans le dossier partagé, ce que l'accès restreint de Google ne permet pas. L'appli ne touche qu'au dossier « Gestion de crise ».

À la première connexion, Google affiche « Google n'a pas validé cette application » : c'est normal en mode Test. Touche *Paramètres avancés* puis *Accéder à Gestion de crise*.

## 3. Installer et démarrer

**Toi, en premier :**
1. Ouvre l'adresse dans Chrome sur ton téléphone, menu ⋮ › *Installer l'application*.
2. Paramétrage › Synchronisation Drive › **Connecter Google Drive**. L'appli crée le dossier « Gestion de crise » dans ton Drive.
3. Dans Google Drive, **partage ce dossier avec Eric en tant qu'Éditeur**.
4. Paramétrage › Agents : ajoute-toi (droits Admin, ton e-mail Google) et Eric (son e-mail Google, droits Saisie ou Admin).

**Eric ensuite :**
1. Il installe l'appli de la même façon et se connecte à Drive.
2. L'appli trouve le dossier que tu lui as partagé. Si ce n'est pas le cas : Synchronisation Drive › Dossier partagé, il colle le lien du dossier.

Sur ordinateur, la même adresse fonctionne dans le navigateur.

## 4. Publier une mise à jour

Remplace les fichiers sur GitHub et **change le numéro** dans la première ligne de `sw.js` (`gestion-crise-v1.0.1`, etc.). Les téléphones se mettent à jour seuls à l'ouverture suivante.

## Limites de cette première version

- La connexion Google dure environ une heure (règle de Google pour les applis sans serveur). Ensuite, la pastille passe à « Reconnecter Drive » : un toucher suffit. Les saisies faites entre-temps restent sur le téléphone et partent à la reconnexion.
- Les alertes « priorité haute » arrivent quand l'appli de l'autre membre est ouverte et se synchronise (toutes les 2 min), pas en notification push appli fermée.
- Les photos sont compressées et stockées dans le fichier de synchro : quelques dizaines par événement, pas des centaines.
- La pièce jointe « document » de la maquette n'est pas encore là (photo et position oui).
- « Vu il y a… » dans Cellule correspond à la dernière synchro de chacun, pas à une présence en temps réel.
- Les statuts d'action (à faire, en cours, faite) sont fixes.
