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

# Gestion des applications


# Améliorations possibles


