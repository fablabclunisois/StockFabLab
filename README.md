# Stock FabLab Clunisois

Application web (PWA) de suivi du stock : filaments, résines, plaques de découpe laser.
Les étudiants consultent le stock ; seul le gestionnaire (détenteur d'un jeton GitHub) peut modifier et publier, sauf le retrait/ajout de filament que l'on peut leur ouvrir (voir plus bas).

## 1. Mise en ligne (une seule fois, ~5 min)

1. Créer un dépôt GitHub **public** (ex. `fablab-stock`).
2. Y déposer **tous les fichiers de ce dossier** (Add file → Upload files).
3. Settings → Pages → Source : *Deploy from a branch* → branche `main`, dossier `/ (root)` → Save.
4. Après une minute, l'application est disponible à `https://<ton-compte>.github.io/fablab-stock/`.
5. Générer un QR code de cette adresse et l'afficher dans le FabLab.

## 2. Installation sur Android

Ouvrir le lien dans Chrome → menu ⋮ → **Ajouter à l'écran d'accueil** (ou « Installer l'application »).

## 3. Activer la modification depuis l'appli (une seule fois, par appareil)

Les modifications sont enregistrées dans le dépôt par l'appli elle-même, grâce à un **jeton d'accès personnel**.
Sans ce jeton, personne ne peut rien changer : c'est GitHub qui refuse l'écriture, pas seulement l'appli.

**Créer le jeton**
1. GitHub → ta photo de profil → *Settings* → *Developer settings* → *Personal access tokens* → **Fine-grained tokens** → *Generate new token*.
2. Nom : `FabLab stock` ; Expiration : au choix (jusqu'à 1 an).
3. *Repository access* → **Only select repositories** → choisir `fablab-stock`.
4. *Permissions* → *Repository permissions* → **Contents : Read and write** (rien d'autre).
5. *Generate token*, puis copier le jeton (il commence par `github_pat_…`, il ne s'affiche qu'une fois).

**Se connecter dans l'appli**
1. Pied de page → *Connexion gestionnaire*.
2. Renseigner le dépôt (`ton-compte/fablab-stock`), la branche (`main`) et coller le jeton.
3. Le jeton reste uniquement dans le navigateur de cet appareil.

## 4. Utilisation au quotidien

- Boutons **− / +** : retirent ou ajoutent une unité d'achat (1000 g pour une bobine, 1000 mL pour une résine ; modifiable par article via « Conditionnement d'achat »).
- **Modifier**, **Suppr.** et **+ Ajouter** pour le reste.
- Les changements restent en brouillon sur ton appareil (bandeau jaune) jusqu'à ce que tu cliques sur **Publier**.
- Une fois publié, les étudiants voient la mise à jour après environ 1 minute (le temps que GitHub Pages se mette à jour).
- Chaque publication crée une version dans l'historique du dépôt : on peut toujours revenir en arrière.

## Ouvrir le filament aux étudiants : retrait, ajout, nouvelles références (optionnel)

**Principe.** Les étudiants ne reçoivent jamais de jeton GitHub. Ils passent par un petit relais Google (Apps Script) que tu déploies avec ton compte Google. Ce relais ne sait faire que deux choses, et uniquement pour le **filament** : **retirer ou ajouter une quantité** sur une référence existante, et **créer une nouvelle référence**. Il refuse tout le reste (résines, plaques, suppression, modification des fiches existantes). Chaque opération devient un commit dans le dépôt (date, nom saisi, filament, quantité) : l'historique GitHub sert de journal et permet de corriger une erreur.

**Mise en place (une seule fois, environ 15 min)**
1. **Jeton dédié au relais** : GitHub → Settings → Developer settings → Fine-grained tokens → nouveau jeton « FabLab relais », dépôt `fablab-stock` uniquement, permission **Contents : Read and write**. Il est distinct de ton jeton gestionnaire, donc révocable séparément.
2. Va sur [script.google.com](https://script.google.com) → *Nouveau projet*. Remplace le contenu de `Code.gs` par le fichier `Code.gs` fourni.
3. *Paramètres du projet* (roue dentée) → *Propriétés du script* → ajoute :
   - `REPO` = `ton-compte/fablab-stock`
   - `BRANCH` = `main`
   - `GITHUB_TOKEN` = le jeton de l'étape 1
   - un **code par type de matériau**, que tu communiques quand tu veux :
     - `ACCESS_CODE_FILAMENT` = code des filaments
     - `ACCESS_CODE_RESINE` = code des résines
     - `ACCESS_CODE_PLAQUE` = code des plaques de découpe laser

     Un type est **ouvert aux étudiants dès que son code existe** ; sans propriété (ou propriété vide), il reste en lecture seule. Pour diffuser en décalé, ne crée au départ que `ACCESS_CODE_FILAMENT`, puis ajoute les autres plus tard (effet immédiat). Les codes doivent être différents : un code n'ouvre que son type.
     (Si tu avais déjà une propriété `ACCESS_CODE`, elle est lue comme code des filaments.)
4. Dans l'éditeur, choisis la fonction `testSetup` puis *Exécuter*, et accepte les autorisations (si Google signale une application non validée : *Paramètres avancés* → *Accéder au projet*). Le journal doit afficher « OK : dépôt … » et la liste des types ouverts.
5. *Déployer* → *Nouveau déploiement* → type **Application Web** → *Exécuter en tant que* : **Moi** → *Qui a accès* : **Tout le monde** → *Déployer*. Copie l'URL obtenue (elle se termine par `/exec`).
6. Dans le dépôt, ouvre `config.json` (icône crayon) et colle l'URL : `{ "relayUrl": "https://script.google.com/macros/s/…/exec" }`.
7. Donne à chaque promotion le code du type concerné. Ils le saisissent une fois par téléphone et par type, avec leur nom.

**Ce que voient les étudiants.** Pour chaque type ouvert (et seulement lui), les fiches portent deux boutons « − Retirer » et « + Ajouter » (quantité, raccourcis « 1 bobine / ½ bobine / Tout », nom, code du type), et un bouton au-dessus de la liste permet d'ajouter :
- **Filament** : « + Ajouter une bobine » (matériau, marque, couleur, diamètre **1.75 ou 2.85 mm**, poids d'une bobine, nombre de bobines) ;
- **Résine** : « + Ajouter un flacon » (matériau, marque, couleur, volume d'un flacon, nombre de flacons) ;
- **Plaques** : « + Ajouter des plaques » (matériau, couleur(s), largeur × hauteur × épaisseur, nombre de plaques ; nombres entiers).

Si la référence existe déjà (même matériau, marque, couleur et diamètre ; ou mêmes dimensions pour une plaque), la quantité saisie **s'ajoute au stock existant**, sans doublon. Ils ne peuvent ni modifier ni supprimer une fiche : en cas de faute de frappe dans une référence créée, tu la corriges dans le mode gestionnaire.

**Au quotidien**
- Pour changer un code, ouvrir ou **refermer** un type : modifie, ajoute ou supprime `ACCESS_CODE_FILAMENT` / `_RESINE` / `_PLAQUE` dans les propriétés du script (effet immédiat, sans redéployer ; l'appli des étudiants se met à jour au prochain affichage).
- Pour changer le jeton GitHub : modifie `GITHUB_TOKEN`.
- Pour mettre à jour `Code.gs` (par exemple si tu avais déjà déployé une version précédente sans la gestion des résines et plaques) : remplace le code dans l'éditeur, puis *Déployer* → *Gérer les déploiements* → crayon → *Nouvelle version*. L'URL ne change pas.
- Quand tu publies depuis le mode gestionnaire, l'appli **fusionne automatiquement** les mouvements des étudiants faits entre-temps : ils ne sont pas écrasés.

**Limites et sécurité**
- Chaque code est partagé et n'ouvre que son type : quelqu'un qui le connaît peut modifier des quantités de ce type (5 000 g / mL ou 100 plaques par opération, jamais en dessous de 0) et créer des références (plafonds : 400 filaments, 100 résines, 700 plaques), mais rien d'autre. Tout est tracé dans l'historique du dépôt ; change le code en cas d'abus.
- Après 30 codes erronés en 10 minutes, le relais se verrouille pendant 10 minutes, tous types confondus (protection contre les essais au hasard).
- Si le relais est indisponible, l'appli reste consultable (elle retombe sur `stock.json`), seuls les boutons Retirer/Ajouter échouent avec un message.
- Le quota gratuit de Google est très largement suffisant pour un FabLab.

## Apparence

Le bouton 🎨 en haut à droite ouvre le choix du thème : Bleu FabLab, Arts et Métiers (violet et orange de la charte), Forêt, Atelier, ou Personnalisé (couleur au choix), avec un mode Auto / Clair / Sombre. Le choix est mémorisé sur chaque appareil, il ne change pas l'affichage des autres.

## Bon à savoir

- Ne partage ce jeton à personne. En cas de perte ou de vol du téléphone, révoque-le sur GitHub (*Settings → Developer settings → Fine-grained tokens → Delete*) et crée-en un nouveau.
- Les sites GitHub Pages d'un même compte partagent le même espace de stockage navigateur : si tu héberges d'autres sites sous `ton-compte.github.io`, ne te connecte au mode gestionnaire que sur un appareil personnel.
- À l'expiration du jeton, l'appli affiche « Jeton invalide ou expiré » : recrée un jeton et reconnecte-toi.
- Les étudiants qui cliquent sur « Connexion gestionnaire » voient seulement le formulaire de connexion ; sans jeton valide, rien ne se passe.

## Format de `stock.json` (pour information, tu n'as pas à le modifier à la main)

```json
{
  "updated": "2026-10-23T10:00:00.000Z",
  "items": [
    { "id": "f1", "category": "filament", "material": "PLA", "name": "Marque",
      "color": "#222222", "color2": "#ffffff",
      "quantity": 850, "pack": 750, "low": 200, "location": "Étagère A", "note": "…" },
    { "id": "p1", "category": "plaque", "material": "Contreplaqué",
      "color": "#d9b382", "quantity": 8,
      "width": 600, "height": 400, "thickness": 3 }
  ]
}
```

- `category` : `filament` (g), `resine` (mL) ou `plaque` (pièces)
- `colorName` : nom de la couleur affiché (ex. « Rouge », « Orange / Transparent ») ; `color` et `color2` : teintes de la pastille (la 2e pour les doubles couleurs)
- `diameter` : diamètre du filament en mm (1.75 ou 2.85)
- `pack` : optionnel, conditionnement d'achat utilisé par les boutons − / + (défaut : 1000)
- `low` : optionnel, seuil « stock faible » (défauts : 200 g, 250 mL, 2 plaques)

## Données de départ

`stock.json` a été généré à partir des fichiers Excel FDM, SLA et découpe laser. Les teintes des pastilles sont approximatives : tu peux les ajuster dans l'appli (champ « Pastille »).
