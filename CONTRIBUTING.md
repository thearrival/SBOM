# Contributing to SBOM Transparency Check

Thank you for your interest in contributing to the SBOM Transparency Check project! We welcome contributions from the community.

## Code of Conduct

Please be respectful and constructive in all interactions with other contributors and maintainers.

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/thearrival/yalla-hack-sbom.git
   cd yalla-hack-sbom
   ```

3. **Install dependencies**:
   ```bash
   pnpm install
   ```

4. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Development Workflow

### Running the Development Server

```bash
pnpm dev
```

The application will be available at `http://localhost:3000`

### Database Changes

If you modify the database schema in `drizzle/schema.ts`:

```bash
pnpm db:push
```

### Building for Production

```bash
pnpm build
```

## Making Changes

### Code Style

- Use TypeScript for type safety
- Follow existing code patterns in the project
- Use meaningful variable and function names
- Add comments for complex logic

### Commit Messages

Write clear, descriptive commit messages:

```
feat: Add new vulnerability severity filter
fix: Correct MLPS 2.0 mapping calculation
docs: Update README with new examples
```

### Testing

Before submitting a pull request:

1. Test your changes thoroughly
2. Verify no console errors appear
3. Test with multiple container images
4. Ensure regulatory framework mappings are accurate

## Submitting Changes

1. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

2. **Create a Pull Request** on GitHub with:
   - Clear description of changes
   - Reference to any related issues
   - Screenshots if UI changes

3. **Wait for review** - maintainers will review your PR

## Reporting Issues

Found a bug? Please create an issue with:

- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Container image used for testing
- Screenshots if applicable

## Feature Requests

Have an idea? Open an issue with:

- Clear description of the feature
- Use case and benefits
- Any relevant regulatory framework context

## Questions?

Contact us at **support@yalla-hack.net** for any questions about contributing.

---

**Thank you for helping make SBOM Transparency Check better!** 🚀
