# commandes git du projet

liste des commandes git 

## git init 
permet d'initialiser un repertoire 

## git add
permet  d'ajouter un fichier ou des modifications dans le stagging 
## git commit
permet d'enregistrer une modfication en local 
## git commit -am 
permet  d'ajouter un fichier ou des modifications dans le stagging  et d'enregistrer une modifiction en locale 
## git push 
permet de pousser les modfications en ligne
## git status 
permet de verifier le statuts du repertoire 
permet de lister les modifications a traiter
## git log
permet de lister les modifications en local 
## git log --online 
Elle affiche l'historique de vos commits de manière condensée, avec une seule ligne par commit
## git checkout nom-de-la-branche
Pour passer d'une branche à une autre
## git checkout -b nouvelle-branche
Créer et basculer immédiatement sur une nouvelle branche
## git checkout 
creer une nouvelle branche 
Ancienne commande (checkout)	Nouvelle commande recommandée	Rôle
git checkout ma-branche	        git switch ma-branche	        Changer de branche
git checkout -b ma-branche	    git switch -c ma-branche	        Créer + changer de branche
git checkout -- fichier.txt	    git restore fichier.txt	        Annuler les modifs d'un fichier 