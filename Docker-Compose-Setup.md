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

After running docker-compose up, verify the marker file exists: `ls ./ssl-out/generated-by-cainit-*`

✅ If present, injection was successful.

## ☸️ **Kubernetes Init Container**

```markdown
# Kubernetes Init Container

Use ca-init-container as a Kubernetes `initContainer` to inject CA certs.

## Example Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  template:
    spec:
      volumes:
        - name: ca-certs
          emptyDir: {}
        - name: my-certs
          configMap:
            name: my-ca-certs
      initContainers:
        - name: ca-init
          image: <your-built-image>
          volumeMounts:
            - mountPath: /certs
              name: my-certs
            - mountPath: /output-certs
              name: ca-certs
      containers:
        - name: app
          image: your-app
          volumeMounts:
            - mountPath: /etc/ssl
              name: ca-certs

Ensure your application respects the CA bundle:
	•	Use REQUESTS_CA_BUNDLE for Python apps
	•	Use NODE_EXTRA_CA_CERTS for Node.js

## 🔍 **How it Works**

```markdown
# How it Works

The init container:

1. Scans the `/certs` folder for `.crt` files
2. Copies them into the system trust store
3. Runs `update-ca-certificates`
4. Outputs the CA bundle to `/output-certs/certs/ca-certificates.crt`
5. Writes a marker file to confirm injection

---

## Marker File

Example: `/output-certs/generated-by-cainit-20250714-152200`  
Presence of this file confirms successful injection.

# Troubleshooting

### ❌ My app doesn't trust the certs

- Did you mount the right CA bundle path?
- Try setting the env var: `REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt`

---

### ❌ I don’t see the marker file

- Confirm your certs are readable and end in `.crt`
- Check init container logs for errors
- Ensure volumes are mounted properly

---

### 🧪 Debugging Tips

- Use `docker exec` to inspect `/etc/ssl/certs/`
- Test with `curl -v https://your.internal.service`

# FAQ

### Why not just add certs to my Dockerfile?

Sometimes you can’t — for example:
- You’re using a closed-source image (e.g. Home Assistant)
- You want to inject different certs per environment

---

### What format do certs need?

- `.crt` extension
- PEM-encoded (beginning with `-----BEGIN CERTIFICATE-----`)

---

### What if my container expects the CA bundle elsewhere?

You can symlink or set an env var like `REQUESTS_CA_BUNDLE` or `SSL_CERT_FILE`.