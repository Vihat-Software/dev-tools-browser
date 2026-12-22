# Dev Tools — Browser Extension

Turn raw browser file views into a rich workspace, plus a toolbox for everyday dev tasks. Everything runs locally; your files are never uploaded.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/intro-dark.png">
  <img src="images/intro-light.png" alt="Dev Tools extension popup" width="720">
</picture>

## Install

| Browser     | Get it                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------- |
| **Chrome**  | [Chrome Web Store](https://chromewebstore.google.com/detail/dev-tools/gcecmidinacmilemedojgacnkomjcgmo) |
| **Edge**    | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/gccbghfhaoeddbjahfabifhplcmhiaeg)      |
| **Firefox** | [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/vhs-dev-tools/)                        |

To use it on local files (`file://…`), also enable **Allow access to file URLs** on the extension's details page.

## Features

### Viewers

Open a raw file in the browser and it's replaced by a rich viewer with syntax highlighting, search, themes, word wrap / minimap / font-size controls, a distraction-free Focus mode, and an **Edit mode** with live preview.

| Viewer                          | Description                                                                                                                                          | Preview                                                                                   |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Log** (`.log`)                | Colored levels (FATAL → TRACE) with whole-line tinting, a raw view, ANSI colors; also device, Go-style and JSON-line logs                            | <img src="screenshots/browser/dark/064-viewer-log.png" width="360" alt="Log Viewer">          |
| **JSON** (`.json`, `.jsonc`)    | Monaco editor + collapsible tree with search and copy; epoch values annotated with their date; download as YAML / XML                                | <img src="screenshots/browser/dark/060-viewer-json.png" width="360" alt="JSON Viewer">        |
| **JSON Lines** (`.jsonl`)       | Auto-detected column table with level/text/column filters and group-by, plus a raw view; export as other formats (optionally just the filtered rows) | <img src="screenshots/browser/dark/063-viewer-jsonl.png" width="360" alt="JSON Lines Viewer"> |
| **CSV / TSV**                   | Table view with column filters, group-by and export as other formats                                                                                 | <img src="screenshots/browser/dark/067-viewer-csv.png" width="360" alt="CSV Viewer">          |
| **Markdown** (`.md`)            | Preview with heading outline, GitHub-style emoji, diagrams, callouts, footnotes and front matter                                                     | <img src="screenshots/browser/dark/066-viewer-md.png" width="360" alt="Markdown Viewer">      |
| **HTML** (`.html`)              | Monaco source view with a beautified/raw toggle                                                                                                      | <img src="screenshots/browser/dark/065-viewer-html.png" width="360" alt="HTML Viewer">        |
| **SVG** (`.svg`)                | Rendered preview; download as PNG / JPG / WebP at a custom size                                                                                      | <img src="screenshots/browser/dark/069-viewer-svg.png" width="360" alt="SVG Viewer">          |
| **Lottie** (`.json`, `.lottie`) | Animated preview, multi-format download                                                                                                              | <img src="screenshots/browser/dark/083-viewer-lottie.png" width="360" alt="Lottie Viewer">    |
| **HAR** (`.har`)                | Browse a capture's requests; drop a file on the popup or the viewer page                                                                             | <img src="screenshots/browser/dark/105-tool-har-filled.png" width="360" alt="HAR Viewer">     |
| **Code & data**                 | `.js` `.jsx` `.ts` `.tsx` `.css` `.yaml`/`.yml` `.xml` `.sql` `.graphql`/`.gql` with syntax highlighting, and XML/YAML → JSON download               | <img src="screenshots/browser/dark/071-viewer-yaml.png" width="360" alt="YAML Viewer">        |

### Popup auto-detect

Paste or drop text into the popup and it's instantly detected and previewed, each with Copy / Open actions. Past pastes are kept in an **input history** you can reuse.

