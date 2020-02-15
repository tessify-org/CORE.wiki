# Server setup

These instructions are intended to be used as a guide to preparing a fresh server for running a Laravel application in general and specifically the Tessify CORE application.

## Requirements

- Apache
- PHP 7.2
- MySQL

The following PHP modules need to be installed and activated:
- OpenSSL PHP Extension
- PDO PHP Extension
- Mbstring PHP Extension
- Tokenizer PHP Extension
- XML PHP Extension
- Ctype PHP Extension
- JSON PHP Extension
- BCMath PHP Extension

For more information on server requirements see [the Laravel documentation](https://laravel.com/docs/6.x/installation).

For instructions on how to install the LAMP stack on a server see [this DigitalOcean tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-ubuntu-18-04).

## Composer

You'll need composer to install all of the PHP dependencies (as these are not included when cloning or pushing the repo).

```sudo apt-get install composer```

## Node & NPM

If you're pushing your code to the server you won't need Node or NPM as the frontend assets will already have been compiled. If you want to compile them on the server however you will need node and npm.

To install the latest version run the following commands:
```
sudo apt-get install curl
curl -sL https://deb.nodesource.com/setup_13.x | sudo -E bash -
sudo apt-get install nodejs
```

To build the frontend assets, run the following command in the project's root directory:
```
npm run build
```

## Create MySQL database

1. ```mysql -u root -p```
2. ```CREATE DATABASE core;```
3. ```exit;```

## Update the .env file

1. ```cp .env.example .env```
2. ```nano .env```
3. Update the following fields:

```
APP_NAME=CORE
APP_ENV=production
APP_URL=http://yoururl.tld
APP_DEBUG=false
DB_DATABASE=core
DB_USERNAME=youruser
DB_PASSWORD=yourpassword
```

## Initialize the application

1. ```composer install```
2. ```php artisan key:generate```
3. ```php artisan migrate --seed```
4. ```php artisan storage:link```

## Bare GIT repository

Easiest way to set up deployment to a remote server is to create a bare git repo on the server which you can push your code to directly from your development environment (or pipeline somewhere).

[Check out this DigitalOcean guide on how to set this up](https://www.digitalocean.com/community/tutorials/how-to-set-up-automatic-deployment-with-git-with-a-vps).

## Setting up Supervisor

See [the Queues & Supervisor page](wiki/Queues-&-Supervisor) of the wiki for further instructions on how to make queues work.