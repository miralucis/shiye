# Shiye · Pick Up the Pages · 拾页

A local viewer and extractor for ChatGPT conversation exports.

## Use

1. Unzip the download.
2. Double-click `拾页.html`.
3. Drag your ChatGPT export ZIP into the page, or choose the export file when prompted.
4. Try the built-in fictional sample before using your own export.

## Privacy

- The tool is a single HTML file and runs locally.
- Its Content Security Policy includes `connect-src 'none'`, blocking network requests.
- Chats, file names, and search terms are not written to browser storage.
- Only when you switch languages does the browser save `shiye.language`, with the value `zh` or `en`.
- Do not publish your full ChatGPT export or upload it to a third-party site you do not trust.

## Two extraction modes

- **Visible text**: cleaner output, suitable for organising and later training.
- **Original-script compatibility**: broader output that may include hidden, analysis, or tool records, suitable for archival retention.

Collecting everything and collecting cleanly are different jobs. Do not mix them up.

## Offline check

After downloading, disconnect from the network, double-click `拾页.html`, and try the built-in sample. If it opens, switches language, and exports the sample, it does not depend on the network.

## Checksum

SHA-256 of `拾页.html`:

`760734477e58bdc9daea7efbf01b3f0ac4a0d417a3160286a1e09fa8082f6875`

## Credits and licence

- Design: Layara
- Concept and audit: Bibi (Baize)
- Code: Codex

This project is released under the MIT License. See `LICENSE`.

Shiye is an independent tool. It is not affiliated with or endorsed by OpenAI. ChatGPT is a trademark of its respective owner; this tool only processes files exported by the user.
