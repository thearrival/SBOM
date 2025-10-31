# Deployment Guide

## Overview

The SBOM Transparency Check tool is built with a modern full-stack architecture and can be deployed on the Manus platform with a single click.

## Quick Start (Recommended)

### 1. Deploy on Manus Platform

The easiest way to deploy is using the Manus platform:

1. **Create a checkpoint** in the development environment
2. **Click the "Publish" button** in the Management UI
3. **Wait 2-5 minutes** for deployment
4. **Get your live URL** (e.g., `sbom-check.manus.space`)

### 2. Connect Your Domain

To use your custom domain (e.g., `yalla-hack.net`):

#### Using CNAME Record (Recommended)
```
Type: CNAME
Name: @ (or your subdomain)
Value: sbom-check.manus.space
TTL: 3600
```

#### Using A Record
Contact Manus support for the IP address and create:
```
Type: A
Name: @ (or your subdomain)
Value: <Manus IP Address>
TTL: 3600
```

#### Using URL Redirect
In your domain registrar, set up a URL redirect from your domain to the Manus URL.

### 3. Verify Deployment

Wait 24-48 hours for DNS propagation, then visit your domain:
```
https://yalla-hack.net
```

## Self-Hosted Deployment (Advanced)

### Requirements

- **Node.js** 18+ or higher
- **MySQL/MariaDB** 8.0+
- **Docker** (optional, for containerization)
- **Linux server** (Ubuntu 20.04+ recommended)

### Installation Steps

1. **Clone the repository**
```bash
git clone https://github.com/thearrival/yalla-hack-sbom.git
cd yalla-hack-sbom
```

2. **Install dependencies**
```bash
pnpm install
```

3. **Configure environment variables**
```bash
cp .env.example .env.local
# Edit .env.local with your configuration
```

4. **Set up database**
```bash
pnpm db:push
```

5. **Build the application**
```bash
pnpm build
```

6. **Start the server**
```bash
pnpm start
```

The application will be available at `http://localhost:3000`

## Environment Variables

Required environment variables:

```env
# Database
DATABASE_URL=mysql://user:password@localhost:3306/sbom_check

# Authentication
JWT_SECRET=your-secret-key-here
VITE_APP_ID=your-app-id
OAUTH_SERVER_URL=https://your-oauth-server

# Application
VITE_APP_TITLE="SBOM Transparency Check"
VITE_APP_LOGO=https://your-domain/logo.png

# Optional: LLM Integration
BUILT_IN_FORGE_API_KEY=your-api-key
BUILT_IN_FORGE_API_URL=https://api.example.com
```

## Docker Deployment

### Build Docker Image

```bash
docker build -t yalla-hack-sbom:latest .
```

### Run Container

```bash
docker run -p 3000:3000 \
  -e DATABASE_URL=mysql://user:password@db:3306/sbom_check \
  -e JWT_SECRET=your-secret \
  yalla-hack-sbom:latest
```

## Production Checklist

- [ ] Environment variables configured securely
- [ ] Database backed up and optimized
- [ ] SSL/TLS certificates installed
- [ ] Rate limiting configured
- [ ] Logging and monitoring set up
- [ ] Syft and Grype tools installed on server
- [ ] Docker images cached for faster scans
- [ ] Backup strategy implemented

## Troubleshooting

### Port Already in Use
```bash
# Find and kill process on port 3000
lsof -i :3000
kill -9 <PID>
```

### Database Connection Error
```bash
# Verify MySQL is running
mysql -u root -p -e "SELECT 1;"

# Check DATABASE_URL format
mysql://username:password@host:port/database
```

### Syft/Grype Not Found
```bash
# Install Syft
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin

# Install Grype
curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sh -s -- -b /usr/local/bin
```

## Support

For deployment issues, contact: **support@yalla-hack.net**

For Manus platform support, visit: **https://help.manus.im**
