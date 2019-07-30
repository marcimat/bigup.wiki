# Balise `#BIGUP_TOKEN`

La balise `#BIGUP_TOKEN{nom}` permet de calculer le token d'autorisation
pour un input de type file donné.

## Note préliminaire

Cette balise dans son usage par défaut doit avoir accès à `#ENV{form}` et
`#ENV{formulaire_args}`. Attention donc si elle est utilisée dans
une inclusion à bien transmettre `env` ou ces 2 valeurs.

[La balise `#SAISIE_FICHIER`](/balises/saisie-fichier) s'en occupe.

## Syntaxe

La balise `#BIGUP_TOKEN` acceptè 4 arguments, qui sont récupérés dans 
l'environnement courant s'ils ne sont pas transmis directement. 

Sa syntaxe complète par défaut est 
`#BIGUP_TOKEN{#ENV{nom}, #ENV{multiple}, #ENV{form}, #ENV{formulaire_args}}`

- nom : est le contenu de l'attribut *name* de la balise input, par exemple `fichiers[images]` dans 
`name="fichiers[images]`. Peut être transmis au format 'Saisies', tel qu'ici `fichiers/images`
- multiple : indique que le name est multipe (ie: `name="fichiers[images][]`), utile si le 
paramètre *nom* ne l'indique pas lui-même.
- form : le nom du formulaire
- formulaire_args : le hash des arguments du formulaire

Le token est valide 24h par défaut (afficher le formulaire
donne systématiquement un nouveau token)