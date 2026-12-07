# Expense-Claim-Backup-Tool

A single-file, offline tool that compiles expense receipts and approvals (PDF, JPG, PNG) into one downloadable backup PDF for an expense claim. Everything runs in the browser: no server, no uploads, no build step.

## Use

1. Open `index.html` in a modern browser (Chrome or Edge 90+, Firefox 90+, Safari 15+), or host it on GitHub Pages.
2. Enter the claimant name and add expenses. Drop files into the Invoice, Approval, Payment Evidence and Other slots.
3. Check the warnings, then click **Generate backup PDF**.

Claim details and attachment drafts are saved in the browser. Use **Export JSON** for a portable copy of the claim details (attachments are not included).

## Notes

- pdf-lib is inlined, so the file works with no internet connection.
- Totals are shown per currency; amounts in different currencies are never added together.
- Amount-in-words uses the international scale.
- Text outside Latin-1 is shown as `?` in the PDF.
- Files over 10 MB show a confirmation; adjust `CONFIG` at the top of the script to change the limit, currencies, categories or page size.
