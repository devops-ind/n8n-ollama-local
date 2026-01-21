# Corporate Certificates

This directory contains corporate SSL/TLS certificates that will be injected into the Docker containers.

## How to Add Your Corporate Certificates

### Supported Certificate Formats

- `.crt` - PEM-encoded X.509 certificate
- `.pem` - Privacy Enhanced Mail format certificate

### Steps to Add Certificates

1. **Export your corporate root CA certificate:**
   ```bash
   # Example: Export from browser or certificate store
   # Save as: corporate-root-ca.crt or corporate-root-ca.pem
   ```

2. **Place certificate files in this directory:**
   ```bash
   cp /path/to/corporate-root-ca.crt /Users/jitinchawla/Data/projects/n8n/certificates/
   ```

3. **Rebuild and restart containers:**
   ```bash
   # Rebuild images with certificates
   podman compose --profile cpu build

   # Restart containers
   podman compose --profile cpu down
   podman compose --profile cpu up -d
   ```

### File Naming Convention

Use descriptive names for your certificates:
- `corporate-root-ca.crt`
- `corporate-intermediate-ca.crt`
- `custom-trusted-root.pem`

### Common Certificate Export Methods

#### From Windows Certificate Store
```powershell
# Export root CA
$store = New-Object System.Security.Cryptography.X509Certificates.X509Store("Root", "LocalMachine")
$store.Open("ReadOnly")
$certs = $store.Certificates.Find("FindByThumbprint", "thumbprint-here", $false)
# Save as .crt or .pem
```

#### From macOS Keychain
```bash
security export-cert -k /Library/Keychains/System.keychain -t certs -f pemseq -o corporate-ca.pem
```

#### From Linux Certificate Store
```bash
cp /etc/ssl/certs/ca-bundle.crt corporate-ca.crt
```

#### From pfx/p12 File
```bash
openssl pkcs12 -in certificate.pfx -cacerts -nokeys -out corporate-ca.pem
openssl x509 -inform PEM -in corporate-ca.pem -out corporate-ca.crt
```

## Verification

After rebuilding containers, verify certificates are installed:

```bash
# Check n8n certificates
podman exec n8n sh -c 'ls -la /usr/local/share/ca-certificates/'

# Check Ollama certificates
podman exec ollama sh -c 'ls -la /usr/local/share/ca-certificates/'
```

## Troubleshooting

### Certificates Not Loading
- Ensure files have `.crt` or `.pem` extension
- Run `podman compose --profile cpu build` to rebuild
- Check Dockerfile logs for errors during build

### SSL Verification Errors
- Verify certificate is in PEM format (not DER)
- Convert if needed: `openssl x509 -inform DER -in cert.der -out cert.pem`
- Ensure certificate includes the full chain

### Environment Variable
The containers are configured with `NODE_EXTRA_CA_CERTS=/etc/ssl/certs/ca-certificates.crt` for n8n to use system certificates in Node.js.
