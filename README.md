# GeoCam

GeoCam est un appareil photo web (PWA) qui incruste directement sur chaque photo la position, l'orientation et une minimap du lieu de prise de vue.

<p align="center">
  <img src="docs/exemple.jpg" alt="Exemple de photo prise avec GeoCam" width="360" />
</p>

## Fonctionnement

Au premier lancement, un bouton **Activer l'appareil** demande l'accès à la caméra, à la position et aux capteurs d'orientation. L'écran affiche ensuite le flux de la caméra arrière avec :

- **Boussole** (en haut à droite) : cadran orienté selon le téléphone et lecture du cap avec le point cardinal. Le cap s'affiche en **gon** par défaut ; un appui sur la boussole bascule en **degrés**.
- **Sélecteur de caméra** (en haut à gauche) : permet de passer d'une caméra arrière à l'autre. Il n'apparaît que si le navigateur détecte plusieurs caméras.
- **Minimap** (à droite du déclencheur) : carte ronde orientée Nord, avec la position et un cône indiquant la direction de visée. Un appui bascule entre **OpenStreetMap** et le **fond cadastral ASIT-VD**.
- **Tableau de coordonnées** (en bas) :
  - à gauche : coordonnées suisses **X / Y (LV95)** et **altitude Bessel**, calculées avec le service REFRAME de swisstopo ;
  - à droite : **latitude / longitude** WGS84 et **précision** du GPS.

Le bouton central prend la photo. L'image enregistrée reprend la boussole, la minimap et le tableau de coordonnées tels qu'ils apparaissent à l'écran. Elle est téléchargée en JPEG dans le dossier **Téléchargements**, avec un nom horodaté (`geocam_AAAAMMJJ_HHMMSS.jpg`).

## Installation

GeoCam s'ouvre dans le navigateur du téléphone : https://supernova-99.github.io/geocam-pwa/

- **Android (Chrome)** : menu ⋮ → **Ajouter à l'écran d'accueil** pour l'utiliser comme une application.
- **iOS (Safari)** : l'app s'utilise dans un onglet Safari classique. Le mode plein écran est désactivé, car il bloque la géolocalisation sur iOS.

## Bon à savoir

- Une connexion internet est nécessaire pour les coordonnées LV95 et les fonds de carte.
- La précision affichée est celle du GPS du téléphone (quelques mètres) : GeoCam sert à documenter des photos, pas à faire des relevés.
- Les tuiles ASIT-VD sont soumises aux droits d'accès de l'ASIT. Si elles ne se chargent pas, un message s'affiche et la photo est enregistrée sans la carte.
- Après une mise à jour de l'app, un rechargement forcé peut être nécessaire pour obtenir la dernière version.

## Technique

HTML, CSS et JavaScript, sans étape de compilation. Bibliothèques : [Leaflet](https://leafletjs.com/), [Proj4js](http://proj4js.org/) et [Proj4Leaflet](https://github.com/kartena/Proj4Leaflet).
