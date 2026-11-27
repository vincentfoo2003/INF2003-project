# MovieShare

A PHP movie-rental demo. Movie catalogue data lives in MongoDB
(`inf2003-moviedb.movies`); users, loans, and payments live in MySQL.

The MongoDB connection string is read from the `MONGODB_URI` environment
variable (set via Apache `SetEnv` for the web app). To run a CLI script that
needs it, pass it inline or export it in your shell:

```bash
export MONGODB_URI="mongodb+srv://USER:PASS@<cluster>/"
php <script>.php
```

# Setup

The application is run on a remote-hosted Google Cloud server, so there is no need to run it locally. Certain variables that require packages have already been installed on the Google Cloud server itself and will break if run without installing the packages locally.

## MongoDB
### Windows Powershell
```bash
sudo apt update
sudo apt install -y php php-cli php-common \
  php-mongodb php-mysql php-curl php-mbstring php-xml
```

### Mac

```bash
brew install php
pecl install mongodb 
```

## Composer
### Windows
Install via getcomposer.org

### Mac

```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
sudo mv composer.phar /usr/local/bin/composer   # optional: make it global
composer --version
```

For both versions, run 
```bash
composer install
```
on the project root directory.