| Detection                                               | Description                                                                                                            | Preview                                                                                            |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **JWT**                                                 | Decoded header/payload, epoch claims (`exp`/`iat`) annotated with their date, per-section Copy, "Open" to view as JSON | <img src="screenshots/browser/dark/056-popup-detect-jwt.png" width="360" alt="JWT">                    |
| **Date / epoch**                                        | UTC / Local / Relative / Unix(s) / Unix(ms), each copyable                                                             | <img src="screenshots/browser/dark/036-popup-detect-date.png" width="360" alt="Date">                  |
| **Color**                                               | Any CSS color format, with an OKLCH palette and contrast badges                                                        | <img src="screenshots/browser/dark/037-popup-detect-color.png" width="360" alt="Color">                |
| **CSS gradient**                                        | Rendered gradient preview                                                                                              | <img src="screenshots/browser/dark/042-popup-detect-gradient.png" width="360" alt="Gradient">          |
| **URL**                                                 | Scheme/host/path/query/fragment breakdown, each copyable                                                               | <img src="screenshots/browser/dark/054-popup-detect-url.png" width="360" alt="URL">                    |
| **Cron expression**                                     | Human-readable description, next 5 runs (Local/UTC) and a field breakdown                                              | <img src="screenshots/browser/dark/051-popup-detect-cron.png" width="360" alt="Cron">                  |
| **Regex literal**                                       | Explained flags, groups, and a test-string input with live match highlighting                                          | <img src="screenshots/browser/dark/038-popup-detect-regex.png" width="360" alt="Regex">                |
| **Base64**                                              | Decoded UTF-8 text                                                                                                     | <img src="screenshots/browser/dark/052-popup-detect-base64.png" width="360" alt="Base64">              |
| **URI-encoded string**                                  | Decoded text                                                                                                           | <img src="screenshots/browser/dark/055-popup-detect-uriComponent.png" width="360" alt="URI component"> |
| **Data URI**                                            | Decoded asset (e.g. image thumbnail) with mime type and size                                                           | <img src="screenshots/browser/dark/041-popup-detect-dataUri.png" width="360" alt="Data URI">           |
| **SVG markup**                                          | Rendered thumbnail with an Origin/Minify toggle                                                                        | <img src="screenshots/browser/dark/048-popup-detect-svg.png" width="360" alt="SVG">                    |
| **Basic Auth header**                                   | Decoded `user:pass`                                                                                                    | <img src="screenshots/browser/dark/049-popup-detect-basicAuth.png" width="360" alt="Basic Auth">       |
| **Cookie string**                                       | Parsed cookie list                                                                                                     | <img src="screenshots/browser/dark/050-popup-detect-cookies.png" width="360" alt="Cookies">            |
| **[Flatted](https://github.com/WebReflection/flatted)** | Inflated JSON preview                                                                                                  | <img src="screenshots/browser/dark/057-popup-detect-flatted.png" width="360" alt="Flatted">            |
| **cURL command**                                        | Converted to an API request snippet                                                                                    | <img src="screenshots/browser/dark/043-popup-detect-curl.png" width="360" alt="cURL">                  |
| **UUID**                                                | Version, variant, created time and more                                                                                | <img src="screenshots/browser/dark/040-popup-detect-uuid.png" width="360" alt="UUID">                  |
| **Magnet link**                                         | Download its `.torrent` file                                                                                           | <img src="screenshots/browser/dark/039-popup-detect-magnet.png" width="360" alt="Magnet">              |
| **Payment QR (TLV)**                                    | Decoded TLV fields                                                                                                     | <img src="screenshots/browser/dark/053-popup-detect-tlv.png" width="360" alt="TLV">                    |
| **VOIP / SIP / SDP**                                    | Dial string, SIP message and SDP session previews                                                                      | <img src="screenshots/browser/dark/045-popup-detect-sip.png" width="360" alt="SIP">                    |
| **PBX event headers**                                   | Decoded headers from call-center/telephony systems                                                                     | <img src="screenshots/browser/dark/046-popup-detect-eventHeaders.png" width="360" alt="Event headers"> |
| **Invisible characters**                                | Finder & cleaner for zero-width and other hidden characters                                                            | <img src="screenshots/browser/dark/058-popup-detect-invisible.png" width="360" alt="Invisible chars">  |
| **Google Authenticator export**                         | `otpauth-migration://` link: opens the 2FA dialog and saves its keys                                                   | <img src="screenshots/browser/dark/059-popup-detect-otpMigration.png" width="360" alt="2FA migration"> |

### Standalone tools

Opened from the popup as their own tab.

| Tool                         | Description                                                                                                         | Preview                                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Diff Compare**             | Side-by-side or unified diff of two files/pastes, JSON-aware `Sort Keys`/`Smart Format`, per-side info              | <img src="screenshots/browser/dark/109-tool-diff-filled.png" width="360" alt="Diff Compare">        |
| **Safe Password Generator**  | Length 8-128 and character sets, `crypto.getRandomValues`-backed, copy-to-clipboard                                 | <img src="screenshots/browser/dark/092-tool-password.png" width="360" alt="Password Generator">     |
| **Bcrypt Hash/Verify**       | Hash generation (salt cost 4-15) and password/hash verification                                                     | <img src="screenshots/browser/dark/093-tool-bcrypt-filled.png" width="360" alt="Bcrypt">            |
| **AES Encrypt/Decrypt/Hash** | AES/DES/TripleDES/Rabbit/RC4 ciphers plus MD5/SHA1/SHA256/SHA512 hashes                                             | <img src="screenshots/browser/dark/095-tool-cryptojs-filled.png" width="360" alt="Encrypt/Decrypt"> |
| **Code Formatter**           | JS/CSS/HTML Beautify + Minify + JS Obfuscate (full options) in a 3-column layout with drag-and-drop                 | <img src="screenshots/browser/dark/107-tool-format-filled.png" width="360" alt="Code Formatter">    |
| **Cookies Viewer**           | Browse and inspect cookies                                                                                          | <img src="screenshots/browser/dark/103-tool-cookies-filled.png" width="360" alt="Cookies Viewer">   |
| **QR Code tool**             | Generate a styled QR code, or scan one from an image, your camera, or the page itself                               | <img src="screenshots/browser/dark/097-tool-qrcode-filled.png" width="360" alt="QR Code">           |
| **Public Avatar Checker**    | Look up a profile by email or hash: avatar, bio, verified accounts, links, photo gallery                            | <img src="screenshots/browser/dark/101-tool-gravatar-filled.png" width="360" alt="Avatar Checker">  |
| **Image Frame**              | Drop or paste an image, add a gradient/solid background, padding, rounded corners and shadow, then copy or download | <img src="screenshots/browser/dark/099-tool-image-frame-filled.png" width="360" alt="Image Frame">  |

### Popup features

| Feature                | Description                                                                                                                               | Preview                                                                                                              |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **WebStorage Viewer**  | Browse a page's Local Storage, Session Storage, Cookies and IndexedDB; JSON values as an expandable tree; export as JSON                  | <img src="screenshots/browser/dark/010-popup-feature-web-storage-local-storage-filled.png" width="360" alt="WebStorage"> |
| **Tech-stack detect**  | Scan the current tab for frameworks, CMS and analytics platforms                                                                          | <img src="screenshots/browser/dark/026-popup-feature-detect-techstack-filled.png" width="360" alt="Tech stack">          |
| **Share**              | Share any file to popular paste/snippet services or a custom endpoint, with an instant preview when opening one of your own share links   | <img src="screenshots/browser/dark/004-popup-feature-shared-files-filled.png" width="360" alt="Shared files">            |
| **Quick Screenshot**   | Save the current tab's visible area as a PNG in one click                                                                                 | <img src="screenshots/browser/dark/024-popup-feature-screenshot-visible-page.png" width="360" alt="Screenshot">          |
| **2FA codes**          | Save authenticator keys (QR import/share, optional PIN lock, synced with your browser account) and see live one-time codes; click to copy | <img src="screenshots/browser/dark/008-popup-feature-otp-filled.png" width="360" alt="2FA codes">                        |
| **Keyboard shortcuts** | Customizable shortcuts for your most-used actions, with a Settings tab to view and rebind them                                            | <img src="screenshots/browser/dark/034-popup-feature-settings-shortcuts.png" width="360" alt="Shortcuts">                |
| **Web tools shortcut** | Quick links to handy external tools                                                                                                       | <img src="screenshots/browser/dark/030-popup-feature-recommend-web-tools.png" width="360" alt="Web tools">               |
| **60+ color themes**   | Match your favorite editor; synced across tabs                                                                                            | <img src="screenshots/browser/dark/031-popup-feature-settings-interface.png" width="360" alt="Themes">                   |

### Add-ons menu

<img src="screenshots/browser/dark/018-popup-feature-add-ons.png" width="360" alt="Add-ons menu">

- **Copy Paste Enable**: one click to bypass pages that block copy/paste/right-click/selection.
- **Selection Assist** (opt-in): preview JWTs, dates, URLs, colors and more from any text you select on a page.
- **Torrent button** (opt-in): a download-`.torrent` button next to magnet links on any page.
- **Network Viewer**: a draggable button that opens a drawer of a site's fetch, XHR and WebSocket traffic with headers, payloads and responses; copy requests as cURL or fetch, export HAR (also a tab inside the browser's DevTools).
- **Browser Simulator**: a draggable, resizable in-page browser window with tabs that reopens minimized with your last tabs after a reload.

