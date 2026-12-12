# Retour d'expérience

## Difficulté rencontrée

Pendant l'atelier, j'ai fait plusieurs erreurs de saisie dans Git Bash. Un guillemet fermant oublié dans la commande git config a fait afficher des « > » et la commande n'a pas été prise en compte. Plus tard, en voulant aller plus vite, Plus tard, en voulant aller plus vite, j'ai collé plusieurs lignes de commande d'un coup, ce qui a ajouté des caractères invisibles : mon premier commit n'a pas été créé. Dans la partie B, la revue m'a posé un autre problème : mon relecteur a d'abord posté des commentaires génériques, dont une suggestion déjà satisfaite par la charte.

## Méthode de résolution

J'ai lu les messages d'erreur, annulé avec Ctrl + C, retapé les commandes une par une et vérifié chaque étape avec git status et git log. Pour la revue, j'ai supprimé les doublons, demandé au relecteur de modifier ses commentaires, puis ajouté un commit d'exemples de noms de branches et une règle d'approbation avant de fusionner la Pull Request.

## Pratique DevOps retenue

Je retiens le travail par branche avec revue avant fusion : branche de fonctionnalité, commits atomiques, Pull Request relue par un pair, fusion contrôlée. Une revue n'a de valeur que si le relecteur lit vraiment les fichiers. Vérifier le résultat avec un clone dans un nouveau dossier confirme aussi que le dépôt est exploitable par un tiers.
