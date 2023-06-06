[![image](https://user-images.githubusercontent.com/34648108/193319599-13bd4494-665b-42d7-8dac-51c52e641162.png)](https://github.com/picsou83/compta.libremen.com/wiki)

## 1. Creer un compte  Oracle Cloud Infrastructure

[https://signup.cloud.oracle.com/](https://signup.cloud.oracle.com/)

## 2. Creer et déployer une nouvelle VM

![Capture d’écran_2023-06-06_21-09-13](https://github.com/picsou83/compta.libremen.com/assets/34648108/7a850045-48d2-48ce-a3a9-cdd1e92bfbb6)

Sous Image and shape => Sélectionner CentOS 8 Stream

Sous Networking => Cocher Create new virtual cloud network et Create new public subnet

Sous Add SSH keys => Sauvegarder la private key

## 3. Autoriser l'accés par internet

![Capture d’écran_2023-06-06_21-17-56](https://github.com/picsou83/compta.libremen.com/assets/34648108/f8649bcb-1f6c-424b-925c-ff689e32e228)

Cliquer sur le virtual cloud network => Security Lists => Cliquer sur Default Security List for vcn-20230606-2112

![Capture d’écran_2023-06-06_21-21-07](https://github.com/picsou83/compta.libremen.com/assets/34648108/1021c74d-2e22-4788-974e-f712787bbbc1)

Cliquer sur add Ingress Rules

![Capture d’écran_2023-06-06_21-21-56](https://github.com/picsou83/compta.libremen.com/assets/34648108/795bfb53-1fc8-470d-a067-238ed7b05ca6)
