# SBOM Transparency Check

**By Yalla Hack** - Advanced Cybersecurity Solutions

Analyze container images for security vulnerabilities and assess compliance with Saudi Arabia's NCA ECC and China's MLPS 2.0 regulatory frameworks.

![Yalla Hack Logo](client/public/yalla-hack-logo.png)

---

## Overview

SBOM Transparency Check is a professional demonstration tool that automatically generates Software Bill of Materials (SBOM) and identifies security vulnerabilities in container images. It maps findings against two critical regulatory frameworks:

- **Saudi Arabia's NCA ECC** (Essential Cybersecurity Controls 2:2024)
- **China's MLPS 2.0** (Multi-Level Protection Scheme 2.0)

This tool enables organizations to make informed, compliant decisions in Sino-Gulf tech partnerships.

---

## Key Features

✅ **SBOM Generation** - Automatically catalog all software components and dependencies using Syft

✅ **Vulnerability Scanning** - Identify security vulnerabilities with severity ratings using Grype

✅ **Regulatory Mapping** - Map findings to NCA ECC and MLPS 2.0 controls with compliance recommendations

✅ **Compliance Scoring** - Automatic calculation of compliance scores (0-100) based on vulnerability severity

✅ **Scan History** - Track and review all previous container image analyses

✅ **Real-time Updates** - Live status updates during scanning operations

✅ **Professional UI** - Dark theme optimized for technical presentations

---

## Technology Stack

- **Frontend:** React 19 + TypeScript + Tailwind CSS 4
- **Backend:** Node.js + Express + tRPC 11
- **Database:** MySQL with Drizzle ORM
- **Security Tools:** Syft + Grype
- **Authentication:** OAuth with secure session management
- **Deployment:** Enterprise-grade infrastructure with global CDN

---

## Deployment

### Option 1: Manus Platform (Recommended)

1. Click the **Publish** button in the Management UI
2. Wait for deployment (2-5 minutes)
3. Get your live URL
4. Point your domain via DNS CNAME record

### Option 2: Self-Hosted VPS

Requires Node.js 22+, MySQL, and SSH access. Contact Yalla Hack for detailed deployment guide.

---

## Usage

1. **Sign In** - Authenticate with your credentials
2. **Enter Container Image** - Provide image name (e.g., "pytorch/pytorch:latest")
3. **Start Analysis** - Click "Analyze" to begin scanning
4. **Review Results** - View SBOM, vulnerabilities, and compliance mappings
5. **Export Report** - Generate compliance documentation

---

## Supported Container Registries

- Docker Hub
- GitHub Container Registry
- Amazon ECR
- Google Container Registry
- Any OCI-compliant registry

---

## Compliance Frameworks

### NCA ECC Controls
- Vulnerability Management - Identification
- Vulnerability Management - Assessment
- Vulnerability Management - Remediation
- Software Supply Chain Security
- Container Security
- Patch Management
- Asset Inventory

### MLPS 2.0 Controls
- Security Vulnerability Management
- Third-Party Component Management
- System Integrity Protection
- Cloud Infrastructure Security
- Container Security Controls
- Security Audit and Compliance
- Configuration and Patch Management

---

## Support

For questions, feature requests, or technical support, contact Yalla Hack.

---

## License

© 2025 Yalla Hack. All rights reserved.

**Designed for Black Hat MEA and high-level technical forums**
