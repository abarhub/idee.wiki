# Introduction

La gestion des applications dans les os doit être mieux intégrée.

# Procedure d'installation
chaque application a installer doit être sous un fichier qui doit contenir :
* tous les fichiers d'installation, 
* la déclaration de l'application,
* les fichiers de configuration de l'application.

La procedure d'installation se fait en plusieurs étapes : 
1. Vérification si le fichier d'installation est valide
2. (Optionel) Affichage des droits demandé par l'application pour validation par l'utilisateur
3. détermination d'un nom unique au niveau de l'OS qui identifie l'application de façon unique
4. création du répertoire de l'application
5. décompression des fichiers de l'application
6. execution de la procedure d'installation, si elle existe. La procedure est executé avec des droits très limités (pas de réseau, acces uniquement au répertoire de l'application)

La procedure de mise à jour est similaire, et reprend les étapes 1, 2, 5 et 6.

# Déclaration de l'application

Le fichier de déclaration doit indiquer : 
* le nom de l'application
* l'organisme qui a créé l'application
* une proposition de nom unique pour l'application
* la liste des fichiers de configuration
* les droits demandés pour l'application
* les dépendances à d'autres applications
* les prerequis au niveau de l'os (nom de l'os, les versions compatibles, le cpu, etc ...)

la mise à jour contient des informations similaires.

# Gestion des applications

A l'execution d'un des executable de l'application, l'application peut connaitre le nom unique de l'application, ainsi que le répertoire de l'application, et les informations indiqué lors de l'installation et des mises à jours.

L'application est démarrée avec des droits limités. Par exemple, si l'application est déclarrée pour ne pas utiliser le réseau, l'application ne pourra pas utiliser les api réseaux (ouverture d'un port ou connexion a un serveur).

Par défaut, l'application ne peut accéder : 
* en lecture a son répertoire d'installation
* en lecture a son répertoire de configuration
* en lecture/écriture a son répertoire temporaire (qui est différent par application et par execution)
* en lecture/écriture a son répertoire de log

L'installation peut avoir configuré d'autres répertoire avec des droits particulier (par exemple le répertoire de l'utilisateur en lecture).

# Améliorations possibles


