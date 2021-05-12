# Installation  et configuration de MariaDB sur Instance AWS

### Installation

Tout d'abord il faut se connecter à cette instance en utilisant ssh:

```bash
ssh <user>@<serverIPaddress> -i <pathToPemFile>
```

Maintenant que l'on a accès à la machine distante on peut commencer l'installation de MariaDB:

1. Tout d'abord il faut vérifier que tout les paquets sont à jour avec la commande suivante:

   ```bash
   sudo apt update
   ```

2. Ensuite on installe le paquet de MariaDB avec la commande suivante:

   ```bash
   sudo apt install mariadb-server -y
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
  Set root password? [Y/n]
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
● mariadb.service - MariaDB 10.3.15 database server
   Loaded: loaded (/lib/systemd/system/mariadb.service; enabled; vendor preset: enabled)
   Active: active (running) since Fri 2019-07-12 20:35:29 UTC; 47min ago
     Docs: man:mysqld(8)
           https://mariadb.com/kb/en/library/systemd/
 Main PID: 2036 (mysqld)
   Status: "Taking your SQL requests now..."
    Tasks: 30 (limit: 2378)
   Memory: 76.1M
   CGroup: /system.slice/mariadb.service
           └─2036 /usr/sbin/mysqld

Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: Phase 6/7: Checking and upgrading tables
Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: Running 'mysqlcheck' with connection arguments: --socket='/var/run/mysqld/mysqld.sock' --host='localhost' --socket='/var/run/mysqld/mysqld.sock' --host='localhost' --socket='/var/run/mysqld/mysqld.sock'
Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: # Connecting to localhost...
Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: # Disconnecting from localhost...
Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: Processing databases
Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: information_schema
Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: performance_schema
Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: Phase 7/7: Running 'FLUSH PRIVILEGES'
Jul 12 20:35:29 deb-mariadb1 /etc/mysql/debian-start[2074]: OK
Jul 12 20:35:30 deb-mariadb1 /etc/mysql/debian-start[2132]: Triggering myisam-recover for all MyISAM tables and aria-recover for all Aria tables
```



### Créer un utilisateur avec des permissions réduites pour le site WEB du projet

Il faut créer un utilisateur spécial pour le site web qui a uniquement les autorisation que nous avons besoin pour réaliser les différentes actions sur le site pour éviter que quelqu'un puisse toucher à la base de données.

1. Ouvrir le terminal MariaDB

   ```bash
   sudo mysql
   ```

2. Nous allons maintenant exécuter une commande SQL qui va créer le nouvel utilisateur **webApp** avec les permissions **SELECT UPDATE INSERT DELETE**. Cependant **la base de données doit être déjà créée** avant exécuter cette commande. Il faut également modifier la requête et y saisir le mot de passe souhaité.

   ```sql
   GRANT SELECT UPDATE INSERT DELETE ON autoClassic.* TO 'webApp'@'localhost' IDENTIFIED BY 'password';
   ```

3. Ensuite on s'assure que les privilèges soient bien sauvegardés grâce à la commande suivante:

   ```sql
   FLUSH PRIVILEGES;
   ```

