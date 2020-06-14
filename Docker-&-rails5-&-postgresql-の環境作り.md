参考

https://qiita.com/daichi41/items/dfea6195cbb7b24f3419

https://youtu.be/BZS8AHF3TTo


### ・postgresのパスワードなしで接続させたい場合

`docker-compose.yml`のdbをこんなふうに
```
db:
    image: postgres
    volumes:
      - ./tmp/db:/var/lib/postgresql/datai
    environment:
      POSTGRES_HOST_AUTH_METHOD: 'trust'
```



