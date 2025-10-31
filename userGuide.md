# SBOM Transparency Check - User Guide

**Website URL:** https://yalla-hack.net

**Purpose:** Analyze container images for security vulnerabilities and assess compliance with Saudi Arabia's NCA ECC and China's MLPS 2.0 regulatory frameworks.

**Access:** Login required for all scanning features.

---

## Powered by Yalla Hack

**Technology Stack:**
- **Frontend:** React 19 + TypeScript + Tailwind CSS 4 + shadcn/ui components
- **Backend:** Node.js + Express + tRPC 11 for type-safe API
- **Database:** MySQL with Drizzle ORM for scan history and compliance data
- **Security Tools:** Syft (SBOM generation) + Grype (vulnerability scanning)
- **Authentication:** Secure session management with OAuth
- **Deployment:** Enterprise-grade infrastructure with global CDN

Yalla Hack combines cutting-edge security analysis tools with modern web technologies to deliver enterprise-grade compliance reporting for Sino-Gulf tech partnerships.

---

## Using Your Website

### Scanning Container Images

1. **Sign In:** Click "Sign In" in the top-right corner to authenticate
2. **Enter Image:** Type a container image name in the input field (e.g., "pytorch/pytorch:latest" or "nginx:alpine")
3. **Start Analysis:** Click "Analyze" to begin scanning
4. **View Results:** You'll be redirected to the scan results page automatically

The tool supports Docker Hub, GitHub Container Registry, and any OCI-compliant registry. Scanning typically takes 2-5 minutes depending on image size.

### Understanding Results

**Vulnerability Summary:** See total packages scanned and vulnerabilities grouped by severity (Critical, High, Medium, Low).

**SBOM Tab:** View the complete Software Bill of Materials listing all software components and dependencies.

**NCA ECC Tab:** Review compliance mappings to Saudi Arabia's Essential Cybersecurity Controls with specific control IDs and recommendations.

**MLPS 2.0 Tab:** Check alignment with China's Multi-Level Protection Scheme Level 3 requirements with detailed compliance status.

Each framework tab shows compliance scores (0-100), affected packages, and actionable recommendations for remediation.

### Accessing Scan History

Click "Scan History" in the header to view all your previous scans. Each entry shows the container image, scan status, vulnerability counts, and compliance scores. Click any scan card to view full details.

---

## Managing Your Website

### Viewing Live Preview

Open the **Preview** panel from the Management UI to see your website in action. The preview maintains login state for testing authenticated features.

### Monitoring Usage

Access the **Dashboard** panel to view:
- Website visibility settings (public/private)
- Analytics showing unique visitors and page views
- Scan activity metrics

### Database Management

Use the **Database** panel to:
- View scan records and compliance mappings
- Export data for external analysis
- Access full connection info (enable SSL for production)

### Configuration

Navigate to **Settings** to:
- **General:** Update website title and logo (VITE_APP_TITLE, VITE_APP_LOGO)
- **Domains:** Modify the auto-generated domain (xxx.manus.space) or bind custom domains
- **Secrets:** Manage environment variables safely

---

## Next Steps

Contact Yalla Hack to request changes or add features. Consider generating PDF compliance reports for stakeholder presentations at Black Hat MEA and similar forums.
