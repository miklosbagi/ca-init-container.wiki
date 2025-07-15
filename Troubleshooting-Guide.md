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

