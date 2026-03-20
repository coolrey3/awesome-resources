# Development Guide

This document explains how to set up the development environment and maintain this Awesome List.

## Quick Start

```bash
# Install dependencies (creates package-lock.json if missing)
npm install

# For CI or clean installs (uses existing package-lock.json)
npm ci

# Run all checks
npm test

# Lint Markdown files
npm run lint

# Auto-fix Markdown formatting
npm run lint:markdown:fix

# Check for broken links (may take a while)
npm run lint:links
```

## Project Structure

```
awesome-resources/
├── .github/
│   ├── workflows/
│   │   └── ci.yml           # CI/CD pipeline
│   ├── ISSUE_TEMPLATE/      # Issue templates
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml       # Automated dependency updates
├── readme.md                # Main content (Awesome List)
├── contributing.md          # Contribution guidelines
├── code-of-conduct.md       # Code of conduct
├── SECURITY.md              # Security policy
├── create-bookmarks.sh      # Script to generate HTML bookmarks
├── package.json             # Node.js project config & scripts
├── package-lock.json        # Dependency lock file (DO NOT EDIT MANUALLY)
├── .markdownlint.json       # Markdown linting rules
├── .editorconfig            # Editor configuration
└── .gitignore               # Git ignore patterns
```

## Linting & Quality Checks

### Markdown Linting

We use [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) to ensure consistent Markdown formatting.

**Configuration:** `.markdownlint.json`

**Disabled rules:**
- `MD013` (line length) - Awesome lists often have long lines
- `MD033` (inline HTML) - Allowed for badges and special formatting
- `MD041` (first line heading) - Badge comes first
- `MD034` (bare URLs) - Some lists prefer bare URLs
- `MD036` (emphasis instead of heading) - Allowed for special sections

### Shell Script Linting

The `create-bookmarks.sh` script is validated using [ShellCheck](https://www.shellcheck.net/).

Install ShellCheck:
```bash
# macOS
brew install shellcheck

# Ubuntu/Debian
sudo apt-get install shellcheck

# Or use it in CI only
```

### Link Checking

We use [markdown-link-check](https://github.com/tcort/markdown-link-check) to find broken links.

**Note:** This runs weekly in CI and may fail due to:
- Rate limiting
- Temporary site outages
- Sites blocking automated requests

It's set to `continue-on-error: true` in CI for this reason.

## CI/CD Pipeline

GitHub Actions runs automatically on:
- **Push to master** - Lints Markdown and shell scripts
- **Pull Requests** - Same checks as push
- **Weekly (Sundays)** - Link checking + all other checks

### Workflow Jobs

1. **lint-markdown** - Validates Markdown formatting
2. **lint-shell** - Checks shell script quality
3. **check-links** - Finds broken links (weekly only)
4. **validate-awesome** - Ensures compliance with [Awesome List guidelines](https://github.com/sindresorhus/awesome/blob/main/pull_request_template.md)

## Maintenance Tasks

### Checking for Broken Links

Links naturally break over time. To check locally:

```bash
npm run lint:links
```

**Tip:** This can take 5-10 minutes and may hit rate limits. Consider checking sections individually by editing the script temporarily.

### Updating Dependencies

```bash
# Check for outdated packages
npm outdated

# Update to latest within package.json constraints
npm update

# Update to latest versions (may need package.json edits)
npm install markdownlint-cli2@latest markdown-link-check@latest
```

### Generating Bookmarks

The `create-bookmarks.sh` script generates an HTML bookmarks file that can be imported into browsers:

```bash
./create-bookmarks.sh
# Creates bookmarks.html
```

This extracts links from `readme.md` and formats them as browser bookmarks.

## Adding New Content

See [contributing.md](contributing.md) for content guidelines.

**Quick checklist:**
- [ ] Add to appropriate section
- [ ] Include brief description
- [ ] Update table of contents if adding new section
- [ ] Run `npm test` before committing
- [ ] Ensure CI passes

## Troubleshooting

### `npm ci` fails

Make sure you're using Node.js v18 or higher:
```bash
node --version
```

### ShellCheck not found

Install it via your package manager or skip the test locally (CI will catch issues).

### Link checker times out

This is normal for large lists. The weekly CI run handles it.

## Resources

- [Awesome List Guidelines](https://github.com/sindresorhus/awesome/blob/main/pull_request_template.md)
- [Markdown Guide](https://www.markdownguide.org/)
- [ShellCheck Wiki](https://github.com/koalaman/shellcheck/wiki)
