# BountyOps Browser Companion

A lightweight Chromium extension for capturing sanitized page references and turning them into BountyOps-ready asset and finding notes.

**[BountyOps live workspace](https://mdurgun.github.io/bountyops/) · [Main project](https://github.com/mdurgun/bountyops) · [Privacy notice](PRIVACY.md)**

## What it does

- Reads the active tab only after you open the extension.
- Removes URL credentials, query values, and fragments before preparing a reference.
- Creates either an asset reference or a finding lead with your note.
- Copies a Markdown research note or BountyOps-compatible JSON, or downloads JSON to import later.
- Keeps your local Pro library and reusable note template in the current browser profile.
- Includes English and Turkish interface text.

Scanner output is a lead for investigation; the extension does not verify vulnerabilities or authorize testing.

## Install from source

This repository is the extension folder, so after downloading and extracting it, select the repository folder itself in your browser's **Load unpacked** dialog.

1. Download this repository using **Code → Download ZIP** and extract the archive.
2. Open chrome://extensions in Chrome, brave://extensions in Brave, or edge://extensions in Edge.
3. Enable **Developer mode** and choose **Load unpacked**.
4. Select the extracted bountyops-browser-companion folder and pin the extension if you want quick access.

The extension uses Manifest V3 and requires no build step. It is distributed as a source build and is not yet listed in the Chrome Web Store.

## Privacy

Page references and notes are stored locally unless you copy or export them. The extension does not collect browsing history or capture tabs in the background. It strips credentials, query values, and fragments from the page URL.

License activation is not configured yet. When enabled, the extension will send the license key and product ID to Gumroad for verification; captured URLs and notes are not sent. See [PRIVACY.md](PRIVACY.md).

## Pro status

The source includes a local Pro library and reusable note template. Checkout and license activation remain disabled until the maintainer configures a Gumroad product ID and public checkout URL in billing.js. No payment is currently available through this repository.

The AGPL-licensed client code can be modified, including its local Pro check. Pro is offered as a maintained build and convenience, not as tamper-proof DRM.

## Development

Edit the files in the repository and reload the extension from the browser's extensions page. manifest.json describes the required permissions. The extension requests active-tab access only on user action; the Gumroad host permission is used only for license verification.

Bug reports and focused contributions are welcome. Do not include credentials, cookies, private program data, or unredacted vulnerability evidence in public issues.

## License

Copyright (C) 2026 Muhammet Durgun. Licensed under [GNU Affero General Public License v3.0 or later](LICENSE).
