# Slap Gluglu

Petit jeu parodique pour navigateur, pensé d'abord pour le smartphone : 45 secondes pour gifler le plus de fois possible une caricature de Raphaël Glucksmann.

**Jouer : <https://mpalourdio.github.io/slap-gluglu/>**

![Aperçu du jeu](preview.png)

## Fonctionnalités

- Chrono de 45 secondes et compteur de gifles, jouable à plusieurs doigts ou au clavier (Entrée ou Espace, une fois la tête sélectionnée)
- Son de gifle synthétisé, animations et vibration (si l'appareil le permet)
- Une vraie citation, avec son contexte et sa date, toutes les 10 gifles environ
- Record conservé sur l'appareil
- Partage du score : Facebook, Instagram, X, WhatsApp, Telegram, Bluesky, ou menu de partage du téléphone

Facebook n'accepte pas de texte prérempli : seul le lien est partagé. Pour Instagram, le score est copié et reste à coller.

## Lancer en local

Aucune dépendance ni étape de build : il suffit d'ouvrir `index.html` dans un navigateur.

Le menu de partage et la copie automatique du score peuvent nécessiter HTTPS. À défaut, le jeu propose de copier le score à la main.

## Déploiement

Chaque push sur `main` déclenche le workflow `.github/workflows/main.yml`, qui publie le site sur la branche `gh-pages`.

## À propos

Jeu satirique, sans lien avec la personne caricaturée. Le personnage est entièrement dessiné en SVG. Les citations proviennent d'articles de presse, dont les liens figurent dans le code, à côté de chaque citation.

## Licence

[MIT](LICENSE)
