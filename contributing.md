# Contribution Guidelines

Please note that this project is released with a
[Contributor Code of Conduct](code-of-conduct.md). By participating in this
project you agree to abide by its terms.

---

## Development Setup

This project includes linting and validation tools to ensure quality and consistency.

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- [ShellCheck](https://www.shellcheck.net/) (for shell script validation)

### Getting Started

1. Fork and clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Run linting checks:
   ```bash
   npm run lint              # Lint Markdown files
   npm run lint:links        # Check for broken links
   npm test                  # Run all checks
   ```

4. Auto-fix Markdown issues:
   ```bash
   npm run lint:markdown:fix
   ```

### Testing the Bookmark Generator

The repository includes a shell script to generate HTML bookmarks:

```bash
./create-bookmarks.sh
```

This creates `bookmarks.html` which can be imported into your browser.

---

## Contribution Guidelines

Ensure your pull request adheres to the following guidelines:

- **Content Quality**
  - Include a description of the link you're adding if possible
  - Ensure links are working and lead to legitimate resources
  - Add items to the appropriate category
  - Use the ⭐ emoji only for truly exceptional resources

- **Formatting**
  - Follow the existing Markdown formatting style
  - If you're changing section headers, ensure you update the table of contents at the top
  - If you're adding a new section, ensure you give it a unique name
  - Run `npm run lint:markdown:fix` to auto-fix formatting issues

- **Testing**
  - Run `npm test` before submitting your PR
  - Ensure all CI checks pass

Thank you for your suggestions!

## Updating your PR

A lot of times, making a PR adhere to the standards above can be difficult.
If the maintainers notice anything that we'd like changed, we'll ask you to
edit your PR before we merge it. There's no need to open a new PR, just edit
the existing one. If you're not sure how to do that,
[here is a guide](https://github.com/RichardLitt/knowledge/blob/master/github/amending-a-commit-guide.md)
on the different ways you can update your PR so that we can merge it.
