[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

# [Linux => Installation Hub Docker](https://github.com/picsou83/compta.libremen.com/wiki/Linux_installation_Hub_Docker)

## 1. Installation de Docker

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

## 2. Pull de l’image
```
docker pull picsou83/compta-libremen-com:latest
```

## 3. Lancement de l'image
```
sudo docker run -i --name comptalibremen -t -v rep_app:/var/www/html/Compta/ -v rep_bdd:/var/lib/postgresql/ -d picsou83/compta-libremen-com:latest
```
Avec :
- comptalibremen : nom du Docker voulu
- rep_app et rep_bdd : répertoire où les données sont mises sur l’hôte (par défaut /var/lib/docker/volumes/)

## 4. Récupération de l’IP du conteneur
```
sudo docker inspect --format '{{ .NetworkSettings.IPAddress }}' comptalibremen
```

## 5. Enjoys

* [http://172.17.0.X](http://172.17.0.X/)