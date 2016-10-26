# Installation Steps

1. clone this repo and install prerequisites
``` 
$ git clone git@github.com:camelcasetechsd/testing-engine.git
$ composer install 
$ npm install -g yarn # install yarn globally , yarn is faster than npm
$ yarn 
```

2. copy `.env.example` to `.env` and edit DB settings to the settings you have on your local machine 
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=testing_engine
DB_USERNAME=root
DB_PASSWORD=root
```
Note : homestead vagrant machine will be added later 

3. run `artisan migrate --seed` to init the database and seed the initial data

4. please follow [Technical Notes](https://github.com/camelcasetechsd/testing-engine/wiki/Technical-Notes ])





