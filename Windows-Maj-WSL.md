[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

## Mise à jour de l'image WSL pour Windows

Si une nouvelle image WSL est disponible, cela signifie que de nouveaux paquets Linux sont à installer.
Nous allons supprimer la machine Compta et installer la nouvelle image WSL contenant les nouveaux paquets

!!! Attention !!! : il est impératif de sauvegarder la base de données ainsi que l’application (qui comprend les documents) et de télécharger les fichiers sur votre poste. Nous allons supprimer la machine complète avant de la recréer dans sa dernière version.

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