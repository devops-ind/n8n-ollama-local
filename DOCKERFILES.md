# Docker Setup with Corporate Certificate Support

This project now uses custom Dockerfiles to build n8n and Ollama containers with built-in support for corporate SSL/TLS certificates.

## Project Structure

```
n8n/
├── dockerfiles/
│   ├── Dockerfile.n8n                    # n8n with certificate support
│   ├── Dockerfile.ollama                 # Ollama with certificate support
│   └── Dockerfile.ollama.rocm            # Ollama ROCm (AMD GPU) with certificates
├── certificates/
│   ├── README.md                         # Instructions for adding certificates
│   └── .gitkeep                          # Placeholder (keep this directory in git)
├── docker-compose.yml                    # Compose config using Dockerfiles
├── haproxy.cfg                           # HAProxy reverse proxy config
└── certs/                                # SSL certificates for HAProxy
```

## How It Works

### Custom Dockerfiles

Each Dockerfile extends the base image and:

1. **Installs certificate tools** - `ca-certificates`, `update-ca-certificates`
2. **Copies corporate certificates** - From the `certificates/` directory
3. **Updates system CA bundles** - Makes certificates available to all applications
4. **Sets environment variables** - Configures Node.js and other tools to use the certificates

### n8n Container (Dockerfile.n8n)

```dockerfile
FROM n8nio/n8n:latest
# ... certificate installation ...
ENV NODE_EXTRA_CA_CERTS=/etc/ssl/certs/ca-certificates.crt
```

**Key features:**
- Extends the official n8n image
- Installs certificates into the system trust store
- Sets `NODE_EXTRA_CA_CERTS` for Node.js SSL/TLS verification
- Maintains the original n8n entry point

### Ollama Containers

**CPU/GPU variants:**
- `Dockerfile.ollama` - For CPU and NVIDIA GPU
- `Dockerfile.ollama.rocm` - For AMD GPU (ROCm)

Both install certificates and expose port 11434.

## Adding Corporate Certificates

### 1. Export Your Certificate

From Windows, macOS, or Linux - export your corporate root CA certificate in PEM format.

Examples:
```bash
# From pfx file
openssl pkcs12 -in certificate.pfx -cacerts -nokeys -out corporate-ca.pem

# From DER format
openssl x509 -inform DER -in cert.der -out cert.pem

# Export from Windows certificate store (PowerShell)
# See certificates/README.md for detailed instructions
```

### 2. Place Certificate in Directory

```bash
cp corporate-root-ca.pem /Users/jitinchawla/Data/projects/n8n/certificates/
# or
cp corporate-root-ca.crt /Users/jitinchawla/Data/projects/n8n/certificates/
```

Supported formats:
- `.crt` - PEM-encoded X.509 certificate
- `.pem` - Privacy Enhanced Mail format

### 3. Rebuild Containers

```bash
# Stop current containers
podman compose --profile cpu down

# Rebuild with certificates
podman compose --profile cpu build

# Start containers
podman compose --profile cpu up -d
```

### 4. Verify Certificates

```bash
# Check n8n
podman exec n8n ls -la /usr/local/share/ca-certificates/
podman exec n8n cat /etc/ssl/certs/ca-certificates.crt | grep "corporate"

# Check Ollama
podman exec ollama ls -la /usr/local/share/ca-certificates/
podman exec ollama cat /etc/ssl/certs/ca-certificates.crt | grep "corporate"
```

## Docker Compose Configuration

The `docker-compose.yml` uses `build` instead of `image` for services:

```yaml
n8n:
  build:
    context: .
    dockerfile: dockerfiles/Dockerfile.n8n
  # ... rest of config

ollama-cpu:
  build:
    context: .
    dockerfile: dockerfiles/Dockerfile.ollama
  # ... rest of config
```

### Profiles

Run containers with profile-specific configurations:

```bash
# CPU only (default)
podman compose --profile cpu up -d

# NVIDIA GPU
podman compose --profile gpu-nvidia up -d

# AMD GPU (ROCm)
podman compose --profile gpu-amd up -d
```

## Building Images

### Manual Build

```bash
# Build all images
podman compose --profile cpu build

# Build specific image
podman build -t n8n-custom -f dockerfiles/Dockerfile.n8n .
```

### Build Arguments

Future support for build arguments:

```dockerfile
ARG CERT_DIR=certificates
COPY ${CERT_DIR} /usr/local/share/ca-certificates/
```

## Environment Variables

The containers set the following for proper certificate handling:

**n8n:**
```
NODE_EXTRA_CA_CERTS=/etc/ssl/certs/ca-certificates.crt
```

**Ollama:**
- Uses system CA bundle
- No special env vars needed (curl and requests use system certs)

## Troubleshooting

### Certificates Not Loaded

1. Verify certificate format is PEM
2. Check file has `.crt` or `.pem` extension
3. Run `podman compose --profile cpu build` to rebuild
4. Check build logs for errors

### SSL Verification Failures

1. Export certificate correctly (must include full chain)
2. Verify with: `openssl x509 -in cert.pem -text -noout`
3. Ensure certificate is not expired

### Clean Build

```bash
# Remove old images
podman rmi n8n-n8n n8n-ollama-cpu

# Rebuild from scratch
podman compose --profile cpu build --no-cache
```

## Security Notes

- **Do not commit certificates** to version control
- Use `.gitignore` to exclude `.crt` and `.pem` files
- Store certificates securely
- Rotate certificates regularly
- Consider using Docker secrets for production deployments

## Further Customization

### Add More Services

To add certificates to other services:

1. Create a new Dockerfile extending the base image
2. Copy certificate installation steps from existing Dockerfiles
3. Update `docker-compose.yml` to use the new Dockerfile

### Multi-stage Builds

For smaller images, use multi-stage builds:

```dockerfile
FROM n8nio/n8n:latest AS builder
# ... install certificates ...

FROM n8nio/n8n:latest
COPY --from=builder /etc/ssl/certs/ /etc/ssl/certs/
```

## Resources

- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [OpenSSL Certificate Handling](https://www.openssl.org/)
- [Update CA Certificates Linux](https://linux.die.net/man/8/update-ca-certificates)
- [Node.js SSL Options](https://nodejs.org/api/tls.html)

## Support

For detailed certificate export instructions, see `certificates/README.md`.
