The init container:

1. Scans the `/certs` folder for `.crt` files
2. Copies them into the system trust store
3. Runs `update-ca-certificates`
4. Outputs the CA bundle to `/output-certs/certs/ca-certificates.crt`
5. Writes a marker file to confirm injection

## Marker File

Example: `/output-certs/generated-by-cainit-20250714-152200`  
Presence of this file confirms successful injection.
