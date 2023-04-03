# docker-compose環境のセットアップ
```	
$ git clone git@github.com:narutyo/keycloak-sample-docker.git
$ cd keycloak-sample-docker
$ git submodule update --init --recursive
$ git submodule foreach git checkout master
$ docker-compose up -d --build

# コンテナが立ち上がってから...
$ docker-compose exec keycloak-sample-api composer install
$ sudo find submodules/keycloak-sample-api/storage -type d -exec chmod 777 {} +
$ sudo find submodules/keycloak-sample-api/storage -type f -exec chmod 666 {} +
$ docker-compose exec keycloak-sample-api php artisan migrate
```