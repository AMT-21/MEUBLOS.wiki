# Workflow

Nous allons utilisé git flow. Voici deux diagrammes résumant comment fonctionne gitflow : 

![](https://github.com/AMT-21/sprint0/blob/29a4100242243ac353c16b7892fbf63d616777e3/wiki/images/gitflow1.png)  
![](https://github.com/AMT-21/sprint0/blob/29a4100242243ac353c16b7892fbf63d616777e3/wiki/images/gitflow2.png)

Pour les membres du groupes, un petite [vidéo](https://www.youtube.com/watch?v=1SXpE08hvGs) explicative de 3 minutes qui résume bien le concept de gitflow.

Git offre un commande pour gérer le flow `git flow`. Les membres du groupe initialise leur repo local avec la commande `git flow init` et en prenant tous les nommages par défaut. Une *cheat-sheet* pour utiliser git-flow [ici](https://danielkummer.github.io/git-flow-cheatsheet/).  

## Branches git

- La branche `main` est la branche de "produit fini". Lors des push/merge sur cette branche, l'app est automatiquement déployée sur l'instance Amazon.
- La branche `dev` est la branche de développement. Normalement, aucun push ne doit être fait directement sur celle-ci. Une branche de feature doit d'abord être créée puis mergé (voir git-flow). L'exécution des test est effectuée automatiquement par Travis sur cette branche. 

# Java

## Variables 

Les variables doivent respecter la notation `camel case`.
Chaque variable commence par une lettre minuscule et chaque nouveau mot dans la variable commence par une majuscule.

exemples :
`uneVariable`
`unNomDeVariableLong`
`minuscule` 

Le nom d'une variable doit indiquer ce qu'elle contient et être le moins vague possible. 
Par exemple pour stocker l'âge d'une personne une variable `age` sera bien plus claire que `number`

Les chiffres et le charactère `_` peuvent être utilisés pour nommer une variable, mais ils ne peuvent pas être le premier charactère de celle-ci.

## Packages

Les packages doivent être nommés en toutes minuscules, et le prefixe d'un package doit être un des noms de domaine de haut niveau (com, edu, gov, mil, net, org ou le code d'identification à deux lettres d'un pays).

exemples : 
`com.package.sprint`
`ch.heig.amt`

## Classes

Les classes doivent commencer par une lettre majuscule, et chaque mot interne à la classe doit également commencer par une majuscule.

exemples : 
`MyClass`
`MyOtherClass` 

## Interfaces

Les Interfaces doivent respecter la même nomenclature que les classes.

## Constantes

Les constantes doivent être écrites en toutes majuscules et commencer par une lettre. Pour séparer les mots d'une constante, le charactère `_`doit être utilisé.

exemples : 

`final static string COURSE_NAME = "AMT"`
`final static int LAB_DURATION = 3`

## Fonctions

Les fonctions utilisent la notation `camel case` avec la première lettre en minuscule.

exemples :
`myFunction();`
`addByte();`

# MySQL

## Base de données

Le nom de la base doit être un seul mot commençant par une majuscule.

exemples :
`Database`
`Meublos`

## Tables

Le nom d'une table doit être un seul mot commençant par une majuscule.
En lisant le nom de la table, on doit savoir ce qu'elle contient.

exemples : 
`Client`
`Produits`

## Champs

Les champs doivent respecter la notation `camel case` et commencer par une lettre minuscule.

exemples : 
`numClient`
`prix`

## Clés étrangères. 

Une clé étrangère doit référencer clairement dans son nom à quelle table elle est reliée. 
Par exemple si la table `Ville` a une clé étrangère référençant le champ `id` de la table `Pays`, cette clé peut s'appeler `idPays`  