# Contributing Guide

Thank you for your interest in contributing to this project!

## Getting Started

1. Fork the repository and clone it locally.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

## Development Workflow

1. Create a new branch for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. Make your changes and ensure existing tests pass:
   ```bash
   npm test
   ```
3. Commit your changes following the [Conventional Commits](https://www.conventionalcommits.org/) format:
   ```
   feat: add new feature
   fix: correct a bug
   docs: update documentation
   ```
4. Push your branch and open a pull request against `main`.

## Code Style

- Follow the existing code style in the project.
- Run the linter before submitting:
  ```bash
  npm run lint
  ```
- Format your code:
  ```bash
  npm run format
  ```

## Pull Request Guidelines

- Keep PRs focused on a single change.
- Include a clear description of what the PR does and why.
- Link any related issues in the PR description (e.g., `Closes #123`).
- Ensure all CI checks pass before requesting a review.

## Reporting Issues

When filing a bug report, please include:
- A clear, descriptive title.
- Steps to reproduce the issue.
- Expected vs. actual behavior.
- Browser/OS version if relevant.

## Questions

If you have questions, open a discussion or reach out to the maintainers.
