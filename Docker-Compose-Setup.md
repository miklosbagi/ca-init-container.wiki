Example `docker-compose.yml`

```yaml
services:
  ca-init:
    build:
      context: https://github.com/miklosbagi/ca-init-container.git
      dockerfile: Dockerfile.cert-inject-alpine
    volumes:
      - ./certs:/certs:ro
      - ./ssl-out:/output-certs

  your-app:
    image: your/app:latest
    depends_on:
      ca-init:
        condition: service_completed_successfully
    volumes:
      - ./ssl-out:/etc/ssl:ro
    environment:
      REQUESTS_CA_BUNDLE: /etc/ssl/certs/ca-certificates.crt
```

After running docker-compose up, verify the marker file exists: `ls ./ssl-out/generated-by-cainit-*`

✅ If present, injection was successful.

## Home Assistant example
Home assistant doesn't have an option for cert injection. For the dockerized versions, one does not have to use over the fence solutions like [HACI](https://www.github.com/miklosbagi/haci), but can use an init container setup instead, i.e.:

```yaml
services:
  ha-certs-init:
    build:
      context: https://github.com/miklosbagi/ca-init-container.git#main
      # pick the correct Dockerfile for your main image (i.e. miniflux runs in alpine, so we use the alpine Dockerfile)
      dockerfile: Dockerfile.cert-inject-alpine
    volumes:
      # map location where the _ca.crt files are at (i.e. root_ca.crt, intermediate_ca.pem, etc)
      - ../_common/certs:/certs:ro
      # map the output directory, this is where the ca-init-container generates all the ssl certs, and makes your target container simply suck it up as-is.
      - ./config/ssl:/output-certs

  homeassistant:
    image: homeassistant/home-assistant:latest
    environment:
      # pithon certificates override
      REQUESTS_CA_BUNDLE: '/etc/ssl/certs/ca-certificates.crt'
    volumes:
      # linux certificates override
      - './config/ssl:/etc/ssl:ro'
    depends_on:
      ha-certs-init:
        condition: service_completed_successfully
```

## Miniflux example
Miniflux have no option to add custom certificates, unfortunately, so we need to ca-init it on top of it.

```yaml
services:
  miniflux-certs-init:
    build:
      context: https://github.com/miklosbagi/ca-init-container.git#main
      dockerfile: Dockerfile.cert-inject-alpine
    volumes:
      - ../_common/certs:/certs:ro
      - ./config/ssl:/output-certs

  miniflux:
    image: miniflux/miniflux
    environment:
      ...
    volumes:
      # map the output directory, i.e. the whole ssl folder
      - ./config/ssl:/etc/ssl:ro
    depends_on:
      db:
        condition: service_healthy
      miniflux-certs-init:
        condition: service_completed_successfully

  db:
  ...
```
