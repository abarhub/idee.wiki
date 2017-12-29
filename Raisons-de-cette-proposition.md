# Problèmes récurrents quand on developpe une application

Chaque fois que l'on commence une nouvelle application, il y a toujours des problèmes difficile a régler : 
* il n'est pas simple de déterminer ou est le répertoire de l'application. Certaines applications utilisent le répertoire de travail comme répertoire de l'application. D'autres utilise une variable d'environnement. d'autre enfin utilisent le chemin de l'executable pour déterminer le répertoire de l'application.

# Identifiant unique par application

Chaque application a un identifiant unique. Cela permet de savoir précisement quel sont les objets qui sont associé à l'application. Par exemple, tous les handles sont associés à l'identifant d'une application. C'est aussi le cas pour les processus. Si une application est installée 2 fois, il sera facile de determiner quel sont les processus associé à la première application. Cela permet aussi plus facilement de déterminer a quel application est associé tel processus.

# interet de ce mécanisme d'installation

Ce mecanisme d'installation permet d'automatiser completement l'installation des applications. Cela permet aussi de savoir quelle application dépend de tel autre application, et donc de pouvoir desinstaller des applications qui ne sont plus utilisé comme dépendance.
Ce mécanisme permet aussi de mieux controller les installations. cela évite qu'une application installe en même temps une autre application sans prévenir l'utilisateur. Il est par exemple possible de décider à partir d'un moment qu'il n'est plus possible d'installer de nouvelles applications. Cela donne le control à l'utilisateur de ce qui est installé.
Les mises à jour sont gérées de façon centralisées. cela permet que chaque mise à jour se fasse l'une apres l'autre, en évitant de surcharger la machine, et de prendre toute la bande passante. De plus, les mises à jour pourront se faire que quand l'application n'est pas démarrée. Elle peuvent être completement automatique.
cela standarise les installeurs. Avec ce mecanisme, il sera plus facile de faire un programme qui s'installe sur différent os. Il y a toujours le problème des executables qui peuvent être dépendant de l'os et du CPU, mais le package qui sert à l'installation aura le même format quel que soit l'os.


# Sécurité
A l'installation, l'application indique les droit qu'il a besoin. Il ne pourra pas utiliser des droits qui ne sont pas déclarée.


# Configuration


# Systemes similaires

Microsoft store a un system similaire avec isolation des applications, et limitation des droits des applications. Le problème, c'est que cela ne fonctionne qu'avec les applications en DotNet

Android a un system de droit. L'isolation entre application est moins fiable.


# cohabitation avec des applications non compatibles

Il est tout a fait possible d'avoir certaines applications qui fonctionne de façon isolé, et d'autres qui ne sont pas isolées. Cela permet de gérer progressivement le changement des applications. Les applications isolés seront sécurisé, et les autres applications ne seront pas sécurisées.



