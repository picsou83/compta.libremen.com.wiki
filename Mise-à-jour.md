[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

## 1. Mise à jour via le logiciel (Docker et Windows WSL)

### A. Installer les nouveaux paquets manquants

A partir de la version 1.08, installez les paquets suivants :
```
apt-get install -q -y libpdf-api2-perl poppler-utils
```

A partir de la version 1.09, installez les paquets suivants :
```
apt-get install -q -y cpanminus libemail-sender-perl libemail-simple-perl
```

### B. Télécharger la dernière version du fichier [comptalibre-server.tar.gz](https://github.com/picsou83/compta.libremen.com/blob/main/comptalibre-server.tar.gz)

Ajouter le fichier via Paramètres => Sauvegarde & restauration => Ajouter un fichier

Sélectionner le fichier Paramètres => Sauvegarde & restauration => Sauvegarde & restauration appli => Sauvegardes disponibles => comptalibre-server.tar.gz

Cliquer sur Restaurer

Redemarrer la machine pour que les modifications puissent être prise en compte (redemarrage apache)

```
docker stop comptalibremen && docker start comptalibremen
```
ou pour Windows :
```
wsl --shutdown
```

## 2. Mise à jour via docker

### A. Sauvegarde

Par sécurité aller sous Paramètres => Sauvegarde & restauration et lancer une sauvegarde de la base de donnée et de l'appli et télécharger les fichiers sur votre poste.

### B. Supprimer le conteneur : 
```
docker stop comptalibremen && docker rm comptalibremen
```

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

## 3. Mise à jour pour Windows et WSL

Si une nouvelle image WSL est disponible, cela signifie que de nouveaux paquets Linux sont à installer.

### A. supprimer la machine Compta et installer la nouvelle image WSL contenant les nouveaux paquets

Attention : il est impératif de sauvegarder la base de données ainsi que l’application (qui comprend les documents) et de télécharger les fichiers sur votre poste. Nous allons supprimer la machine complète avant de la recréer dans sa dernière version.

#### 1) Lancer la sauvegarde

* [http://localhost/base/parametres?sauvegarde](http://localhost/base/parametres?sauvegarde)

#### 2) Télécharger la dernière version disponible

[Image WSL](https://github.com/picsou83/compta.libremen.com/releases/download/v1.109/compta-libremen-WSL.tar.gz)

#### 3) Supprimer l'image Compta
```
wsl -unregister compta
```

#### 4) Importer la nouvelle image
```
wsl --import Compta C:\WSL c:\compta-libremen-WSL.tar.gz --version 1
```
#### 5) Démarrer les services

Pour déployer la nouvelle version, vous pouvez suivre les étapes ci-dessous qui décompresseront les fichiers nécessaires et modifieront les droits appropriés :
```
sudo su -
cd /
./create.sh
 /start.sh
```

Enfin, démarrez les services PostgreSQL et Apache2 avec les commandes suivantes :
```
service postgresql start
service apache2 start
```

#### 6) Restaurer la base de données et l’application
Accédez à l’URL suivante pour restaurer la base de données et l’application. Assurez-vous de laisser cocher la case “Ne pas écraser les fichiers existants plus récents ou de même date”.
```
http://localhost/base/parametres?sauvegarde
```
