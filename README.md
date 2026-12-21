# Scriggly

Un carnet de dessin animé dont les traits tremblent. Dessine, empile des calques, puis exporte en GIF ou en vidéo MP4 pour Instagram.

## Fichiers

- `index.html` : l'application complète (un seul fichier, aucune dépendance)
- `version.json` : le numéro de version, lu par l'application de bureau pour proposer la mise à jour

## Utiliser en ligne

Active GitHub Pages (Settings > Pages > Deploy from a branch > `main` / `(root)`), puis ouvre l'adresse
`https://mysaucebucket.github.io/scriggly/`.

## Mises à jour de l'application de bureau

Dans l'application, ouvre le panneau « Mises à jour » et colle l'adresse :

`https://raw.githubusercontent.com/MySauceBucket/scriggly/main`

À chaque nouvelle version, remplace `index.html` et `version.json` dans ce dépôt : l'application les récupère au démarrage.
