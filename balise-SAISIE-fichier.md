# Balise `#SAISIE_FICHIER`

La balise `#SAISIE_FICHIER` est une extension à la balise `#SAISIE`
qui ajoute automatiquement en plus dans l'environnement de 
la saisie concernée les valeurs : 

* `form`,
* `formulaire_args` (qui pourront servir à la balise `#BIGUP_TOKEN`),
* `fichiers` (issu de l'environnement `_bigup_fichiers`, qui liste les fichiers présents pour chaque champ).

Ainsi :

    [(#SAISIE_FICHIER{bigup, images, 
        label=Des images})]

Est équivalent à :

    [(#SAISIE{bigup, images, 
        form, formulaire_args,
        fichiers=#ENV{_bigup_fichiers},
        label=Des images})]
