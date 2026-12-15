# Capsule 209 — Machine à remonter le temps

La capsule temporelle de la classe 209, et uniquement de la classe 209.

Site : https://louskyfly.github.io/capsule-209/

## Comment les élèves déposent

Chaque élève remplit son « coffret » avec **autant de choses qu'il veut**,
de tous les types mélangés :

- messages à son moi du futur ;
- citations ;
- prédictions ;
- photos et images (plusieurs d'un coup) ;
- vidéos (plusieurs aussi).

Il peut retirer un élément avant de sceller, puis il scelle son coffret.
Il peut revenir déposer d'autres coffrets quand il veut, toute l'année.

## Le coffre central

Les dépôts partent dans un coffre central gratuit (Supabase), en
**dépôt-seul** :

- les élèves peuvent déposer ;
- les élèves ne peuvent pas relire les dépôts avec la clé publique du site ;
- seul lou, connecté avec son e-mail sur la page `lou.html`, peut voir
  et supprimer les dépôts, pour préparer la révélation ;
- le site affiche seulement le nombre total de souvenirs scellés ;
- les photos et vidéos vont dans un espace de stockage privé, lui aussi
  en dépôt-seul.

La révélation n'est pas automatique : c'est lou, le délégué, qui décidera
du moment d'ouvrir la capsule, en fin d'année, en classe, éventuellement
projetée sur le tableau de la classe.

## Pour lou, le jour de la révélation

Les dépôts sont dans le projet Supabase `capsule-209` :

- table `capsule_deposits` : prénom, type, texte, chemin du média, date ;
- bucket privé `capsule-media` : les photos et vidéos.

Ouvre https://louskyfly.github.io/capsule-209/lou.html , entre ton
e-mail, clique le lien de connexion reçu, et tu verras tous les dépôts,
groupés par prénom, avec un mode présentation pour le tableau de la
classe. Tu peux aussi tout récupérer depuis le tableau de bord Supabase. Ne partage jamais la clé `service_role` ni le mot de
passe de la base : la seule clé dans le site est la clé publique, qui ne
permet que de déposer.
