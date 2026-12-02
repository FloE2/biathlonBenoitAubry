# Biathlon score – version intervenant

© 2026 Florian EUDE – Collège Yves Du Manoir – Vaucresson. Tous droits réservés (voir [LICENCE.md](LICENCE.md)).

Appli de séance pour le biathlon (tir carabine laser), utilisée par Benoît dans les collèges où il intervient :
- un **PC** (l'intervenant, connecté avec son compte Google) règle la séance et garde l'historique ;
- des **iPad juges** (1 par pas de tir, jusqu'à 8) rejoignent la séance avec un **code à 6 chiffres**, sans compte ;
- un écran de **projection** affiche tous les couloirs en direct.

## Les écrans

| Écran | Adresse | Qui |
|---|---|---|
| Accueil | `…/biathlon-intervenant/` | tout appareil : saisir le code de séance, puis choisir son écran |
| PC admin | `…/#admin` | l'intervenant uniquement (connexion Google) |
| iPad A, B, C… | `…/#juge-A`, `#juge-B`… | les élèves juges |
| Projection | `…/#projection` | vidéoprojecteur |
| Lien direct avec code | `…/#code-123456` | enregistre le code sur l'iPad en un clic |

## Organisation des données

**Collèges → groupes → élèves.** L'onglet **Collèges & élèves** permet de créer un collège, puis :
- d'**importer le fichier Excel** envoyé par le collège : une feuille par classe (ex. « S1 3 EME A »), colonne « NOM PRENOMS ». Chaque feuille devient un groupe (nom modifiable avant l'import). Un export Pronote avec les colonnes NOM et Prénom fonctionne aussi ;
- ou de créer les groupes et d'ajouter les élèves à la main.

L'onglet **Export** donne une synthèse Excel par groupe et, pour chaque séance, une **feuille au format du fichier collège** (binômes, NOM PRENOMS, séries 1 à 10, T, %).

## Mise en route Firebase (une seule fois, ~15 min, gratuit)

Les données sont dans **le projet Firebase de Benoît, créé avec son propre compte Google**. Personne d'autre n'y a accès.

1. Sur https://console.firebase.google.com, connecté avec **le compte Google de Benoît** : **Créer un projet** (ex. `biathlon-benoit`). Google Analytics : inutile. Formule gratuite (Spark) : aucune carte bancaire.
2. *(facultatif)* Pour que Florian l'aide : roue dentée → **Utilisateurs et autorisations** → ajouter l'adresse de Florian avec le rôle **Propriétaire** ou **Éditeur**.
3. **Créer → Realtime Database → Créer une base de données**, emplacement **Belgique (europe-west1)**, démarrer en **mode verrouillé**.
4. Onglet **Règles** de la base : remplacer tout par le contenu du fichier `database.rules.json` de ce dépôt, puis **Publier**.
5. **Créer → Authentication → Commencer**, onglet **Mode de connexion** :
   - activer **Google** (adresse e-mail d'assistance : celle de Benoît) ;
   - activer **Anonyme** (pour les iPad).
6. Toujours dans Authentication, onglet **Paramètres → Domaines autorisés → Ajouter un domaine** : `floe2.github.io`.
7. Roue dentée → **Paramètres du projet → Vos applications → Web `</>`** : donner un nom, **ne pas** cocher Hosting, puis copier l'objet `firebaseConfig`.
8. Dans `index.html`, remplacer `const FIREBASE_CONFIG = null;` par `const FIREBASE_CONFIG = { …la config copiée… };` (vérifier que la ligne `databaseURL` est présente).
9. Ouvrir `…/biathlon-intervenant/#admin`, **Se connecter avec Google** avec le compte de Benoît, puis **Activer l'appli avec ce compte**. Ce compte devient le **propriétaire unique** : tout autre compte Google sera refusé.

Tant que `FIREBASE_CONFIG` vaut `null`, l'appli tourne en **mode démo** (données dans le navigateur, pratique pour essayer).

## Une séance

1. PC → **Séance** : choisir l'intervenant, le groupe, le nombre de séries, de tirs, de pas de tir (= nombre d'iPad) et de couloirs.
2. Sur chaque iPad : ouvrir l'adresse de l'appli, saisir le **code** affiché sur le PC, choisir iPad A, B, C…
3. **Terminer la séance** libère les iPad et **change le code** : un iPad d'une ancienne séance ne peut plus rien voir ni écrire.

## Sécurité (règles `database.rules.json`)

- Seul le compte Google propriétaire lit et modifie les élèves, les groupes et l'historique.
- Un iPad avec le code ne voit que la séance en cours : réglages, prénoms du groupe choisi, couloirs. Il peut seulement ajouter ou corriger des scores de cette séance ; il ne peut ni lire l'historique, ni supprimer quoi que ce soit.

## Données (Firebase Realtime Database)

- `owner` : compte propriétaire (uid, e-mail)
- `colleges/{id}`, `groupes/{id}` (nom, collège), `eleves/{id}` (nom, prénom, groupe)
- `config` : réglages de séance, intervenants
- `tirs/{id}` : une ligne par série (élève, groupe, date, couloir, touchées, manqués…)
- `session/code` : code de la séance en cours
- `live/{code}` : ce que voient les iPad pendant la séance (réglages, élèves du groupe, couloirs en direct)
