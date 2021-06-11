# Migrer de MariaDB 10.3.x à MariaDB 10.5.x

### Désinstallation de MariaDB 10.3.x

1. Nous allons désinstaller les paquets de mariaDB via *apt* avec la commande suivante:

   ```bash
   sudo apt remove "mariadb-*"
   ```

   Répondez "Y" à la question suivante:

   ```bash
   Do you want to continue? [Y/n]
   ```

2. On va ensuite désinstaller les paquets **galera** avec la commande suivante:

   ```bash
   sudo apt remove galera
   ```

   Puis exécutez la commande suivante:

   ```bash
   sudo apt autoremove
   ```

3. Ensuite nous allons vérifier que tout les paquets sont bien désinstallés avec la commande suivante:

   ```bash
   apt list --installed | grep -i -E "mariadb|galera"
   ```

   Vous devriez obtenir un résultat similaire:

   ```bash
   WARNING: apt does not have a stable CLI interface. Use with caution in scripts.
   
   ```

   Il devrait y avoir uniquement ce message et aucun autre paquet.

### Installation de MariaDB 10.5.x

1. Nous allons maintenant installer un outil dont nous aurons besoin pour la suite de l'installation avec la commande suivante:

   ```bash
   sudo apt install wget
   ```

   Si le paquet est déjà installé vous devriez avoir un message similaire:

   ```bash
   Reading package lists... Done
   Building dependency tree
   Reading state information... Done
   wget is already the newest version (1.20.1-1.1).
   0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
   ```

   Si le paquet n'est pas installé vous devrez répondre par **Y** pour confirmer l'installation de **wget**

2. Nous allons ensuite télécharger le fichier de mise en place du nouveau *repository* avec la commande suivante:

   ```bash
   wget https://downloads.mariadb.com/MariaDB/mariadb_repo_setup
   ```

3. Nous allons vérifier l'authenticité du fichier avec la commande suivante:

   ```bash
   echo "b2064eff25a3553845ccb58dcb21b6a7dc83cebfe4815f33de37cf7e2a4bf165 mariadb_repo_setup" \    | sha256sum -c -
   ```

   Votre terminal pourrait vous demander si vous êtes bien sûr de vouloir coller plusieurs lignes à la fois, répondez par **oui**

   Une fois la commande collée, pressez `Enter`, si le fichier est correct vous devriez obtenir un résultat similaire:

   ```bash
   mariadb_repo_setup: OK
   ```

4. Ensuite nous allons rendre ce fichier exécutable avec la commande suivante:

   ```bash
   chmod +x mariadb_repo_setup
   ```

   On peut vérifier que la commande a bien fonctionné avec la commande suivante:

   ```bash
   ls -la
   ```

   Les droits devrait donc ressembler à ceci:

   ```bash
   -rwxr-xr-x 1 admin admin 24931 May 21 17:48 mariadb_repo_setup
   ```

5. Nous allons ensuite exécuter le programme avec la commande suivante:

   ```bash
   sudo ./mariadb_repo_setup \   --mariadb-server-version="mariadb-10.5"
   ```

   Pressez `Enter` après avoir entrer la commande puis exécutez la commande suivante:

   ```bash
   sudo apt update
   ```

6. Maintenant que nous avons ajouté le nouveau repository nous allons installer mariaDB avec la commande suivante:

   ```bash
   sudo apt install mariadb-server
   ```

   Répondre par **Y** à la question suivante puis attendre que l'installation se termine:

   ```bash
   Do you want to continue? [Y/n]
   ```

### Configuration

Pour configurer MariaDB on utilise la commande suivante:

```bash
sudo mysql_secure_installation
```

Après avoir exécuté cette commande on va vous poser plusieurs questions:

- ```bash
  Enter current password for root (enter for none):
  ```

  Pressez simplement **ENTER** pour indiquez qu'aucun mot de passe n'est configuré pour l'utilisateur **root** actuellement

- ```bash
  Switch to unix_socket authentication [Y/n]
  ```

  Répondre **Y** et presser **ENTER** 

- ```bash
  Change the root password? [Y/n]
  ```

  Répondre **N** et presser **ENTER**

- ```bash
  Remove anonymous users? [Y/n]
  ```

  Répondre **Y** et presser **ENTER**

- ```bash
  Disallow root login remotely? [Y/n]
  ```

  Répondre **Y** et presser **ENTER**

- ```bash
  Remove test database and access to it? [Y/n]
  ```

  Répondre **Y** et presser **ENTER**

- ```bash
  Reload privilege tables now? [Y/n]
  ```

  Répondre **Y** et presser **ENTER**

La configuration de MariaDB est terminée on peut à présent créer un utilisateur d'administration autre que **root**

### Création d'un utilisateur pour l'administration des bases de données

On n'emploie pas l'utilisateur **root** pour administrer les bases de données car cela poses certains problèmes lors de connexion externes (ex. phpMyAdmin), nous allons donc créer un nouvel utilisateur pour l'administration des bases de données.

1. Ouvrir le terminal MariaDB:

   ```bash
   sudo mysql
   ```

   Votre prompt devrait maintenant ressembler à cela :

   ```bash
   MariaDB [(none)]>
   ```

2. Maintenant nous allons exécuter une commande SQL qui va créer un nouvel utilisateur **admin**, il vous faudra cependant modifier la commande en indiquant le mot de passe que vous souhaitez utiliser pour  ce compte:

   ```sql
   GRANT ALL ON *.* TO 'admin'@'localhost' IDENTIFIED BY 'password' WITH GRANT OPTION;
   ```

3. Ensuite on s'assure que les privilèges soient bien sauvegardés grâce à la commande suivante:

   ```sql
   FLUSH PRIVILEGES;
   ```

### Tester si MariaDB fonctionne

Pour tester si MariaDB fonctionne on utilise la commande suivante:

```bash
sudo systemctl status mariadb
```

Si MariaDB fonctionne correctement en exécutant la commande suivante vous devriez obtenir quelque chose de similaire:

```bash
● mariadb.service - MariaDB 10.3.15 database server   Loaded: loaded (/lib/systemd/system/mariadb.service; enabled; vendor preset: enabled)   Active: active (running) since Fri 2019-07-12 20:35:29 UTC; 47min ago     Docs: man:mysqld(8)           https://mariadb.com/kb/en/library/systemd/ Main PID: 2036 (mysqld)   Status: "Taking your SQL requests now..."    Tasks: 30 (limit: 2378)   Memory: 76.1M   CGroup: /system.slice/mariadb.service           └─2036 /usr/sbin/mysqldJul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: Phase 6/7: Checking and upgrading tablesJul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: Running 'mysqlcheck' with connection arguments: --socket='/var/run/mysqld/mysqld.sock' --host='localhost' --socket='/var/run/mysqld/mysqld.sock' --host='localhost' --socket='/var/run/mysqld/mysqld.sock'Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: # Connecting to localhost...Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: # Disconnecting from localhost...Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: Processing databasesJul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: information_schemaJul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: performance_schemaJul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: Phase 7/7: Running 'FLUSH PRIVILEGES'Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: OKJul 12 20:35:30 deb-mariadb1 /etc/mysql/debian-start[2132]: Triggering myisam-recover for all MyISAM tables and aria-recover for all Aria tables
```

