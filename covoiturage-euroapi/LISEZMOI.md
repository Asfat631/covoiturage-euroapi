# Covoiturage Euroapi – Vertolaye

Application web (PWA) de partage des frais de covoiturage. Aucun serveur, aucune base de données : chaque téléphone garde ses réglages et son historique.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète (interface + calculs) |
| `manifest.webmanifest` | Nom, couleurs et icônes pour l'ajout à l'écran d'accueil |
| `sw.js` | Permet d'ouvrir l'application sans réseau |
| `icons/` | Icônes de l'application |
| `logo.png` | **À ajouter vous-même** (facultatif) : le logo Euroapi, affiché en haut de l'application |

## Mise en ligne gratuite avec GitHub Pages (environ 10 minutes)

1. Créez un compte gratuit sur https://github.com (ou connectez-vous).
2. En haut à droite, cliquez sur **+**, puis **New repository**.
   - Repository name : `covoiturage-euroapi`
   - Cochez **Public** (obligatoire pour GitHub Pages gratuit ; seul le code est public, les données restent sur les téléphones).
   - Cliquez sur **Create repository**.
3. Sur la page du dépôt vide, cliquez sur le lien **uploading an existing file**.
4. Décompressez le fichier zip sur votre ordinateur, puis glissez **le contenu** du dossier (`index.html`, `manifest.webmanifest`, `sw.js`, le dossier `icons`, et `logo.png` si vous l'avez) dans la zone de dépôt. Cliquez sur **Commit changes**.
5. Allez dans **Settings** → **Pages** (menu de gauche).
   - Source : **Deploy from a branch**
   - Branch : **main**, dossier **/ (root)** → **Save**.
6. Attendez 1 à 2 minutes et rechargez la page : le lien apparaît en haut, sous la forme
   `https://VOTRE-PSEUDO.github.io/covoiturage-euroapi/`
7. Envoyez ce lien dans le groupe de covoiturage.

### Mettre à jour l'application plus tard
Remplacez les fichiers dans le dépôt (**Add file** → **Upload files**), puis dans `sw.js` changez `covoit-v1` en `covoit-v2` (puis v3…) pour que les téléphones récupèrent la nouvelle version.

## Ajouter à l'écran d'accueil

- **iPhone** : ouvrez le lien dans **Safari** → bouton **Partager** → **Sur l'écran d'accueil**.
- **Android** : ouvrez le lien dans **Chrome** → menu **⋮** → **Ajouter à l'écran d'accueil** (ou **Installer l'application**). Un bouton « Installer l'application » apparaît aussi dans l'onglet Réglages quand Chrome le permet.

## Logo

Le site officiel ne propose pas de fichier logo en téléchargement libre (la page Médias ne propose que des photos). Deux options :
- déposer un fichier `logo.png` à la racine du dépôt (il s'affiche pour tout le monde) ;
- ou, sur un téléphone, Réglages → Logo → **Choisir une image** (pour cet appareil seulement).

Sans logo, l'application affiche « EUROAPI » en texte.

## Fonctionnement des calculs

- Coût d'un trajet en voiture = distance (km) × consommation (L/100 km) ÷ 100 × prix (€/L) + péage du sens concerné.
- Navette : si la voiture ne va que jusqu'à la gare de Courpière, seuls les km jusqu'à la gare (ou depuis la gare au retour) sont comptés. Sans tronçon en voiture, aucun frais. La navette elle-même n'ajoute rien.
- Partage à parts égales entre les occupants, conducteur compris ; la part du conducteur reste à sa charge.
- Arrondis : le total de la journée est arrondi au centime, réparti entre les trajets, puis entre les occupants. Les passagers paient tous le même montant ; le centime restant éventuel est pour le conducteur. La somme des parts est donc toujours égale au total.
- Chaque journée garde ses propres paramètres (consommation, prix, distances, péages) : modifier les réglages ne change pas les journées déjà enregistrées. Pour recalculer une journée avec les nouveaux réglages : Modifier → Paramètres de calcul → **Reprendre les réglages actuels**.

## Services utilisés (gratuits, sans clé)

- Suggestions d'adresses : API de géocodage de la Géoplateforme IGN (`data.geopf.fr/geocodage`).
- Distances routières : API de calcul d'itinéraire de la Géoplateforme IGN (`data.geopf.fr/navigation/itineraire`).

Si ces services ne répondent pas, l'adresse et les distances se saisissent à la main.

## Données

Tout est stocké dans le navigateur du téléphone (localStorage). Pour changer de téléphone : Réglages → Sauvegarde → **Copier la sauvegarde**, puis **Restaurer…** sur le nouvel appareil.
