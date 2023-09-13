# Install Drupal 8 sous Ubuntu (WSL2)

[toutes les étapes](https://www.arubacloud.com/tutorial/how-to-install-drupal-8-ubuntu-20.aspx)

- install systemd ([ce lien peut aussi fonctionner](https://github.com/DamionGans/ubuntu-wsl2-systemd-script))


`cd /tmp`

`wget --content-disposition \
  "https://gist.githubusercontent.com/djfdyuruiry/6720faa3f9fc59bfdf6284ee1f41f950/raw/952347f805045ba0e6ef7868b18f4a9a8dd2e47a/install-sg.sh"`

`chmod +x /tmp/install-sg.sh`

`/tmp/install-sg.sh && rm /tmp/install-sg.sh`

`wsl --shutdown`

`wsl genie -s`

(test) `sudo systemctl status time-sync.target`

- install LAMP ([ Linux, Apache, MySQL, PHP](https://doc.ubuntu-fr.org/lamp))

`sudo apt install apache2 php libapache2-mod-php mariadb-server php-mysql`

(modules nécessaires) 

`sudo apt install php-curl php-gd php-intl php-json php-mbstring php-xml php-zip`

(étape par étape)

- install apache2

`sudo apt install apache2 -y`

`sudo systemctl stop apache2.service`

`sudo systemctl start apache2.service`

`sudo systemctl enable apache2.service`

- install mariaDB

`sudo apt-get install mariadb-server mariadb-client -y`

`sudo systemctl stop mariadb.service`

`sudo systemctl start mariadb.service`

`sudo systemctl enable mariadb.service`

- install PHP7.4

`sudo add-apt-repository ppa:ondrej/php`

`sudo apt-get update`

`sudo apt -y install php7.4`

(modules supplémentaires) 

`sudo apt install php7.4-common php7.4-mysql php7.4-xml php7.4-xmlrpc php7.4-curl php7.4-gd php7.4-imagick php7.4-cli php7.4-dev php7.4-imap php7.4-mbstring php7.4-opcache php7.4-soap php7.4-zip php7.4-intl -y`

## composer :

composer v1 et V2 simultanément
[ https://joostvanveen.com/run-composer-1-and-2-simultaniously]( https://joostvanveen.com/run-composer-1-and-2-simultaniously)

install composer 
[https://getcomposer.org/doc/00-intro.md ](https://getcomposer.org/doc/00-intro.md )

install docker-composer [page](https://docs.docker.com/compose/install/)

vérifier que docker est bien lancé côté Windows

composer.json -> "drush/drush": "8.x", #l163

# lancement install drupal

`make install`

(`docker-compose-v1 -p ur1_external --project-directory ./.docker/ -f ./.docker/docker-compose.yml up -d` quand problème avec version de composer)

Vérifier que le terminal dans VSCode a toujours la mention "genie" sinon toutes les fonctions systemd ne fonctionneront plus (ou refaire genie -s)

## drush

- https://github.com/drush-ops/drush/releases -  drush.phar 

- Test
`php drush.phar core-status`

- rename + move
`chmod +x drush.phar`

`sudo mv drush.phar /usr/local/bin/drush`

- Optional

`drush init`

(drush -install (composer v1 ?) =

composer require drush/drush:8.x

## erreur drush accès database

`sudo apt-get install mysql-server`

`sudo apt-get install mysql-client`

`sudo service mysql stop `

`sudo usermod -d /var/lib/mysql/ mysql`

`sudo service mysql start`

`sudo service mysql status`

`sudo service mysql restart`

Dans settings.php, remplacer l'host par 

`'host' => php_sapi_name() == 'cli' ? '127.0.0.1' : 'localhost',`

### problème apache2 et servername

`sudo nano /etc/apache2/apache2.conf`

Ajouter à la fin du fichier : `ServerName localhost`

Déterminer quel programme est branché sur le port qu'utilise Apache : [https://www.digitalocean.com/community/tutorials/apache-network-error-ah00072-make_sock-could-not-bind-to-address](https://www.digitalocean.com/community/tutorials/apache-network-error-ah00072-make_sock-could-not-bind-to-address)

Changer les ports sur nginx : [lien](https://ubiq.co/tech-blog/change-nginx-port-number-ubuntu/)

`sudo service apache2 restart`

`sudo service apache2 --full-restart`


# Ubuntu
## apt-fast
`sudo add-apt-repository ppa:apt-fast/stable `

`sudo apt-get update`

`sudo apt-get install apt-fast`  

## rsync
src et dst identiques

rsync -avu --delete "src" "dst"

## permission denied
`sudo find /home/ -type d -user root -exec sudo chown -R $USER: {}  \;`

`find /home/ -type d -exec chmod 755 {} \;`

`sudo chown -R username /path/to/working/directory` <- ok 03/2022

`sudo chmod 755 /path/to/working/directory`


###
[how to install MySQL on WSL2](https://pen-y-fan.github.io/2021/08/08/How-to-install-MySQL-on-WSL-2-Ubuntu/)

### Problèmes MySQL et Drush

`sudo apt-get install php7.0-mysql`

`sudo phpenmod pdo_mysql`

`sudo service apache2 restart`

### Absence de style après install de Drupal 

- Copier example.settings.local.php dans sites/default et le renommer settings.local.php

- Dans default/settings.php, décommenter (795 à 797)

`if (file_exists($app_root . '/' . $site_path . '/settings.local.php')) {`
  `include $app_root . '/' . $site_path . '/settings.local.php';`
`}`

- Vérifier ces deux lignes dans settings.local.php :

`$config['system.performance']['css']['preprocess'] = FALSE;`

`$config['system.performance']['js']['preprocess'] = FALSE;`

NOTE: those settings can probably be found in sites/default.settings.local.php which you can copy to sites/default/settings.local.php and make use of. ([lien stack](https://drupal.stackexchange.com/questions/221268/how-to-disable-aggregation-from-either-drush-or-phpmyadmin)

**OU**

-> suivre les procédures de ce [ce site](https://linuxhint.com/fixwsl-drupal-setup-problems/)

* installer lsb `sudo apt install lsb-core`

.htaccess -> #Header always set X-Content-Type-Options nosniff
### Problèmes création de dossiers/fichiers (permissions) :

* `cd 'RACINE_PROJET'/.../sites` 

* `sudo chown www-data:www-data -R default`

### Problèmes création de dossiers/fichiers depuis VSCode :

* `sudo chown -R *user_name* /chemin_dossier`

### MySQL

`mysql -help`
Default options are read from the following files in the given order:
/etc/my.cnf /etc/mysql/my.cnf ~/.my.cnf 

# Infos aides installation wsl2

[https://oglimmer.medium.com/a-working-wsl-2-ubuntu-development-setup-332e64034e5](https://oglimmer.medium.com/a-working-wsl-2-ubuntu-development-setup-332e64034e5)

## 

[credentials windows/wsl](https://github.com/microsoft/vscode-docs/blob/vnext/docs/remote/troubleshooting.md#sharing-git-credentials-between-windows-and-wsl)

# Gulp
`npx gulp`

# Windows
Accéder aux dossiers/fichiers wsl depuis Windows 

(depuis l'explorateur Windows, dans la barre :) `\\wsl$\`

Problème "not reachable" depuis wsl2

`netsh winsock reset `

`netsh int ip reset all`

`netsh winhttp reset proxy`

`ipconfig /flushdns`

Échec de l'exécution du serveur :

`netsh winsock reset` + reboot

# Drupal
### Arborescence /sites/ pour debug Twig
* site

site/development.services.yml

site/example.settings.local.php

site/example.sites/php

site/settings.local.php

* site/default/

site/default/default.services.yml

site/default/default.settings.php

site/default/services.yml

site/default/settings.php

# Firefox

Ajouter un site à Firefox Container :

`1 - Inspect the Facebook Container AddOn: about:debugging#/runtime/this-firefox`

`2 - Click "Inspect" in the Facebook Container`

`3 - Go to tab "Console" and type: addDomainToFacebookContainer("https://api.whatsapp.com")`

`You added https://api.whatsapp.com to the URLs in the Facebook Container, now I can use the API without Facebook Container blocking it.`
