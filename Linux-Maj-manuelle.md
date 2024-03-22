[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

# Mise à jour manuelle (image Docker)

## !! IMPORTANT SAUVEGARDE !!

Par mesure de sécurité, accéder à Paramètres => Sauvegarde & restauration et lancer une sauvegarde de la base de données et de l'application, puis télécharger les fichiers sur votre poste.

## A. Se connecter au conteneur

Faire un `docker ps -a` pour récupérer l'ID du conteneur

et se connecter sur le conteneur via 
`docker container exec -ti idduconteneur bash`

## B. Installer les nouveaux paquets manquants

A partir de la version 1.08, installez les paquets suivants :
```
apt-get install -q -y libpdf-api2-perl poppler-utils
```

A partir de la version 1.09, installez les paquets suivants :
```
apt-get install -q -y cpanminus libemail-sender-perl libemail-simple-perl
```

## C. Télécharger la dernière version du fichier [comptalibre-server.tar.gz](https://github.com/picsou83/compta.libremen.com/blob/main/comptalibre-server.tar.gz)

Depuis le logiciel : 

Ajouter le fichier via Paramètres => Sauvegarde & restauration => Ajouter un fichier

Sélectionner le fichier Paramètres => Sauvegarde & restauration => Sauvegarde & restauration appli => Sauvegardes disponibles => comptalibre-server.tar.gz

Cliquer sur Restaurer

## D. Redémarrer le conteneur

Il faut redémarrer le conteneur pour que les modifications puissent être prises en compte (redémarrage apache) 

```
docker stop comptalibremen && docker start comptalibremen
```

## E. Enjoys

* [http://172.17.0.X](http://172.17.0.X/)
