[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

# Mise à jour manuelle sous Windows

## A. Se connecter sur l'image
```
wsl -d Compta
```

## B. Installer les nouveaux paquets manquants

A partir de la version 1.08, installer les paquets suivants :
```
sudo su -
apt-get install -q -y libpdf-api2-perl poppler-utils
```

A partir de la version 1.09, installer les paquets suivants :
```
sudo su -
apt-get install -q -y cpanminus libemail-sender-perl libemail-simple-perl
```

## C. Télécharger la dernière version du fichier [comptalibre-server.tar.gz](https://github.com/picsou83/compta.libremen.com/blob/main/comptalibre-server.tar.gz)

Ajouter le fichier depuis l'application via Paramètres => Sauvegarde & restauration => Ajouter un fichier

Sélectionner le fichier Paramètres => Sauvegarde & restauration => Sauvegarde & restauration appli => Sauvegardes disponibles => comptalibre-server.tar.gz

Cliquer sur Restaurer

## D. Redemarrer la machine pour que les modifications puissent être prise en compte (redemarrage apache)
```
wsl --shutdown
```

## E. Se connecter sur l'image
```
wsl -d Compta
```

## F. Démarrer les services
Les services devraient se lancer automatiquement dans les 20 secondes dès que vous vous connectez sur l'image.

Le cas échéant :
```
sudo su -
cd /
./create.sh
 /start.sh
service postgresql start
service apache2 start
```

## G. Enjoys

* [http://localhost](http://localhost/)