### Right-click context menu

A "Dev Tools" entry in the browser's right-click menu, adapting to what was clicked.

| Context           | Description                                                                              | Preview                                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Focused input** | "Fill / Copy random password": injects a generated password into the field and copies it | <img src="images/context-menus/rightclick-01-focus-input.png" width="360" alt="Right-click menu on a focused input"> |
| **Selected text** | "Open selection as Log/JSON/Code" or "Add selection to Diff Compare"                     | <img src="images/context-menus/rightclick-02-selected-text.png" width="360" alt="Right-click menu on selected text"> |
| **Anywhere else** | Launch any tool in a new tab                                                             | <img src="images/context-menus/rightclick-03-others.png" width="360" alt="Right-click menu elsewhere on the page">   |

## Also from Dev Tools

| Product                                                                  | Get it                                                                                                                                                           |
| ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[Desktop app](https://github.com/Vihat-Software/dev-tools-desktop)**   | macOS menu-bar app: `brew tap Vihat-Software/dev-tools-desktop https://github.com/Vihat-Software/dev-tools-desktop && brew install --cask vhs-dev-tools-desktop` |
| **[VS Code extension](https://github.com/Vihat-Software/dev-tools-vsx)** | Search **Dev Tools Viewer** in the Extensions view                                                                                                               |

See [CHANGELOG.md](CHANGELOG.md) for release notes.
