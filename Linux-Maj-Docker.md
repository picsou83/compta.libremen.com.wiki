[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

# Mise à jour via nouvelle image docker

## !! IMPORTANT SAUVEGARDE !!

Par mesure de sécurité, accéder à Paramètres => Sauvegarde & restauration et lancer une sauvegarde de la base de données et de l'application, puis télécharger les fichiers sur votre poste.

## A. Supprimer le conteneur : 
```
docker stop comptalibremen && docker rm comptalibremen
```

## B. Mettre à jour l'image via Pull
```
docker pull picsou83/compta-libremen-com:latest
```

## C. Lancement de l'image
```
sudo docker run -i --name comptalibremen -t -v rep_app:/var/www/html/Compta/ -v rep_bdd:/var/lib/postgresql/ -d picsou83/compta-libremen-com:latest
```
Avec :
- comptalibremen : nom du Docker voulu
- rep_app et rep_bdd : répertoire où les données sont mises sur l’hôte (par défaut /var/lib/docker/volumes/)