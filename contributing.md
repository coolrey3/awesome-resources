# Contributing to Awesome Piracy

First off, thank you for considering contributing to Awesome Piracy! It's people like you that make this resource valuable for everyone.

Please note that this project is released with a [Contributor Code of Conduct](code-of-conduct.md). By participating in this project you agree to abide by its terms.

## How Can I Contribute?

### Reporting Broken Links

If you find a dead or broken link:

1. Check if an issue already exists for this link
2. If not, [create a new issue](https://github.com/coolrey3/awesome-resources/issues/new?template=broken-link.md) using the "Broken Link Report" template
3. Include the URL, location in the README, and what error you're seeing

### Suggesting New Resources

Have a resource that should be included?

1. Make sure it's not already in the list
2. Ensure it fits the theme and quality standards
3. [Create a new issue](https://github.com/coolrey3/awesome-resources/issues/new?template=resource-suggestion.md) or submit a pull request

### Submitting Pull Requests

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature-name`)
3. Make your changes following our guidelines (see below)
4. Run the linters: `npm run lint`
5. Commit your changes (`git commit -am 'Add some feature'`)
6. Push to the branch (`git push origin feature/your-feature-name`)
7. Create a Pull Request

## Guidelines

### Content Guidelines

- **Quality over quantity** - Only suggest resources you've personally used or verified
- **Keep descriptions brief** - One or two sentences maximum
- **Use proper formatting** - Follow the existing markdown style
- **Star your favorites** - Use :star2: for top picks in each category (sparingly!)
- **Alphabetize within sections** - Keep resources organized
- **Check for duplicates** - Search the list before adding

### Technical Guidelines

- **Test your links** - Make sure all links work before submitting
- **Update the table of contents** - If adding new sections
- **Follow markdown style** - Run `npm run lint:markdown:fix` to auto-fix issues
- **Keep line length reasonable** - For readability
- **Use proper markdown** - No HTML unless necessary

### Running Tests Locally

Before submitting a PR, run:

```bash
# Install dependencies
npm install

# Run markdown linting
npm run lint:markdown

# Fix markdown issues automatically
npm run lint:markdown:fix

# Run shell script linting
npm run lint:shell

# Run all lints
npm run lint
```

## Development Setup

1. Fork and clone the repository
2. Install Node.js (v20 or later recommended)
3. Install dependencies: `npm install`
4. Make your changes
5. Test your changes: `npm test`

## Project Structure

```
awesome-piracy/
├── .github/              # GitHub-specific files
│   ├── workflows/        # CI/CD workflows
│   ├── ISSUE_TEMPLATE/   # Issue templates
│   └── PULL_REQUEST_TEMPLATE.md
├── readme.md             # Main awesome list
├── contributing.md       # This file
├── code-of-conduct.md    # Code of conduct
└── package.json          # Node.js dependencies and scripts
```

## Questions?

If you have questions that aren't covered here, feel free to:

- Open an issue with your question
- Check existing issues to see if it's been answered
- Reach out to the maintainers

## Recognition

Contributors who make significant improvements will be recognized in the README. Thank you for making this resource better!
