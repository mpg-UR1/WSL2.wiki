## composer :
install composer 
[https://getcomposer.org/doc/00-intro.md ](https://getcomposer.org/doc/00-intro.md )

composer v1 et V2 simultanément
[ https://joostvanveen.com/run-composer-1-and-2-simultaniously]( https://joostvanveen.com/run-composer-1-and-2-simultaniously)


composer.json -> "drush/drush": "8.x", #l163

docker-compose-v1 -p ur1_external --project-directory ./.docker/ -f ./.docker/docker-compose.yml up -d

## drush
drush -install (composer v1 ?) composer require drush/drush:8.x

## erreur drush accès database

sudo apt-get install mysql-server

sudo service mysql stop 

sudo usermod -d /var/lib/mysql/ mysql

sudo service mysql start

sudo service mysql status

sudo service apache2 --full-restart

## dev container : 
sudo apt install docker sudo apt install docker-compose

si erreur de CSS après install de Drupal 

.htaccess -> #Header always set X-Content-Type-Options nosniff

# Ubuntu
## apt-fast
*sudo add-apt-repository ppa:apt-fast/stable 
*sudo apt-get update
*sudo apt-get install apt-fast  