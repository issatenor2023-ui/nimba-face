# Nimba Face

Application web de reconnaissance faciale **locale** : l’enrôlement, la détection et la comparaison des visages s’exécutent dans le navigateur. Aucune photo ni empreinte faciale n’est envoyée à un serveur.

## Fonctionnalités

- caméra en direct avec détection de plusieurs visages ;
- analyse d’une photo importée ;
- enrôlement d’une personne avec 1 à 5 captures (3 à 5 recommandées) ;
- stockage local des descriptions faciales dans `localStorage` ;
- seuil de correspondance réglable ;
- fonctionnement sur mobile et ordinateur, installable comme application web (PWA).

## Moteur

- Détection en direct : Tiny Face Detector.
- Détection sur photo et enrôlement : SSD MobileNet v1.
- Points clés : Face Landmark 68.
- Descripteur d’identité : Face Recognition Net (128 valeurs), bibliothèque [@vladmandic/face-api 1.7.15](https://github.com/vladmandic/face-api), exécutée avec TensorFlow.js.

Le score affiché est un **indice de similarité dérivé de la distance euclidienne** entre descripteurs, pas une probabilité certifiée. Le seuil par défaut est de 55 %. WebGL est utilisé lorsqu’il est disponible ; le moteur bascule sinon sur le CPU.

## Limites importantes

Aucun modèle de reconnaissance faciale n’est fiable à 100 %. Les résultats dépendent de l’éclairage, de l’angle, de la netteté, de l’âge et des différences entre appareils photo. Des jumeaux, masques, lunettes noires ou images de mauvaise qualité peuvent provoquer des erreurs. Cette application ne doit pas servir de seule preuve d’identité et suppose le consentement des personnes dont le visage est enregistré.

## Données

Les personnes et leurs descripteurs restent sur l’appareil et dans le navigateur utilisé. Supprimer les données du site ou désinstaller la PWA efface les enrôlements. Les images importées ne sont pas conservées : seule une miniature est gardée pour l’avatar local.

## Fichiers

- `index.html` : application complète ;
- `vendor/face-api.js` : bibliothèque ;
- `models/` : poids des réseaux ;
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png` : installation PWA.

---

Editbyidriss2027
