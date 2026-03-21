# Development Guide

This guide is for maintainers and contributors who want to understand the project structure and development workflow.

## Prerequisites

- Node.js 20 or later
- npm (comes with Node.js)
- Git
- shellcheck (for shell script linting)

## Quick Start

```bash
# Clone the repository
git clone https://github.com/coolrey3/awesome-resources.git
cd awesome-resources

# Install dependencies
npm install

# Run linters
npm run lint

# Fix auto-fixable markdown issues
npm run lint:markdown:fix
```

## Available Scripts

| Script | Description |
|--------|-------------|
| `npm run lint` | Run all linters (markdown + shell) |
| `npm run lint:markdown` | Lint markdown files |
| `npm run lint:markdown:fix` | Auto-fix markdown issues |
| `npm run lint:shell` | Lint shell scripts |
| `npm run lint:links` | Check for broken links (slow) |
| `npm test` | Run all tests (same as lint) |

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration:

### Workflows

1. **Lint Markdown** - Runs on every push/PR
   - Validates markdown formatting
   - Checks style consistency

2. **Lint Shell Scripts** - Runs on every push/PR
   - Uses ShellCheck for bash script validation

3. **Check Links** - Runs weekly on schedule
   - Validates all links in README
   - Continues on error (some links may be rate-limited)

4. **Validate Awesome List** - Runs on every push/PR
   - Uses awesome-lint to validate list structure
   - Ensures compliance with awesome-list standards

### Running CI Locally

```bash
# Run what CI runs
npm run lint
npm run lint:links  # Warning: This can be slow
```

## Code Quality Tools

### Markdown Linting

We use `markdownlint-cli2` with custom configuration:

```json
{
  "default": true,
  "MD013": false,  // No line length limit
  "MD033": false,  // Allow inline HTML
  "MD041": false,  // First line doesn't need to be H1
  "MD034": false,  // Allow bare URLs
  "MD036": false   // Allow emphasis for headers
}
```

### EditorConfig

The `.editorconfig` file ensures consistent formatting across editors:
- UTF-8 encoding
- LF line endings
- 2-space indentation
- Trim trailing whitespace

### Dependabot

Automatic dependency updates via Dependabot:
- npm packages: weekly updates
- GitHub Actions: monthly updates

## Project Structure

```
awesome-piracy/
├── .github/
│   ├── workflows/
│   │   └── ci.yml              # CI/CD pipeline
│   ├── ISSUE_TEMPLATE/
│   │   ├── broken-link.md      # Template for broken links
│   │   └── resource-suggestion.md
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml          # Dependency updates config
├── .editorconfig               # Editor configuration
├── .gitignore                  # Git ignore rules
├── .markdownlint.json          # Markdown linting rules
├── CODE_OF_CONDUCT.md          # Code of conduct
├── CONTRIBUTING.md             # Contribution guidelines
├── DEVELOPMENT.md              # This file
├── LICENSE                     # License information
├── README.md                   # Main awesome list
├── SECURITY.md                 # Security policy
├── create-bookmarks.sh         # Bookmark generation script
└── package.json                # Node.js dependencies
```

## Making Changes

### Adding a New Resource

1. Verify the resource is high quality and working
2. Find the appropriate category
3. Add the resource in alphabetical order
4. Use this format: `- [Name](URL) - Brief description.`
5. Run `npm run lint:markdown:fix` to ensure formatting
6. Submit a PR with a clear description

### Adding a New Category

1. Add the category heading in the appropriate section
2. Update the table of contents at the top
3. Ensure alphabetical order where appropriate
4. Add at least 3-5 quality resources to the new category

### Fixing Broken Links

1. Verify the link is actually broken
2. Search for an alternative or updated URL
3. Update the link or remove it if no alternative exists
4. Reference the issue number in your commit message

## Release Process

This project doesn't have formal releases since it's a curated list. Updates are continuous:

1. Changes are made via PRs
2. PRs are reviewed by maintainers
3. Approved PRs are merged to master
4. Changes are immediately live on GitHub

## Maintainer Guidelines

### Reviewing PRs

- [ ] Check that links work
- [ ] Verify quality of resources
- [ ] Ensure proper formatting
- [ ] Check for duplicates
- [ ] Verify table of contents is updated if needed
- [ ] Run CI checks locally if needed

### Handling Issues

- Label issues appropriately (`broken-link`, `enhancement`, etc.)
- Close duplicate issues
- Be welcoming and helpful to new contributors
- Link related issues when applicable

## Community Standards

- **Be respectful** - Follow the Code of Conduct
- **Be helpful** - Guide new contributors
- **Be transparent** - Explain decisions clearly
- **Be responsive** - Try to respond within 48 hours

## Questions?

If you have questions about development:

1. Check existing issues and discussions
2. Open a new issue with the question
3. Tag it with the `question` label

## Resources

- [Awesome List Guidelines](https://github.com/sindresorhus/awesome/blob/main/pull_request_template.md)
- [Markdown Guide](https://www.markdownguide.org/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
