Voici un résumé des commandes utilisé avec git.

| | Situation| Commandes|
|-| ------ | ------ |
|1| Mettre à jour une branche du repo | $ git checkout [branche repo] <br> $ git pull --rebase|
|2| Créer une nouvelle branche locale | $ git checkout -b newBranch|
|3| Ajouter ses modifications sur <br> le dessus d'une branche du repo | $ git add [fichiers modifiés] <br> $ git commit -m "commentaire" <br> $ git checkout [branche repo] <br> $ git pull –rebase <br> $ git checkout [branche locale] <br> $ git rebase [branche repo] |
|4| Fusionner ses modifications et <br> les pousser sur le repo | $ git checkout [branche repo] <br> $ git merge –ff-only [branche locale] <br> $ git push origin [branche repo]|
|5| Effacer sa branche locale | $ git branch -d [branche locale]|