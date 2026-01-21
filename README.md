# n8n + Ollama Local Setup with Corporate Certificates

A production-ready Docker Compose setup for running n8n with local Ollama LLM and HAProxy HTTPS reverse proxy, featuring full support for corporate SSL/TLS certificates.

**Based on:** [n8n Self-hosted AI Starter Kit](https://github.com/n8n-io/self-hosted-ai-starter-kit)

## Features

✅ **n8n** - Open-source workflow automation platform with 400+ integrations
✅ **Ollama** - Local LLM inference (llama3.2 pre-configured)
✅ **Qdrant** - Vector database for AI embeddings
✅ **PostgreSQL** - Database backend
✅ **HAProxy** - HTTPS reverse proxy with SSL termination
✅ **Corporate Certificates** - Built-in support for custom CA certificates
✅ **GPU Support** - CPU, NVIDIA GPU, and AMD GPU (ROCm) profiles
✅ **Custom Dockerfiles** - Extensible container builds with certificate injection

## Quick Start

### Prerequisites

- Docker/Podman installed
- For GPU support: NVIDIA GPU with drivers or AMD ROCm

### 1. Clone Repository

```bash
git clone git@github.com:devops-ind/n8n-ollama-local.git
cd n8n-ollama-local
```

### 2. Configure Environment

```bash
cp .env.example .env
# Edit .env if needed
```

### 3. Start Services

**CPU only:**
```bash
podman compose --profile cpu up -d
```

**NVIDIA GPU:**
```bash
podman compose --profile gpu-nvidia up -d
```

**AMD GPU (ROCm):**
```bash
podman compose --profile gpu-amd up -d
```

### 4. Access n8n

- **HTTPS**: https://localhost
- **HTTP**: http://localhost:5678

## Adding Corporate Certificates

1. **Export certificate (PEM format):**
   ```bash
   openssl pkcs12 -in corporate-cert.pfx -cacerts -nokeys -out corporate-ca.pem
   ```

2. **Place in certificates directory:**
   ```bash
   cp corporate-ca.pem certificates/
   ```

3. **Rebuild containers:**
   ```bash
   podman compose --profile cpu build
   podman compose --profile cpu down
   podman compose --profile cpu up -d
   ```

See `certificates/README.md` for detailed export instructions.

## Service Access

| Service | URL | Port |
|---------|-----|------|
| n8n | https://localhost | 443 |
| Ollama API | http://localhost:11434 | 11434 |
| Qdrant | http://localhost:6333 | 6333 |
| PostgreSQL | localhost:5432 | 5432 |

## File Structure

```
├── docker-compose.yml           # Main configuration
├── .env.example                 # Environment template
├── README.md                    # This file
├── DOCKERFILES.md               # Docker build docs
├── haproxy.cfg                  # HAProxy config
├── certificates/                # Corporate certificates
├── certs/                       # HAProxy SSL certs
├── dockerfiles/                 # Custom Dockerfiles
│   ├── Dockerfile.n8n
│   ├── Dockerfile.ollama
│   └── Dockerfile.ollama.rocm
└── n8n/                         # Demo data & workflows
```

## Common Commands

```bash
# View logs
podman compose logs -f n8n

# Stop services
podman compose --profile cpu down

# Rebuild images
podman compose --profile cpu build

# Check certificates
podman exec n8n ls -la /usr/local/share/ca-certificates/
```

## Troubleshooting

### n8n Not Starting
```bash
podman compose logs n8n
```

### Ollama Connection Failed
```bash
podman exec n8n wget -qO- http://ollama:11434/api/tags
```

## Resources

- [n8n Docs](https://docs.n8n.io/)
- [Ollama GitHub](https://github.com/ollama/ollama)
- [Qdrant Docs](https://qdrant.tech/documentation/)

## License

- n8n: Fair Source License
- Ollama: MIT License
- Qdrant: AGPL-3.0 / Commercial
- PostgreSQL: PostgreSQL License
- HAProxy: GPL-2.0

## Support

For issues or questions:
1. Check troubleshooting section
2. Review DOCKERFILES.md
3. Check upstream documentation
4. Open an issue on GitHub

---

**Made with ❤️ for secure local AI automation**
