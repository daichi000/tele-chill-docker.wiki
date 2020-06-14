### 1. `docker ps` で他のコンテナが起動していないことを確認する

もし起動しているコンテナがあれば `docker-compose down` で消去する



### 2. 以下の手順でdockerを起動
```
docker-compose -f docker-compose.yml build
docker-compose -f docker-compose.yml up -d
docker-compose -f docker-compose.yml exec web rails db:create
docker-compose -f docker-compose.yml exec web rails db:migrate
docker-compose -f docker-compose.yml exec web rails db:seed
```