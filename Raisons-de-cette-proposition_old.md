# Problèmes récurrents quand on developpe une application

Chaque fois que l'on commence une nouvelle application, il y a toujours des problèmes difficile a régler : 
* il n'est pas simple de déterminer ou est le répertoire de l'application. Certaines applications utilisent le répertoire de travail comme répertoire de l'application. D'autres utilise une variable d'environnement. d'autre enfin utilisent le chemin de l'executable pour déterminer le répertoire de l'application.
* configuration de l'application
* stockage sécurisé des mot de passe

# Identifiant unique par application

Chaque application a un identifiant unique. Cela permet de savoir précisement quel sont les objets qui sont associé à l'application. Par exemple, tous les handles sont associés à l'identifant d'une application. C'est aussi le cas pour les processus. Si une application est installée 2 fois, il sera facile de determiner quel sont les processus associé à la première application. Cela permet aussi plus facilement de déterminer a quel application est associé tel processus.

# interet de ce mécanisme d'installation

Ce mecanisme d'installation permet d'automatiser completement l'installation des applications. Cela permet aussi de savoir quelle application dépend de tel autre application, et donc de pouvoir desinstaller des applications qui ne sont plus utilisé comme dépendance.
Ce mécanisme permet aussi de mieux controller les installations. cela évite qu'une application installe en même temps une autre application sans prévenir l'utilisateur. Il est par exemple possible de décider à partir d'un moment qu'il n'est plus possible d'installer de nouvelles applications. Cela donne le control à l'utilisateur de ce qui est installé.
Les mises à jour sont gérées de façon centralisées. cela permet que chaque mise à jour se fasse l'une apres l'autre, en évitant de surcharger la machine, et de prendre toute la bande passante. De plus, les mises à jour pourront se faire que quand l'application n'est pas démarrée. Elle peuvent être completement automatique.
cela standarise les installeurs. Avec ce mecanisme, il sera plus facile de faire un programme qui s'installe sur différent os. Il y a toujours le problème des executables qui peuvent être dépendant de l'os et du CPU, mais le package qui sert à l'installation aura le même format quel que soit l'os.

# gestion de l'application
A tout moment, il est possible de savoir si une application est démarrée ou pas.
Chaque application a un répertoire de log distinct.
A chaque démarrage d'une application, un répertoire temporaire est créé spécialement pour cette application. A l'arret de l'application, le répertoire temporaire est supprimé.
Les applications ne se voient pas les une les autres.

# Sécurité
A l'installation, l'application indique les droit qu'il a besoin. Il ne pourra pas utiliser des droits qui ne sont pas déclarée. le blocage doit être fort, et si possible au niveau de l'OS. 
Par exemple, si une application indique qu'elle ne veut pas pouvoir accéder au system de fichier bas niveau, et que du code est injecté dans cette application, ce code ne doit pas pouvoir accéder au system de fichier bas niveau.
Les droits ne sont pas transitif. Si une application A n'a pas le droit X, mais que cette application dépend d'une application Y qui a ce droit, L'application pourra appeler l'application Y pour faire l'action correspondant au droit X.
Les droits doivent correspondre a des appels. Il est possible de regrouper certains droits ensemble dans des groupes de droits. Par exemple, il pourrait y avoir un groupe de droit "accès au fichiers", et un autre groupe  de droit "accès au fichier bas niveau".

les droits sont au niveau des executables. les droits de l'application sont la concaténation des droits des executables.
Les executables de l'application sont déclarés lors de l'installation ou des mises à jours. Ces fichiers ne sont pas modifiables.
Le répertoire d'installation ne peut être modifié que pendant l'installation ou la mise à jour. Si l'application a besoin de répertoire modifiable, il peut soit utiliser un répertoire temporaire (qui est différent à chaque lancement), soit utiliser un ou plusieurs répertoires a déclarer à l'installation.

Il peut y avoir un system de stockage crypté qui permet à l'application de stoquer de façon sécuriser des mot de passe. Seule l'application a accès à ce stockage.

L'application par defaut ne voie pas que quelques répertoires ce qui permet d'éviter qu'un bug ou un virus abyme tout l'ordinateur. de plus, certains répertoires sont en lecture seul, et il n'est pas possible de créer un fichier qui sera executable. 

Ces mecanismes de sécurités permettent pour les développeur de mieux sécuriser leur application, et que ce soit plus facile a sécuriser.

# Configuration

L'application peut stocker des informations de configuration. chaque modification de la configuration doit être audité, ce qui permet de savoir quand a été modifié tel paramètre. Cela permet aussi de revenir à une configuration précédente. A la désinstallation, il est possible de conserver la configuration qui pourra être réutilisé lors d'une prochaine installation.

Certaines information peuvent être cryptées, notamment les mots de passe.

La configuration peut être hierarchique. Par exemple, un ordinateur contient la configuration par défaut des applications dans le réseau de l'entreprise. Quand une application est démarrée, elle va récupérer sa configuration qui contiendra la configuration par défaut, ainsi que la configuration local. Cela permet par exemple de gérer de façon centralisé la configuration du proxy. Cela peut servir pour d'autres choses.

Les cles de configuration peuvent être regroupé, ce qui permetrait d'ajouter un d'enlever des groupe de clés et donc d'activer ou de désactiver des fonctionnalités de l'application. 

# Systemes similaires

Microsoft store a un system similaire avec isolation des applications, et limitation des droits des applications. Le problème, c'est que cela ne fonctionne qu'avec les applications en DotNet

Android a un system de droit. L'isolation entre application est moins fiable.


# cohabitation avec des applications non compatibles

Il est tout a fait possible d'avoir certaines applications qui fonctionne de façon isolé, et d'autres qui ne sont pas isolées. Cela permet de gérer progressivement le changement des applications. Les applications isolés seront sécurisé, et les autres applications ne seront pas sécurisées.


# problème des langages interprétés

Les langages interprétés posent problèmes, car l'interpreteur a besoin de tous les droits, mais le programme interpreté n'a pas besoin de tous les droits. il faut un lien special entre l'application et l'interpreteur pour limiter les droits.


