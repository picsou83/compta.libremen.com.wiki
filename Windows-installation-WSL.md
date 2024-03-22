[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

> L'image est compatible WSL 1 et WSL 2
> WSL est disponible à partir de Windows 10

## 1. Installer WSL (Windows Subsystem for Linux)

a. Ouvrer la fenêtre Fonctionnalités de Windows :
```
via la commande Exécuter : optionalfeatures.
```
```
via les Paramètres > Applications et fonctionnalités > Fonctionnalités facultatives > Plus de fonctionnalités Windows.
```

b. Ajouter les fonctionnalités :
```
« Sous-système Windows pour Linux  »
```
Pour WSL 2 uniquement 
```
« Plateforme d’ordinateur virtuel »
```

c. Ou via le Terminal de commande (administrateur) (clic droit sur le menu windows) :

Activer le composant « Sous-système Windows pour Linux  »
```
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```
Activer le composant « Plateforme d’ordinateur virtuel » (WSL 2 uniquement) 
```
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

d. Redemarrer le PC

## 2. Télécharger l'image

[Image WSL](https://github.com/picsou83/compta.libremen.com/releases/download/v1.109/compta-libremen-WSL.tar.gz)

## 3. Importer l'image
```
wsl --import Compta C:\WSL c:\compta-libremen-WSL.tar.gz --version 1
```

## 4. Se connecter sur l'image
```
wsl -d Compta
```

## 5. Démarrer les services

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

## 6. Enjoys

* [http://localhost](http://localhost/)

## 7. Mise à jour manuelle

### A. Se connecter sur l'image
```
wsl -d Compta
```

### B. Installer les nouveaux paquets manquants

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

### C. Télécharger la dernière version du fichier [comptalibre-server.tar.gz](https://github.com/picsou83/compta.libremen.com/blob/main/comptalibre-server.tar.gz)

Ajouter le fichier depuis l'application via Paramètres => Sauvegarde & restauration => Ajouter un fichier

Sélectionner le fichier Paramètres => Sauvegarde & restauration => Sauvegarde & restauration appli => Sauvegardes disponibles => comptalibre-server.tar.gz

Cliquer sur Restaurer

### D. Redemarrer la machine pour que les modifications puissent être prise en compte (redemarrage apache)

```
wsl --shutdown
```

### E. Se connecter sur l'image

```
wsl -d Compta
```

### F. Démarrer les services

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

### G. Enjoys

* [http://localhost](http://localhost/)

## 8. Mise à jour via nouvelle image WSL

Si une nouvelle image WSL est disponible, cela signifie que de nouveaux paquets Linux sont à installer.
Nous allons supprimer la machine Compta et installer la nouvelle image WSL contenant les nouveaux paquets

Attention : Avec cette option, il est impératif de sauvegarder la base de données ainsi que l’application (qui comprend les documents) et de télécharger les fichiers sur votre poste. Nous allons supprimer la machine complète avant de la recréer dans sa dernière version.

#### 1) Lancer la sauvegarde

* [http://localhost/base/parametres?sauvegarde](http://localhost/base/parametres?sauvegarde)

#### 2) Télécharger la dernière version disponible

[Image WSL](https://github.com/picsou83/compta.libremen.com/releases/download/v1.109/compta-libremen-WSL.tar.gz)

#### 3) Supprimer l'image Compta
```
wsl --unregister compta
```

#### 4) Importer la nouvelle image
```
wsl --import Compta C:\WSL c:\compta-libremen-WSL.tar.gz --version 1
```
#### 5) Démarrer les services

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

#### 6) Restaurer la base de données et l’application
Accédez à l’application pour restaurer la base de données et l’application. Assurez-vous de laisser cocher la case “Ne pas écraser les fichiers existants plus récents ou de même date”.
```
http://localhost/base/parametres?sauvegarde
```