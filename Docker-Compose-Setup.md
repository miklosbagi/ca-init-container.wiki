# Docker Compose Setup

Here's how to use `ca-init-container` with Docker Compose.

## Example `docker-compose.yml`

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

After running docker-compose up, verify the marker file exists inside the container:

ls ./ssl-out/generated-by-cainit-*

✅ If present, injection was successful.

