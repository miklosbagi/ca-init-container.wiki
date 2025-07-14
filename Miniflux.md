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
