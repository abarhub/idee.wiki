# Autres

## Nom unique
Comme tout est associé a un nom unique, il est possible de savoir pour tous les elements
à quelle application ils sont associé. C'est le cas pour les fichiers, les processus,
les ports réseaux, etc.

## Statistiques
L'OS peut enregistrer les informations sur chaque application. Par exemple :
* quel est la dernière fois que l'application a été executée
* comment de fois l'application a été executés
* commbien d'applications dépendent d'elle
* la taille sur disque
* l'utilisation réseau
* etc... 

## CLI
Il est possible d'encapsuler l'execution de l'application. La commande est :
app (nom unique de l'application) action parametre1 parametre2 ...
L'application doit indique lors de l'installation ou de la mise à jour 
quelle action correspond à l'application. Cela permet de pouvoir changer les executables
sans que cela n'ai d'impacte sur l'execution des commandes. De plus, cela identifie 
clairement l'application qui est executé, sans prendre en compte le PATH.


## Difficultés

### Applications non gérés

Il est possible de faire cohabiter des applications qui gère ce mecanismes avec d'autres applications
qui ne le gère pas. Ceux qui ne le gère pas n'auront pas les contraintes des autres applications.

### Langage de script

Les programmes fait avec un langage de script sont compliqués à gérer. En effet ils doivent déclarés
les permissions qu'ils ont besoin, mais ils dépendent de l'application de script qui elle doit avoir 
accès à tout sans permission (si le langage de script est généraliste). 



