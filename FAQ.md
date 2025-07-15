### Why not just add certs to my Dockerfile?

Sometimes you can’t — for example:
- You’re using a closed-source image (e.g. Home Assistant)
- You want to inject different certs per environment

### What format do certs need?

- `.crt` extension
- PEM-encoded (beginning with `-----BEGIN CERTIFICATE-----`)

### What if my container expects the CA bundle elsewhere?

You can symlink or set an env var like `REQUESTS_CA_BUNDLE` or `SSL_CERT_FILE`.