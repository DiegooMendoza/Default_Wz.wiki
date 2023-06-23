Welcome to the wiki!

**Make Migrations**
```sh
ve/bin/python manage.py migrate
```
**Build Statics**
```sh
spotlight/static$ npm run watch:js
```
**Build Statics - Complete**
```sh
npm run wazoku-build 
```
**Build and Watch statics - For debug**
```sh
npm run watch:js 
```sh
**edit Hosts**
```sh
sudo -i gedit /etc/hosts
```

# Fix local - master

## For model errors 
```sh
/wazoku-spotlight$ ./initialize_repo.sh
```

## To fix statics - new version
* Need to install nvm
```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
```
* reopen the shell after that and check nvm version:
```sh
nvm --version
```
* install and use the version 16.20
```sh
nvm install 16.20
nvm use 16.20
```
* set yarn version to 3.5.0
```sh
yarn set version 3.5.0
```
* in the static folder clean your node_modules and cache
```sh
rm -rf node_modules && rm -r .tscache && yarn cache clean
```
* delete your yarn.lock file and do a git reset (be careful if you have stage changes, will loose it)
```sh
rm yarn.lock
git reset --hard
```
* now you can build the statics:
```sh
yarn install && npm run wazoku-build
```
* buld grunt:
```sh
./grunt clean && ./grunt build
```