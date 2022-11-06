[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

## 1. Mise à jour via le logiciel

Télécharger la dernière version du fichier [comptalibre-server.tar.gz](https://github.com/picsou83/compta.libremen.com/blob/main/comptalibre-server.tar.gz)

Ajouter le fichier via Paramètres => Sauvegarde & restauration => Ajouter un fichier

Sélectionner le fichier Paramètres => Sauvegarde & restauration => Sauvegarde & restauration appli => Sauvegardes disponibles => comptalibre-server.tar.gz

Cliquer sur Restaurer

Redemarrer la machine pour que les modifications puissent être prise en compte (redemarrage apache)

## 2. Mise à jour via docker

### A. Sauvegarde

Par sécurité aller sous Paramètres => Sauvegarde & restauration et lancer une sauvegarde de la base de donnée et de l'appli et télécharger les fichiers sur votre poste.

### B. Supprimer le conteneur : 
...
docker stop comptalibremen && docker rm comptalibremen
...

### C. Mettre à jour l'image via Pull
```
docker pull picsou83/compta-libremen-com:latest
```

### D. Lancement de l'image
```
sudo docker run -i --name comptalibremen -t -v rep_app:/var/www/html/Compta/ -v rep_bdd:/var/lib/postgresql/ -d picsou83/compta-libremen-com:latest
```
Avec :
- comptalibremen : nom du Docker voulu
- rep_app et rep_bdd : répertoire où les données sont mises sur l’hôte (par défaut /var/lib/docker/volumes/)



