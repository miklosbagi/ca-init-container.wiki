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