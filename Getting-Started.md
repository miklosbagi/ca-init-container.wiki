This guide walks you through using ca-init-container in a simple Docker Compose setup.

## Requirements

- Docker or container runtime
- `.crt` files in PEM format
- Alpine or Debian-based target container

---

## Step-by-Step

1. Clone the repo:
   ```bash
   git clone https://github.com/miklosbagi/ca-init-container
   ```
1. Choose the right Dockerfile for your target container:
1. Alpine: Dockerfile.cert-inject-alpine
1. Debian/Ubuntu: Dockerfile.cert-inject-debian
1. Prepare a directory of your .crt files.
1. Mount it in your init container and output to a shared volume:
   ```yaml
   services:
     ca-init:
       build:
         context: .
         dockerfile: Dockerfile.cert-inject-alpine
       volumes:
         - ./certs:/certs:ro
         - ./output-ssl:/output-certs
      ```
1. Mount /output-certs into your main container under /etc/ssl or wherever the CA bundle is expected.
1. Set REQUESTS_CA_BUNDLE or SSL_CERT_FILE if needed.

👉 For a complete working example, see [Docker Compose Setup](https://github.com/miklosbagi/ca-init-container/wiki/Getting-Started/Docker-Compose-Setup).

## 🧱 **Supported Base Images**

Use the appropriate Dockerfile depending on your app’s base image.

| Base Image    | Use This Dockerfile               |
|---------------|-----------------------------------|
| Alpine        | `Dockerfile.cert-inject-alpine`   |
| Debian/Ubuntu | `Dockerfile.cert-inject-debian`   |

### Alpine Notes

- Uses `update-ca-certificates`
- Outputs CA bundle to `/etc/ssl/certs/ca-certificates.crt`

### Debian/Ubuntu Notes

- Uses `update-ca-certificates`
- Same output path as Alpine
- You must mount your `.crt` files into the container at `/certs`. They must have a `.crt` extension and be in PEM for