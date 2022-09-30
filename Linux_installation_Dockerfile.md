[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

# [Linux => Installation Dockerfile](https://github.com/picsou83/compta.libremen.com/wiki/Linux_installation_Dockerfile)

## 1. Télécharger les sources

https://github.com/picsou83/compta.libremen.com/archive/refs/heads/main.zip

## 2. Générer l'image

- Se positionner dans le répertoire contenant les sources
- Lancer la commande :
```
docker build -t compta-libremen-com .
```
## 3. Lancement de l'image :
```
sudo docker run -i --name comptalibremen -t -v rep_app:/var/www/html/Compta/ -v rep_bdd:/var/lib/postgresql/ -d compta-libremen-com
```
Avec :

- comptalibremen : nom du Docker voulu
- rep_app et rep_bdd : répertoire où les données de compta-libremen-com sont mises sur l’hôte (par défaut /var/lib/docker/volumes/)

## 4. Récupération de l’IP du conteneur
```
sudo docker inspect --format '{{ .NetworkSettings.IPAddress }}' comptalibremen
```

## 5. Enjoys

* [http://172.17.0.X](http://172.17.0.X/)
