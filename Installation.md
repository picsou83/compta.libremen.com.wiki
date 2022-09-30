[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

| [Menu Principal](home)                   |
|-----------------------------------------------|
| [Installation](installation)         |

## Linux => Installation via le Hub Docker

1) Installation de Docker :

Docker est maintenant disponible sur toutes les distributions récentes. Pour l’installer sur une distribution
- à base de rpm
```
yum install docker
```
- à base de deb
```
apt-get update
apt-get install docker.io
```

2) Installation de l’image compta-libremen-com (debian + apache + perl + PostgreSQL):
```
docker pull picsou83/compta-libremen-com:latest
```

3) Lancement de l'image :
```
sudo docker run -i --name comptalibremen -t -v rep_app:/var/www/html/Compta/ -v rep_bdd:/var/lib/postgresql/ -d picsou83/compta-libremen-com:latest
```
Avec :
- comptalibremen : nom du Docker voulu
- rep_app et rep_bdd : répertoire où les données sont mises sur l’hôte (par défaut /var/lib/docker/volumes/)

4) Récupération de l’adresse IP du conteneur
```
sudo docker inspect --format '{{ .NetworkSettings.IPAddress }}' comptalibremen
```

5) Enjoys

* [http://172.17.0.X](http://172.17.0.X/)

## Linux => Installation via Dockerfile

1)  Télécharger les sources
https://github.com/picsou83/compta.libremen.com/archive/refs/heads/main.zip

2) Génération de l'image
- Se positionner dans le répertoire contenant les sources
- Lancer la commande :
```
docker build -t compta-libremen-com .
```
3) Lancement de l'image :
```
sudo docker run -i --name comptalibremen -t -v rep_app:/var/www/html/Compta/ -v rep_bdd:/var/lib/postgresql/ -d compta-libremen-com
```
Avec :

- comptalibremen : nom du Docker voulu
- rep_app et rep_bdd : répertoire où les données de compta-libremen-com sont mises sur l’hôte (par défaut /var/lib/docker/volumes/)

4) Récupération de l’adresse IP du conteneur
```
sudo docker inspect --format '{{ .NetworkSettings.IPAddress }}' comptalibremen
```

5) Enjoys

* [http://172.17.0.X](http://172.17.0.X/)

## Linux => Installation manuelle

## Windows => Installation via WSL

> L'image est compatible WSL 1 et WSL 2

1) Installer WSL (Windows Subsystem for Linux)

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


2)  Télécharger l'image
[https://github.com/picsou83/compta.libremen.com/releases/download/compta/compta-libremen-WSL.tar.gz]

3) Importer l'image
```
wsl --import Compta C:\WSL c:\compta-libremen-WSL.tar.gz --version 1
```

4) Se connecter sur l'image
```
wsl -d Compta
```

5) Démarrer les services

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

6) Enjoys

* [http://localhost](http://localhost/)


