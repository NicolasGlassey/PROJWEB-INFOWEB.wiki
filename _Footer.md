## Installation de LAMP sur l'instance d'intégration AWS



### Mise a jour des paquage disponible

```bash
sudo apt update
```



### Installation d'apache2

```bash
sudo apt install apache2
```



### Installation du firewall ufw

```bash
sudo apt install ufw
```



### Vérifier la liste des profils pour les application

```bash
sudo ufw app list
```



### Regarder si la configuration du service "WWW Full"

```bash
sudo ufw app info "WWW Full"
```



### Activé la règle du par-feu

```bash
sudo ufw allow in "WWW Full"
```



### Vérifier la bonne installation d'apache2 sur le serveur distant

http://infoweb.diduno.education

![Debian 10 Apache default](http://assets.digitalocean.com/how-to-install-lamp-debian-9/small_apache_default_debian9.png)



## Installation de php 8.0 pour apache2



### Mise a jour des paquage disponible

 ```bash
sudo apt update
 ```



### Ajouter d'un dépôt PHP

``````bash
sudo apt install -y curl wget gnupg2 ca-certificates lsb-release apt-transport-https
``````

```````bash
wget https://packages.sury.org/php/apt.gpg

sudo apt-key add apt.gpg
```````

```bash
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php8.list
```

``````bash
sudo apt update
``````



  ### Installation de php 8.0

``````bash
sudo apt install -y php8.0 php8.0-cli php8.0-common
``````

``````bash
sudo update-alternatives --set php /usr/bin/php8.0
``````

``````bash
php -v
``````

``````bash
sudo apt install -y apache2 libapache2-mod-php8.0
``````



### Création d'un hôte virtuel

``````bash
sudo mkdir /var/www/infoWEB
``````

``````bash
sudo chown -R $USER:$USER /var/www/infoWEB
``````

``````bash
sudo nano /etc/apache2/sites-available/infoWEB.conf
``````

``````bash
<VirtualHost *:80>
    ServerName infoWEB
    ServerAlias www.infoWEB
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/infoWEB
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
``````

``````bash
sudo a2ensite infoWEB
``````

``````bash
sudo a2dissite 000-default
``````

``````bash
sudo apache2ctl configtest
``````

``````bash
sudo systemctl reload apache2
``````



### Installer github

``````bash
sudo apt update
``````

``````bash
sudo apt install git
``````

``````bash
git --version
``````

### Installer le paquet principale de git

``````bash
sudo apt update
sudo apt install make libssl-dev libghc-zlib-dev libcurl4-gnutls-dev libexpat1-dev gettext unzip
``````