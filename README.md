# Better Infocuria

Better Infocuria is a browser extension that improves how you read and cite Court of Justice of the European Union judgments on Infocuria.

GitHub: https://github.com/rafjaf/Infocuria

Chrome Web Store: https://chromewebstore.google.com/detail/better-infocuria/kemkbakjbjfcmaibmbjfkeconcnnnopn

Firefox Add-ons : https://addons.mozilla.org/en-US/firefox/addon/better-infocuria/

![](screenshot.png)

## What it does

- Adds a citation panel with ready-to-copy references, including the paragraph number from which the text was copied.
- Builds a document table of contents for fast navigation within a judgment.
- Highlights structure markers in blue.
- Provides cleaner PDF downloads with friendly filenames.
- **Strip URL**, next to **Download**, opens a stable case URL based on the case number and reopens the same judgment. If you used **Aller au document**, the judgment returns to the focused view.
- Shows a quick info popup when you click the extension icon.
- Displays a brief update banner after new versions are installed.

## Where it runs

- https://infocuria.curia.europa.eu/*

## Limitation

- Currently it only works on the French version of Infocuria.

## Permissions

- downloads: save PDF files with a readable filename.
- clipboardWrite: copy rich citations to the clipboard.
- storage: remember whether the update banner has been shown.

## Development

1. Clone this repo.
2. In Chrome, open chrome://extensions and enable Developer mode.
3. Click “Load unpacked” and select this folder.

## Data protection

Better Infocuria does not collect or transmit personal information. Judgment content and user-selected text are processed locally solely to provide the extension’s citation, navigation, highlighting, and PDF-download features. More information are available [here](https://github.com/rafjaf/Infocuria/blob/main/PRIVACY.md).

## Feedback

Issues and pull requests are welcome at https://github.com/rafjaf/Infocuria.

## Release history

- 0.1.0 : first version
- 0.1.1 : fixed paragraphs numbering issue
- 0.1.2 : fixed extension to work on older judgements such as [Van Uden](https://infocuria.curia.europa.eu/tabs/affair?lang=FR&publishedId=%22C-391%2F95%22&searchTerm=%22C-391%2F95%22)
- 0.1.3 : manifest.json split into two different files for Chrome and Firefox to avoid warning regarding incorrect Manifest V3 syntax
- 0.1.4 : fixed Download button and reference to advocate general's opinion.
- 0.1.5 : fixed some table of content incomplete in some judgements of the Grand Chamber
- 0.1.6 : “Aller au document” now hides search results; added the helper panel to documents opened from the case-sheet eye button; fixed copy/download notification positioning and opinion citations using the official case name, correct case-number link, and judgment date when a decision has been rendered.
- 0.1.7 — Added **Strip URL** for stable case links and switched all automatic highlights to blue.
