<p align="center"><img src="brand/bountyops-wordmark.svg" alt="BountyOps — Scope-first Security Research" width="520"></p>

# BountyOps Browser Companion

A Manifest V3 browser extension for authorized security research. It detects the active page with a callback-based lookup and shows the site origin at the top and the sanitized page URL below before loading local settings, then helps prepare a portable evidence note for [BountyOps](https://mdurgun.github.io/bountyops/).

## What it does

- Redacts URL credentials, query values, and fragments before displaying or exporting a page reference.
- Checks the active hostname against local include and exclude rules. Exclusions take priority; wildcard rules cover subdomains, not the apex.
- Captures selected page text only when you press the button.
- Captures the visible tab screenshot only on request; download it separately after reviewing it for secrets and personal data.
- Creates Markdown notes or BountyOps-compatible JSON for assets and finding leads.
- Keeps scope profiles, language, templates, and optional saved captures in the browser profile.

The extension does **not** run scanners, send requests to targets, read pages in the background, prove authorization, or confirm vulnerabilities. Scope labels are reminders, not permission.

## Install from source

1. Download this repository using **Code → Download ZIP**, then extract it.
2. Open `chrome://extensions`, `brave://extensions`, or `edge://extensions`.
3. Turn on **Developer mode** and select **Load unpacked**.
4. Choose the extracted repository folder containing `manifest.json`.
5. Pin the extension, open a normal HTTP/HTTPS page, and click the BountyOps icon.

The extension is currently available as source from GitHub for manual installation. Microsoft Edge Add-ons is a no-fee store route; a developer account and store review are still required before it appears in the store. The Chrome Web Store requires a one-time developer registration fee. Updates from GitHub require downloading and loading the new folder, or using **Reload** after replacing local files.

## Free and Pro

Free includes sanitized page references, one local scope profile, selected text and screenshot capture on click, Markdown notes, and BountyOps JSON export.

Pro adds user-triggered passive Certificate Transparency lookup, multiple local scope profiles, a local capture library (up to 200 entries), and up to 20 reusable templates. The proposed price is $10 one time. The Gumroad product is still a draft; checkout and license activation must be verified before the paid release. Client-side license checks are not tamper-proof.

## Data and privacy

See [PRIVACY.md](PRIVACY.md). Captures are not sent to BountyOps or a remote server. Exported JSON and screenshots are saved only when you choose to copy or download them.

## License

GNU Affero General Public License v3.0 or later. See [LICENSE](LICENSE).
