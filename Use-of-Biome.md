# How to Contribute to the Project

This project uses [Biome](https://biomejs.dev/) to maintain clean, consistent, and high-quality code. If you'd like to contribute, please follow these guidelines to ensure your changes meet the team's standards.

## Local Validation with Biome

Before submitting your changes, run the following commands to check that your code is properly formatted and free of style issues:

```bash
npm run format        # Automatically formats your code
npm run validate      # Runs linting and checks formatting
```

This helps prevent common issues such as:

- Unused imports

- Unused variables

- Inconsistent code style

## Recommended Contribution Workflow

1. Clone the repository and create a new branch:

```bash
git checkout develop
git pull origin develop
git checkout -b add-your-feature-name
```

2. Write your code and follow the style guide:
- Use single quotes (') in JavaScript/TypeScript.
- Use 2-space indentation.
- Avoid leaving commented or unused code.

3. Validate your code with Biome:

```bash
npm run format
npm run validate
```
4. Commit and push your changes:

```bash
git add .
git commit -m "feat: brief description of your change"
git push origin add-your-feature-name
```

## Automatic Validation (Pending Implementation)

A GitHub Actions workflow is planned to automatically validate code on every push or pull request to the develop branch. This workflow will run Biome to:

- Analyze code (npm run lint)

- Check formatting (npm run check-format)

Once implemented, it will help ensure that all code entering the repository meets the defined standards.

