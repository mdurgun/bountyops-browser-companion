# Privacy notice

BountyOps Browser Companion is designed to keep captured research context in the browser profile where it was created.

## Data handled

When you open the extension, it reads the active tab URL to prepare a page reference. It removes URL credentials, query parameter values, and fragments. A note you type and the sanitized reference are kept in the popup until you copy, download, or save them to the local Pro library.

Saved notes, the local Pro library, language choice, and note template are stored using the browser's local extension storage. They are not synchronized by this extension.

## External requests

The extension does not send captured page references or notes to BountyOps, Gumroad, or another server.

If license activation is configured and you choose to activate or revalidate a license, the extension sends the license key and product ID to Gumroad's license verification endpoint. Gumroad handles that request under its own privacy terms.

## Permissions

- activeTab: read the current tab URL after you open the extension.
- clipboardWrite: copy a note or JSON when you press a copy button.
- storage: keep preferences, license state, and locally saved notes in this browser profile.
- https://api.gumroad.com/*: verify a license key when activation is configured.

No background page capture, browsing-history access, analytics, or BountyOps cloud account is used.

## Contact

For privacy questions, open an issue in the [GitHub repository](https://github.com/mdurgun/bountyops-browser-companion/issues). Do not include private vulnerability details or account credentials.
