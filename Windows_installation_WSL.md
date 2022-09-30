[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

# [Windows => Installation via WSL](https://github.com/picsou83/compta.libremen.com/wiki/Windows_installation_WSL)

> L'image est compatible WSL 1 et WSL 2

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

[https://github.com/picsou83/compta.libremen.com/releases/download/compta/compta-libremen-WSL.tar.gz]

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
```
service postgresql start
```
```
service apache2 start
```


## 6. Enjoys

* [http://localhost](http://localhost/)