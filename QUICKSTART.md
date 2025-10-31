# Quick Start Guide

Welcome to the SBOM Transparency Check tool! This guide will help you get started in minutes.

## What is SBOM Transparency Check?

A professional demonstration tool that analyzes container images to generate Software Bills of Materials (SBOM) and identify vulnerabilities. It maps findings against:
- **Saudi Arabia's NCA ECC** (Essential Cybersecurity Controls)
- **China's MLPS 2.0** (Multi-Level Protection Scheme)

Perfect for security assessments, compliance audits, and supply chain analysis.

## 5-Minute Setup

### Option 1: Deploy on Manus (Recommended)

1. **Click "Publish"** in the Management UI
2. **Wait 2-5 minutes** for deployment
3. **Get your live URL** - Share it with your team
4. **Point your domain** via DNS CNAME record

Done! Your tool is live.

### Option 2: Local Development

```bash
# 1. Clone the repository
git clone https://github.com/thearrival/yalla-hack-sbom.git
cd yalla-hack-sbom

# 2. Install dependencies
pnpm install

# 3. Set up environment
cp .env.example .env.local
# Edit .env.local with your configuration

# 4. Start development server
pnpm dev

# 5. Open browser
# Visit http://localhost:3000
```

### Option 3: Docker Deployment

```bash
# 1. Build image
docker build -t yalla-hack-sbom:latest .

# 2. Run container
docker run -p 3000:3000 \
  -e DATABASE_URL=mysql://user:pass@localhost/sbom \
  yalla-hack-sbom:latest

# 3. Access application
# Visit http://localhost:3000
```

## Using the Tool

### Step 1: Enter Container Image

In the "Scan Container Image" box, enter:
- `nginx:latest` - Web server
- `python:3.11-slim` - Python runtime
- `pytorch/pytorch:latest` - AI/ML framework
- `ubuntu:22.04` - Base OS image

### Step 2: Click "Analyze"

The tool will:
1. Generate SBOM using Syft
2. Scan vulnerabilities with Grype
3. Map to regulatory frameworks
4. Calculate compliance scores

### Step 3: Review Results

You'll see:
- **Dependencies** - All packages and versions
- **Vulnerabilities** - Severity levels and details
- **NCA ECC Compliance** - Saudi Arabia standards
- **MLPS 2.0 Compliance** - China standards
- **Recommendations** - Actionable fixes

## Container Image Examples

### AI/ML Images
```
pytorch/pytorch:latest
tensorflow/tensorflow:latest
huggingface/transformers:latest
nvidia/cuda:12.0-runtime
```

### Web Servers
```
nginx:latest
nginx:alpine
httpd:latest
node:20-alpine
```

### Databases
```
mysql:8.0
postgres:15-alpine
redis:7-alpine
mongodb:latest
```

### Base Images
```
ubuntu:22.04
alpine:latest
debian:bookworm
centos:7
```

## Key Features

✅ **SBOM Generation** - Complete software inventory
✅ **Vulnerability Scanning** - CVE identification
✅ **Regulatory Mapping** - NCA ECC & MLPS 2.0
✅ **Compliance Scoring** - Automated assessment
✅ **Scan History** - Track past analyses
✅ **Professional UI** - Yalla Hack branding

## Troubleshooting

### Scan Takes Too Long
- Large images (>1GB) may take 5-10 minutes
- Check server resources
- Try smaller images first (e.g., `alpine:latest`)

### "Image Not Found" Error
- Verify image name is correct
- Check Docker Hub for available tags
- Ensure server has internet access

### Database Connection Error
- Verify DATABASE_URL in .env.local
- Check MySQL/MariaDB is running
- Confirm credentials are correct

### Syft/Grype Not Found
```bash
# Install Syft
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin

# Install Grype
curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sh -s -- -b /usr/local/bin
```

## Next Steps

1. **Scan your first image** - Try `nginx:alpine`
2. **Review compliance mappings** - Understand NCA ECC & MLPS 2.0
3. **Export results** - Share reports with stakeholders
4. **Integrate with CI/CD** - Automate security checks
5. **Deploy to production** - Use Manus or self-hosted

## Documentation

- **[README.md](./README.md)** - Project overview
- **[DEPLOYMENT.md](./DEPLOYMENT.md)** - Deployment guide
- **[SECURITY.md](./SECURITY.md)** - Security best practices
- **[CONTRIBUTING.md](./CONTRIBUTING.md)** - Contribution guidelines
- **[userGuide.md](./userGuide.md)** - User guide

## Support

**Email:** support@yalla-hack.net
**GitHub Issues:** https://github.com/thearrival/yalla-hack-sbom/issues

## License

MIT License - See [LICENSE](./LICENSE) for details

---

**Ready to scan?** Start with `nginx:alpine` and see the power of SBOM analysis!
