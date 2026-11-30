# Contributing

## Reporting a problem

Open an issue with:

- What you did, what you expected, and what happened.
- Browser, operating system, and selected effect.
- The adjustment and color values, input dimensions, and export format/scale.
- A screenshot or a non-sensitive sample image where helpful.

## Making a change

1. Fork the repository and create a branch.
2. Edit `index.html`. Keep the application self-contained and dependency-free.
3. Follow [Development notes](docs/DEVELOPMENT.md) and run the relevant checks in [Testing](docs/TESTING.md).
4. Keep interface text, comments, commit messages, and documentation in English.
5. Update the user guide for behavior changes and add an entry to `CHANGELOG.md`.
6. Open a pull request explaining the problem, the final behavior, and how you checked it.

## Style

- Preserve the flat grayscale interface, fixed canvas, and compact controls.
- Use Plus Jakarta Sans Regular and Medium only.
- Keep the Effects gallery as one list without tabs.
- Keep export settings visible on desktop.
- Use readable English labels and accessible names for icon buttons and value fields.
- Keep font attribution and license text with the embedded font data.
- Do not add accounts, analytics, external APIs, or a build system without discussing the need first.
