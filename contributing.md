# Contribution Guidelines

Contributions are welcome and help keep this list accurate, useful, and well-organized. Please read these guidelines before opening a pull request.

## Scope

This list is exclusively for the **Blood** programming language at `blood-lang.org` (`anomalyco/blood`). Please do not submit projects targeting unrelated languages or compilers that share the same name.

## Quality Bar

Every entry should be genuinely useful to Blood developers or users:

- Publicly accessible (open-source repository or usable documentation/tool).
- Non-trivial and working — no empty placeholders, parked domains, or pure marketing copy.
- Clear README or documentation explaining what it does and how to run or use it.

## Formatting Rules

To match the `sindresorhus/awesome` standard and pass `awesome-lint`:

- Use the format: `- [Name](URL) - Description.`
- Use a single ASCII hyphen `-` with a space on each side (` - `), not an en-dash (`–`) or em-dash (`—`).
- Keep descriptions concise, objective, and focused on what the project itself does.
- Start the description with a capital letter and end it with a period (`.`).
- Do not start the description with the item's own name.
- Do not include a trailing slash on bare root domain URLs (use `https://example.com`, not `https://example.com/`).
- Avoid duplicate links anywhere in `readme.md`.
- Keep items sorted alphabetically (case-insensitive) within each section.
- Add only one link per pull request unless multiple links are strongly related and justified.

## Sections

Place your submission in the most specific existing section. Only propose a new section if none of the existing ones fit, and make sure to update `## Contents` to match the exact heading text, order, and anchor slug.

## Checking Locally

If you have Node.js installed, run the linter before opening a pull request:

```sh
npx awesome-lint
```

## Pull Requests

1. Fork this repository and create a new branch.
2. Make your change in `readme.md`.
3. Open a pull request with a brief note explaining what the project is and why it belongs in the list.
