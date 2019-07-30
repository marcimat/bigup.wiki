# La saisie `bigup`

Le plugin dispose d'une saisie `bigup` à laquelle on peut passer
un certain nombre d'options. 

## Usage général

    [(#SAISIE_FICHIER{bigup, images, 
        label=Des images (par mime type),
        accept=image/*,
        multiple=oui})]

ou équivalent :

    [(#SAISIE{bigup, images,
        form, formulaire_args,
        label=Des images (par mime type),
        accept=image/*,
        multiple=oui})]

## Liste des options

- `accept` : Pour limiter à certains types de fichier acceptés
      (comme la valeur de l'attribut html5)
- `multiple` : pour autoriser plusieurs fichiers pour ce champ.
- `maxFiles` : Nombre de fichiers maximums. 
      Par défaut : 0 si multiple (ie:illimités), 1 si non multiple.
