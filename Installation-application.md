L'installation doit se faire avec un mecanisme standarisé, commun à l'ensemble des systemes d'exploitations

Le package d'installation doit être composé :
* un fichier qui décrit l'installation ou la mise à jour
* un fichier contenant l'ensemble des fichiers de l'application (le package)

Le fichier de déclaration doit indiquer :
* le nom de l'application
* l'editeur et/ou le developpeur
* la version de l'application
* une proposition de nom pour l'application
* les dépendances vers d'autres applications
* les contraintes materiels (cpu, os, etc...) et logiciels (dépendances)
 
L'installation ou la mise à jour doit être similaire

Il doit y avoir un store pour pouvoir facilement installer les applications.
Ces strores doivent être standarisées.
Les developpeurs/editeurs peuvent avoir leur propre store.

Procedure d'installation :
1. Récupération du fichier de declaration et du package 
2. Vérification s'il est valide
3. Détermination du nom unique de l'application par l'OS
4. Création par l'os du répertoire de l'application
5. Extraction du package dans le répertoire de l'application
6. Execution des scripts d'installation avec des droits limité (acces en lecture ecriture uniquement au répertoire de l'application, pas de reseau, pas d'acces aux autres applications)
7. Ajout des informations de l'application dans l'os

La procedure de mise à jour se fait uniquement par les etapes 1, 2, 5, 6, 7


