[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

## 1. Creer un compte  Oracle Cloud Infrastructure

[https://signup.cloud.oracle.com/](https://signup.cloud.oracle.com/)

## 2. Creer et déployer une nouvelle VM

Launch resources => Create a VM instance

Sous Image and shape => Sélectionner CentOS 8 Stream

Sous Networking => Cocher Create new virtual cloud network et Create new public subnet

Sous Add SSH keys => Sauvegarder la private key et changer la permission sur le fichier 
```
chmod 400 ssh-key-*
```
Une fois la machine créée noter l'adresse IP publique.

## 3. Autoriser l'accés par internet

Cliquer sur le virtual cloud network (vnc-...) => Security Lists => Cliquer sur Default Security List for vcn-20230606-2112

Cliquer sur add Ingress Rules

![Capture d’écran_2023-06-06_21-21-56](https://github.com/picsou83/compta.libremen.com/assets/34648108/795bfb53-1fc8-470d-a067-238ed7b05ca6)

## 4. Configuration de la VM

### A. Connection ssh

Se connecter à la vm en utilisant la private key, l'adresse IP public et l'username opc
```
ssh -i ssh-key-2023-06-06.key opc@141.145.X.X
```

### B. Installation de Docker
```
sudo yum install docker
```

### C. Lancement de l'image
```
sudo docker run -i --name comptalibremen -t -v rep_app:/var/www/html/Compta/ -v rep_bdd:/var/lib/postgresql/ -p 80:80 -d --restart "unless-stopped" picsou83/compta-libremen-com:lates
```

## 5. Enjoys

* [http://141.145.X.X](http://141.145.X.X/)

