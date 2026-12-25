# Politique de sécurité

## Signaler une vulnérabilité

Utiliser le signalement privé de la plateforme : onglet « Security » du dépôt, puis « Report a vulnerability ».
Ne pas ouvrir de ticket public pour un problème de sécurité.

## Ce qui compte comme un problème de sécurité ici

Ce dépôt ne contient que du texte : des consignes lues par un modèle, des fiches de rôle et une page HTML avec son script.
Sont concernés :

- une consigne qui pousserait une exécution à sortir de son périmètre de dossiers, à écrire un secret, ou à agir au nom de la personne sans son accord ;
- une consigne qui permettrait à un texte lu dans un fichier d'être pris pour une instruction ;
- un défaut de la page du tableau de pilotage (injection de contenu, donnée affichée comme du balisage).

## Ce que le skill ne fait jamais, par construction

- Il ne demande aucun mot de passe et n'écrit aucun secret, nom d'hôte ni adresse IP dans un fichier, un journal ou une notification.
- Il ne lance aucune commande git et ne supprime rien : il déplace vers `_a-supprimer/`.
- Il ne publie et n'envoie rien au nom de la personne.

## Versions suivies

Seule la dernière version publiée est corrigée.
