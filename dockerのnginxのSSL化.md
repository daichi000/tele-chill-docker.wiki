参考 https://qiita.com/github0013@github/items/71c44d7bf4faf63c1956

[https-portal](https://github.com/SteveLTN/https-portal)をつかう

`docker-compose.yml`に以下を追加するだけ

```
https-portal:
    image: steveltn/https-portal:1
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - web
    restart: always
    environment:
      DOMAINS: "telechill.site -> http://web:3000"
      STAGE: production
      FORCE_RENEW: "true"
      CLIENT_MAX_BODY_SIZE: 5G
    volumes:
      - ./org-chimata-ssl-certs:/var/lib/https-portal
```

Dorkcerfile含めwebコンテナのポートに注意（この場合はすべて3000）