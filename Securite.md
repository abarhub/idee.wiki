# Sécurité 

L'installation et la mise à jour sont les seule moment ou les fichiers de l'application
peuvent être créé ou modifiés.
Si l'application a besoin de créer ou de modifier des fichiers, 
soit elle utilise un répertoire temporaire, soit un ou plusieurs répertoires de travail.

## Répertoires

Les applcations doivent indiquer les répertoires qu'ils ont besoins. Ils ne doivent pas 
déclarer des chemins absolues, mais plutot des nom. C'est l'os qui assignera un chemin à 
ces noms. Cela permet que l'ensemble du file system ne soit pas accéssible aux applications.
Cela peut poser problèmes pour certains types de logiciels comme par exemple 
un logiciel de backup, ou un logiciel antivirus, et pour eux, il faut une option
speciale pour avoir un accès complet.

### Répertoire temporaire

Le répertoire temporaire est unique par execution.
Chaque fois qu'un executable de l'application est executé, 
il y a un nouveau répertoire temporaire qui est vide.

## Déclaration des permissions

Lors de l'installation, l'application doit déclarer les permission qu'il a besoin.
L'OS peut valider ou pas l'installation. Il faut mieux qu'il y ai une question aupres 
d'un utilisateur pour être sur qu'il n'y a pas de problème. Cela permet par exemple,
que si on installe une calculatrice et qu'elle veut soit ouvrir un port réseau, 
ou se connecter à un serveur distant, ou enfin un accès bas niveau au filesystem,
ce n'est pas normal, car une calculatrice n'a pas besoin de ces fonctions normalement. 

## Désactivation

Il est possible de désactiver une application. C'est utile si par exemple 
il y a un problème de sécurité sur l'application. S'il y a des applications 
qui en dépendande, elles risquent de ne pas fonctionner correctement.





