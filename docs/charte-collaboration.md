# CHARTE DE COLLABORATION

## 1. Convention de nommage des branches

- main : branche principale, toujours stable.
- feature/nom-court : nouvelle fonctionnalité ou nouveau document.
- fix/nom-court : correction d'un problème.
- docs/nom-court : modification de documentation seule.
- Les noms sont en minuscules, sans espace, avec des tirets.
- Exemples : feature/charte-collaboration, fix/corriger-readme, docs/ajouter-exemples.

## 2. Règles de commits

- Un commit correspond à une seule modification cohérente (commit atomique).
- Le message est écrit à l'impératif et décrit clairement le changement.
- Exemple : "Ajouter la section sur la revue de code".
- Pas de message vague comme "modif" ou "test".
- Aucun mot de passe, token ou secret dans les commits.

## 3. Critères de revue

- Le changement correspond à l'objectif annoncé.
- Le diff est lisible et ne contient pas de fichier inutile.
- Les messages de commit sont explicites.
- Aucune information sensible n'est exposée.
- Le relecteur laisse au moins un retour écrit avant la fusion.
- Au moins un pair doit approuver la PR avant la fusion.

## 4. Traitement des conflits

- Récupérer régulièrement les changements de main (git pull --rebase origin main).
- En cas de conflit, ouvrir les fichiers concernés et choisir le bon contenu.
- Relancer git add puis continuer le rebase ou le merge.
- Vérifier le résultat avant de pousser.
- Demander de l'aide à un pair si le conflit n'est pas clair.

## 5. Definition of Done

- La branche est publiée sur le dépôt distant.
- Le changement a été relu par un pair.
- La fusion dans main est faite avec un commit de merge explicite.
- Le clone de vérification contient les fichiers et l'historique attendus.
- Le retour d'expérience est rédigé.
