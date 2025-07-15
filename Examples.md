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

## Uptime Kuma example
Uptime Kuma is commonly used to check internal services, which, in case are under self-signed certificates, can run into some trouble.

```yaml
services:
  uptime-kuma-ca-init:
    build:
      context: https://github.com/miklosbagi/ca-init-container.git#main
      dockerfile: Dockerfile.cert-inject-debian
    volumes:
      - ../_common/certs:/certs:ro
      - ./config/ssl:/output-certs

  uptime-kuma:
    image: louislam/uptime-kuma:latest
    environment:
      # https://github.com/louislam/uptime-kuma/wiki/Environment-Variables
      NODE_EXTRA_CA_CERTS: /etc/ssl/certs/ca-certificates.crt
    volumes:
      # linux certificates override
      - './config/ssl:/etc/ssl:ro'
      - ./data:/app/data
    ports:
      - 3001:3001
    restart: always
    depends_on:
      uptime-kuma-ca-init:
        condition: service_completed_successfully
```