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

[Image WSL](https://github.com/picsou83/compta.libremen.com/releases/download/v1.108/compta-libremen-WSL.tar.gz)

## 3. Importer l'image
```
wsl --import Compta C:\WSL c:\compta-libremen-WSL.tar.gz --version 1
```

## 4. Se connecter sur l'image
```
wsl -d Compta
```

## 5. Démarrer les services

Lors du lancement du service apache une fenêtre demande l'autorisation d'ouvrir un port => répondre oui

```
sudo su -
```
lancer create.sh et start.sh qui se trouve à la racine /
```
cd /
```
```
 /create.sh
```
lancer start.sh à la racine
```
 /start.sh
```
```
service postgresql start
```
```
service apache2 start
```


## 6. Enjoys

* [http://localhost](http://localhost/)

## 7. Mise à jour

S'il ya une nouvelle image WSL de disponible ça veut dire que de nouveau paquet linux sont à installer.

### A. Installer que les nouveau paquets manquants

Pour la version 1.06 :
```
apt-get install -q -y libpdf-api2-perl
```
```
apt-get install -q -y poppler-utils
```

### B. Ou supprimer la machine Compta et installer la nouvelle image WSL contenant les nouveaux paquets 

Attention avec ce dernier choix il faut obligatoirement sauvegarder la Base de Données ainsi que l'application (comportant les documents) et télécharger les fichiers sur votre poste car nous allons supprimer la machine au complet avant de la recréer dans sa dernière version.

#### 1) Lancer la sauvegarde

```
http://localhost/base/parametres?sauvegarde
```

#### 2) Télécarger la dernière version disponible

-  :
[Image WSL](https://github.com/picsou83/compta.libremen.com/releases/download/v1.108/compta-libremen-WSL.tar.gz)

#### 3) Supprimer l'image Compta
```
wsl -unregister compta
```

#### 4) Importer la nouvelle image
```
wsl --import Compta C:\WSL c:\compta-libremen-WSL.tar.gz --version 1
```
#### 5) Démarrer les services

Lors du lancement du service apache une fenêtre demande l'autorisation d'ouvrir un port => répondre oui

```
sudo su -
```
lancer create.sh et start.sh qui se trouve à la racine /
```
cd /
```
```
 /create.sh
```
lancer start.sh à la racine
```
 /start.sh
```
```
service postgresql start
```
```
service apache2 start
```

#### 6) Restaurer la base de donnée et l'application (et laisser cocher la case Ne pas écraser les fichiers existants plus récents ou de même date)

```
http://localhost/base/parametres?sauvegarde
```