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
