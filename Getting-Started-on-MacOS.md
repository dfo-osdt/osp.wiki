## MacOS - Getting Started using Brew
The following steps are completed using the *Terminal* application. All required software libraries are available from the [Brew](https://brew.sh/) package manager.
### Required Libraries
- [PHP](https://www.php.net/docs.php)
- [Laravel](https://laravel.com/docs/10.x/installation)
- [Valet](https://laravel.com/docs/10.x/valet)
- [Node.js](https://nodejs.org/en/docs)
- [npm.js](https://docs.npmjs.com/)
- [pnpm.js](https://pnpm.io/motivation)
- [MySQL](https://dev.mysql.com/doc/)
### Install Required Libraries
Before we start
```bash
brew update
```
#### PHP, Laravel, Valet
```bash
brew install php
composer global require laravel/valet
valet install
```
Check valet installed correctly by pinging foobar.test and verifying 127.0.0.1 responds. Use Control + C to cancel ping.
```brew
ping foobar.test
```
#### Node, pnpm, Vue
```bash
brew install node
brew install corepack
npm install -g @vue/cli
```
#### MySQL
```bash
brew install mysql
```
To initialize the Data Directory: 
Change directories to where MySQL is installed. It may be located in one of these locations
```bash
/usr/local/mysql
/opt/homebrew/Cellar/mysql/X.X.XX
```
For local development the root@localhost account can be initialized without a password
```bash
bin/mysqld --initialize-insecure
```
Start the MySQL server 
```bash
mysql.server start
```
### Setting up the OSP Project
Naviagate to where you want to clone the repository (**Do not use a directory which is backed up by iCloud**) 
```bash
git clone git@github.com:dfo-osdt/osp.git
```
Park Valet in the same directory which contains /osp
```bash
valet park
```
Cd into /osp to set up the environment file
```bash
cd osp/
cp .env.example .env
```
Open .env in your text editor of choice. Change the following variables to be the same as below:
```bash
APP_URL=http://osp.test
FRONTEND_URL=http://osp.test

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=osp
DB_USERNAME=root
DB_PASSWORD=

CACHE_DRIVER=array
```
Return to the terminal and run the following commands to initialize the project
```bash
composer install
pnpm install
php artisan key:generate
php artisan migrate:fresh
php artisan test 
```
Seed the database with dummy users and rerun the test
```bash
php artisan db:seed
php artisan test --parallel
```
Build pnpm
```bash
pnpm build
```
### Running the application
At this point the application should be running. Begin using the application by navigating to [osp.test](http://osp.test). Test the login server with the credentials:
-   author@test.local
- password 

### Maintaining your local copy
After pulling changes from the main repository you must update composer and pnpm with the following commands
```bash
composer install
pnpm install
pnpm build
```
Verify that your local copy is still functional with a test
```bash
php artisan test --parallel
```