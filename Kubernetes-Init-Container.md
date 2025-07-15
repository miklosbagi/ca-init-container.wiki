Use ca-init-container as a Kubernetes `initContainer` to inject CA certs.

### Example Deployment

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
```

Ensure your application respects the CA bundle:
- Use REQUESTS_CA_BUNDLE for Python apps
- Use NODE_EXTRA_CA_CERTS for Node.js

A set of docker-compose specifc [examples](./Examples) may come handy for specific apps.

