docker-compose.yaml

```version: '3'

services: 
    # caddy
    caddy:
        image: caddy:latest
        ports:
            - "8848:80"
        volumes:
            - ${CONFIG_PATH}:/etc/caddy/Caddyfile
        environment:
            - DOMAIN
            - BACKEND
        logging:
            driver: "json-file"
            options:
                max-size: "1m"
                max-file: "10"
```


Caddyfile
```
http://{$DOMAIN} {
    @options {
        method OPTIONS
    }
    header {
        Access-Control-Allow-Origin *
        Access-Control-Allow-Credentials true
        Access-Control-Allow-Methods *
        Access-Control-Allow-Headers *
        defer
    }
    reverse_proxy shuwashuwa:8848 {
        header_down -Access-Control-Allow-Origin
    }
    respond @options 204
}
```