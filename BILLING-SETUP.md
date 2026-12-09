# BountyOps Pro payment setup

The BountyOps Pro Gumroad product is configured in the extension, but remains a draft and is not for sale. Do not distribute this build as a paid release until the seller publishes the product and verifies a real license activation.

## Planned offer

- Proposed one-time price: **$10**.
- Pro: passive, user-triggered Certificate Transparency lookup; multiple local scope profiles; up to 200 saved captures; up to 20 named note templates.
- Free: sanitized page reference, one local scope profile, explicit-click text/screenshot capture, Markdown notes, and JSON export.

## Owner checklist before launch

1. Confirm the Gumroad product is set to the intended price and contains its License key block.
2. Publish the free extension listing and make sure its privacy, support, store copy, and screenshots match the shipped behavior.
3. Publish the Gumroad product only when the free extension is available for installation and the download/activation instructions are complete.
4. Complete a real low-risk purchase/verification check, then refund it if appropriate. Confirm Gumroad delivers the key and the extension accepts it for this product.
5. Update the checkout URL in `billing.js` if the Gumroad product permalink changes.
6. Never include private API keys, webhook secrets, passwords, or bank details in the extension.

The product ID and checkout URL in `billing.js` are public client-side configuration. License verification sends the entered license key and product ID to Gumroad. The checkout link currently points to the draft product, so it must not be advertised until the product is live.

## Product limits

The extension is AGPL licensed. Pro gating runs in public client code and is not tamper-proof DRM. Paid value should come from ongoing maintenance, support, and useful updates, not a promise that public code cannot be copied.
