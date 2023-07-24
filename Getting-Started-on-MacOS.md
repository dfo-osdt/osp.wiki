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
#### Docker, PHP, Laravel, Valet
```bash
brew install --cask docker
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
#### Docker
Launch Docker through through Spotlight or CLI with the command:
```brew
docker.app
``` 
#### MySQL
The MySQL server will be initiated in a Docker container.
Install the official MySQL Docker image:
```bash
docker pull mysql
```
Create the MySQL instance and set the master password:
```brew
docker run --name osp -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password -d mysql
```
Check that the MySQL image in running by running,
```brew
docker ps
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
DB_HOST=0.0.0.0
DB_PORT=3306
DB_DATABASE=osp
DB_USERNAME=root
DB_PASSWORD=password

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
### Docker MySQL
Launch Docker
```bash
open -a docker
```
Start MySQL Container
```bash
docker start osp
```
Check active containers
```bash
docker ps
```
Stop MySQL Container
```bash
docker stop osp
```