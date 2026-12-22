# Slap Gluglu

Petit jeu parodique pour navigateur, pensé d'abord pour le smartphone : 45 secondes pour bombarder le plus de fois possible une caricature de Raphaël Glucksmann.

**Jouer : <https://mpalourdio.github.io/slap-gluglu/>**

![Aperçu du jeu](preview.png)

## Fonctionnalités

- Chrono de 45 secondes et compteur de coups, jouable à deux mains (des doigts posés en même temps comptent pour un seul coup) ou au clavier (Entrée ou Espace, une fois la tête sélectionnée)
- Quatre projectiles au choix : gifle, flèche à ventouse, crotte de teckel et déchets, avec le détail en fin de partie
- Sons synthétisés, animations et vibration (si l'appareil le permet)
- Une vraie citation, avec son contexte et sa date, tous les 10 coups environ, les plus récentes d'abord
- Record conservé sur l'appareil
- Partage du score : Facebook, Instagram, X, WhatsApp, Telegram, Bluesky, ou menu de partage du téléphone

Facebook et Instagram n'acceptent pas de texte prérempli : le score est copié au clic et reste à coller dans le post.

## Lancer en local

Aucune dépendance ni étape de build : il suffit d'ouvrir `index.html` dans un navigateur.

Le menu de partage et la copie automatique du score peuvent nécessiter HTTPS. À défaut, le jeu propose de copier le score à la main.

## Déploiement

Chaque push sur `main` déclenche le workflow `.github/workflows/main.yml`, qui publie le site sur la branche `gh-pages`.

## À propos

Jeu satirique, sans lien avec la personne caricaturée. Le personnage est entièrement dessiné en SVG. Les citations proviennent d'articles de presse, dont les liens figurent dans le code, à côté de chaque citation.

## Licence

[MIT](LICENSE)
