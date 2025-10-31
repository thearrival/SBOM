# SBOM Transparency Check - Project TODO

## Backend Features

- [x] Install Syft and Grype tools in the server environment
- [x] Create database schema for storing scan results and analysis history
- [x] Implement tRPC procedure for container image SBOM generation using Syft
- [x] Implement tRPC procedure for vulnerability scanning using Grype
- [x] Build regulatory framework mapping engine for NCA ECC controls
- [x] Build regulatory framework mapping engine for MLPS 2.0 controls
- [x] Create compliance scoring algorithm based on vulnerability severity and framework requirements
- [x] Implement scan history storage and retrieval
- [x] Add error handling for invalid container images or scan failures

## Frontend Features

- [x] Design and implement professional landing page with Yalla Hack branding
- [x] Create container image input form with validation
- [ ] Build SBOM visualization component showing dependencies tree/graph
- [x] Build vulnerability list component with severity indicators
- [x] Create NCA ECC compliance mapping visualization
- [x] Create MLPS 2.0 compliance mapping visualization
- [ ] Implement side-by-side framework comparison view
- [x] Add scan history page with past analysis results
- [ ] Create detailed vulnerability detail modal/page
- [ ] Add export functionality for reports (PDF/JSON)
- [ ] Implement responsive design for mobile and tablet devices
- [x] Add loading states and progress indicators for long-running scans

## Design & Branding

- [x] Integrate Yalla Hack company logo throughout the application
- [x] Define color palette and typography for professional appearance
- [x] Create custom theme matching Black Hat MEA presentation standards
- [ ] Design professional report templates for export

## Testing & Deployment

- [ ] Test with sample AI container images (e.g., pytorch, tensorflow)
- [ ] Verify accuracy of regulatory framework mappings
- [ ] Test error handling and edge cases
- [ ] Optimize performance for large SBOMs
- [ ] Create user guide documentation
- [ ] Save final checkpoint for deployment
