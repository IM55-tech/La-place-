<p align="center">
  <img src="assets/banniere-github.svg" alt="La place — Gestion de Restauration" width="100%" />
</p>

# La place — Application de Gestion de Salle & Cartographie

Application web moderne, légère et sans dépendance serveur pour gérer les tables, chaises clients, réservations et incidents d'un restaurant.

## Fonctionnalités
- **Page dédiée `Carte de Salle` avec Zoom (+ / − / Molette / Ajuster)** et déplacement panoramique.
- **Chaises illimitées par table** : ajoutez autant de chaises que nécessaire autour d'une seule table, chaque chaise représentant un client (*Libre*, *Sans commande*, *En attente plat*, *Servi*).
- **Tableau de bord en temps réel** : vue globale des tables libres, clients à prendre et incidents.
- **Réservations** : suivi séparé des clients *pas encore là* et *déjà là*.
- **Sécurité PIN & Réinitialisation** : code PIN à 4 chiffres activable/désactivable (par défaut `1234`).

## Déploiement sur GitHub Pages
1. Créez un nouveau dépôt sur GitHub (ex. `la-place-restaurant`).
2. Déposez tous les fichiers de ce dossier ZIP à la racine du dépôt.
3. Allez dans **Settings → Pages**, sélectionnez la branche `main` et le dossier `/ (root)`.
4. Votre application sera immédiatement en ligne !

## Installer l'application (PWA)
Une fois publiée sur GitHub Pages (en HTTPS), l'application s'installe comme une vraie appli :
- **Android (Chrome)** : menu ⋮ → **Installer l'application** (ou « Ajouter à l'écran d'accueil »).
- **iPhone (Safari)** : bouton Partager → **Sur l'écran d'accueil**.
- **Ordinateur (Chrome / Edge)** : icône d'installation dans la barre d'adresse.

Après la première visite en ligne, l'application s'ouvre aussi sans connexion.

## Remarques
- Le code PIN est désactivé par défaut. Une fois activé, il verrouille l'application à chaque ouverture et dès qu'elle passe en arrière-plan (code initial : `1234`, à changer dans **PIN, Logos & GitHub**).
- Les styles sont intégrés dans `index.html` : aucune bibliothèque CSS n'est téléchargée au démarrage.
- Les données sont enregistrées sur l'appareil (stockage local du navigateur).

## Structure du dépôt
```
index.html               Application
manifest.json           Nom, couleurs et icônes de l'application installée
diagnostic.html          Page de vérification de l'installation (à ouvrir sur le téléphone)
sw.js                    Service worker (installation + mode hors-ligne)
.nojekyll                Évite le traitement Jekyll de GitHub Pages
assets/
  logo-la-place.svg
  favicon.svg
  banniere-github.svg
  icons/                 Icônes PNG 192, 512, maskable et iOS
```
