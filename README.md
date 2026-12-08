# Userscripts

A collection of practical, performance-conscious userscripts that improve website usability, refine interfaces, and automate repetitive browser tasks.

The scripts in this repository are developed primarily for **Tampermonkey**. Each project is maintained independently, with its own documentation, version history, installation instructions, and update metadata.

## Script catalog

Published scripts will be listed here as they are added.

| Script | Description | Install |
|---|---|---|
| No scripts published yet | New userscripts will appear in this catalog. | — |

Browse the [\`scripts/\`](scripts/) directory for individual projects.

## Installation

1. Install [Tampermonkey](https://www.tampermonkey.net/) in a supported browser.
2. Open the folder of the userscript you want to use.
3. Read that script's \`README.md\` for its purpose, supported pages, permissions, and known limitations.
4. Open its \`.user.js\` file from the repository's **Raw** view.
5. Tampermonkey will display the installation screen. Review the requested permissions and select **Install**.

Only install scripts you trust. Review the source and permissions before installing.

## Updates

Published scripts include version and update metadata in their userscript headers.

- Tampermonkey uses each script's declared update and download URLs to check for updates.
- Update availability depends on the script metadata and Tampermonkey's update settings.
- Release notes and behavior changes are documented in the individual script's README or changelog when applicable.

Do not rename or move a published script without updating its metadata URLs and documentation.

## Repository structure

\`\`\`text
userscripts/
├── README.md
└── scripts/
    └── <script-name>/
        ├── <script-name>.user.js
        └── README.md
\`\`\`

Each userscript lives in its own directory. A script may include additional files when they are required at runtime.

## Development principles

Userscripts in this repository follow these principles:

- **Purposeful:** solve a specific, documented problem without changing unrelated website behavior.
- **Performance-conscious:** avoid unnecessary polling, broad DOM observation, repeated queries, and expensive layout work.
- **Minimal permissions:** request only the Tampermonkey APIs and host access required by the script.
- **Privacy-aware:** no telemetry or external data transfer by default. Any required external request or data handling must be documented.
- **Maintainable:** use clear structure, predictable initialization, safe cleanup, and versioned releases.
- **Accessible:** consider keyboard interaction, focus behavior, responsive layouts, and appropriate accessibility attributes when adding UI.
- **Compatible:** target Tampermonkey first. Compatibility with other userscript managers is stated only when verified.

### Code and comments

- Use clear English identifiers for variables, functions, and classes.
- Write code comments in **Turkish**, only when an explanation is genuinely useful.
- Prefer comments that explain *why* a non-obvious decision exists, not comments that repeat what the code already says.
- Avoid redundant comments, stale notes, and unnecessary TODO markers.

## Permissions and security

Every script documents its matching pages and requested permissions in its metadata and individual README.

- Review \`@match\`, \`@grant\`, and \`@connect\` before installation.
- Prefer the least-privilege approach.
- Do not embed credentials, API keys, or personal session data in source code.
- Treat page content and external responses as untrusted input.
- Avoid unsafe HTML insertion and other DOM-based injection risks.

## Reporting an issue

If a script does not work as expected, [open an issue](https://github.com/borakaragedik/userscripts/issues).

Please include:

- The script name and version.
- The affected website URL (remove private or sensitive parts).
- Browser and Tampermonkey versions.
- Steps to reproduce the problem.
- Relevant console errors, with personal information and tokens removed.

For feature requests, describe the problem you are trying to solve and the expected behavior.

## Author

**Bora Karagedik**

- GitHub: [@borakaragedik](https://github.com/borakaragedik)
- Website: [jorhil.com](https://jorhil.com)

---

This repository is maintained by Bora Karagedik. Individual scripts may include additional notices or requirements in their own directories.
