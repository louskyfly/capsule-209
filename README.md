# Capsule 209 — Machine à remonter le temps

Petite interface de dépôt pour la capsule temporelle de la classe 209.

Chaque élève peut déposer, depuis son iPad :

- un message à son moi du futur ;
- une citation ;
- une prédiction ;
- une photo ou une image ;
- une vidéo.

Chaque dépôt demande aussi si l'élève accepte qu'il passe dans le best-of
« écran géant / expo », ou s'il doit rester pour la classe seulement.

La révélation n'est pas automatique : c'est lou, le délégué, qui décidera du
moment d'ouvrir la capsule, en fin d'année.

## État actuel : version test

Cette première version sert à tester l'interface avec les élèves. Les dépôts
sont scellés sur l'appareil utilisé (IndexedDB) : on voit seulement le prénom,
le type de dépôt et la date, jamais le contenu.

**Avant le vrai lancement à toute la classe**, il faut brancher un coffre
central gratuit (par exemple Supabase ou Firebase) avec une règle simple :
les élèves peuvent déposer, mais personne ne peut lire les dépôts avant la
révélation décidée par lou. Sans ça, les dépôts faits sur les iPads des
élèves ne seront pas collectés au même endroit.

## Publier avec GitHub Pages

Dans le dépôt GitHub : **Settings → Pages → Build and deployment →
Deploy from a branch → `main` / `(root)`**, puis Save.

Le site sera ensuite disponible à l'adresse :

`https://louskyfly.github.io/capsule-209/`
