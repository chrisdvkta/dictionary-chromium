# Dictionary Chromium

A lightweight Chromium extension that displays English Wiktionary definitions in a tooltip when you double-click a word on a webpage.

## Features

- Look up a single selected word with a double-click.
- Fetch English definitions from the Wiktionary REST API.
- Show up to five definitions, including part of speech when available.
- Dismiss the tooltip by clicking elsewhere, using the close button, or pressing **Esc**.
- Display a clear message when no definition is available.

## Installation

1. Download or clone this repository:
   ```bash
   git clone https://github.com/chrisdvkta/dictionary-chromium.git
   ```
2. Open `chrome://extensions` in Chromium.
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select the `dictionairy` directory in the cloned repository.
5. Open a webpage, then double-click a single word to look it up.

## How it works

The extension's content script listens for double-clicks, reads the selected text, and requests its definition from the English Wiktionary API. Results appear in a styled tooltip next to the selection. The extension requires access to `https://en.wiktionary.org/*` to retrieve definitions and runs its content script on webpages matched by `<all_urls>`.

## Project structure

```text
dictionary-chromium/
└── dictionairy/
    ├── content.js     # Word selection, API lookup, and tooltip behavior
    ├── manifest.json  # Chromium extension configuration
    ├── tooltip.css    # Tooltip styles
    └── README.md
```

## Development

This is a small, unpacked Manifest V3 extension and currently has no build step. After editing files, return to `chrome://extensions` and click the extension's **Reload** button to apply your changes.

## Limitations

- Lookups are for English definitions provided by Wiktionary.
- The current implementation looks up single words only; selections containing spaces are ignored.
- A network connection is needed to retrieve definitions.

## Contributing

Bug reports and improvements are welcome. When opening an issue or pull request, include steps to reproduce the behavior and relevant browser details where applicable.

## License

No license is specified in this repository. Please contact the repository owner for permission before reusing or distributing the code.
