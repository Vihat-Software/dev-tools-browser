# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.38.10]

### Added

- CSV, TSV and JSON Lines tables: group rows by a column, with a row count per group.

### Fixed

- Pressing Esc now closes dialogs, such as the JSON view of a JSON Lines row, confirmations and the 2FA pop-ups.
- CSV, TSV and JSON Lines tables: the row-number column is hidden when the first column already numbers the rows.
- Color highlighting no longer treats the start of a dotted number like `#192.168.2.5` as a color.

## [1.38.9]

### Added

- Dates like `January 3, 2027 at 4pm` or `January 3, 2027 at 4pm PT` are now detected. The time zone can be an abbreviation (`PT`), an offset (`UTC+7`) or a zone name (`Europe/London`).

### Fixed

- Selection Assist: the icon and preview card now display correctly on sites whose own styles or layout used to distort, shift or hide them, including zoomed pages and pop-up dialogs.
- Selection Assist: hovering a value in the preview card now keeps its tooltip open instead of flashing it.
- Selection Assist: text in the preview card no longer looks slightly blurry when it first opens.

## [1.38.8]

- Comment tags: a quoted glob like `'**/*.ts'` no longer starts a fake block comment, so later lines (e.g. one starting with `//`) are not struck through or recolored by mistake.

## [1.38.7]

### Added

- New Image Frame tool: drop, paste or choose an image, put it on a gradient, solid or transparent background with padding, rounded corners and a shadow, then copy or download it as PNG, JPEG or WebP.

## [1.38.6]

### Fixed

- Markdown preview: inline `code` text uses the normal text color, so it stays readable in light themes.

## [1.38.5]

### Added

- Viewer: Error Lens shows each line's most severe error, warning or info inline after its text, with a tinted line. Problem squiggles now also show in the read-only viewer editors. Turn it off in Settings → Interface (Inline diagnostics).

## [1.38.4]

### Added

- Viewer: code is now easier to read in the editor. Comments are colored by their leading tag (`!` `?` `*` `//` `todo`), `TODO:` and `FIXME:` are highlighted, colors (hex, rgb, hsl, names, variables) are painted behind their text, and data-URI and inline `<svg>` images show a thumbnail in the gutter and on hover. Each can be turned off in Settings → Interface; loading remote image links is off by default.

### Changed

- Viewer: the gutter image preview now opens a larger, scaled-up image on hover, and remote image links now show in that hover when "Also load remote image URLs" is on.
- Viewer: inline `<svg>` written as JSX/TSX (`strokeWidth={2}`, `className`, …) now gets a gutter preview.

## [1.38.3]

### Added

- Viewer: Word documents get an Outline panel listing their headings; click one to jump to it.

## [1.38.2]

### Fixed

- Viewer: RTF, Word, Excel and PowerPoint previews now follow the dark theme instead of staying bright white.

## [1.38.1]

### Added

- Viewer: open Rich Text (.rtf) files as a formatted document (fonts, colors, highlights, shading), with a Source tab.

## [1.38.0]

### Added

- Viewer: preview Word (.docx), Excel (.xlsx, .xls), PowerPoint (.pptx) and PDF files by dropping them on the popup or the viewer page. PowerPoint and PDF show a thumbnail panel and step through slides/pages with the mouse wheel and arrow keys, all four formats have a Print button, PowerPoint has a Presentation mode (optional auto-advance), and spreadsheets support column resizing, overflowing text and cell comments. Zoom replaces the font size for these files. Everything is rendered locally.

## [1.37.1]

### Fixed

- Popup: Page assets now also scans inside iframes and lists videos and streams (.m3u8, .mpd, .mp4) requested inside them.
- Popup: Page assets shows a skeleton on each item while its preview loads, and previews/downloads images that the CDN refuses to serve to the popup (hotlink protection, Cloudflare) by fetching them through the page.
- Popup: Page assets finds more CSS images — `::before`/`::after`, `image-set()`, mask and list-style images, shadow DOM — and scans up to 8000 elements.
- Popup: Page assets remembers the last tab, and each tab's scroll position while you switch tabs.
- Popup: Page assets download errors now say why (e.g. "403 Forbidden", "Network error") instead of a bare status code, and a zip with failures lists the causes.

## [1.37.0]

### Added

- Popup: new Page assets button lists the images, SVGs, icons, videos and links on the current tab — preview in a grid, jump to an item on the page, download one or zip the selected (or all), and copy URLs.

### Changed

- Full-size popup dialogs now fill the whole popup edge to edge, with a taller header.

## [1.36.4]

### Fixed

- Markdown viewer: in-page links like `[§1](#heading)` now scroll to the heading instead of navigating away and losing the viewer state; links to other files (e.g. `[x](other.md)`) now open in the tab instead of reloading inside the viewer frame.

## [1.36.3]

### Added

- XML viewer: sitemap.xml and sitemap index files open in a new Preview tab — a filterable list of URLs with last-modified, priority and change frequency, plus Copy, CSV and JSON export.
- 2FA codes: hovering a code shows a "Click to copy" tooltip.

## [1.36.2]

### Added

- 2FA codes: each key shows its platform's logo (Google, GitHub, Microsoft, Amazon, AWS, Apple, Facebook, X, Discord, Dropbox, Cloudflare, GitLab) beside its code, with a letter fallback for other names.
- 2FA codes: the Add key dialog suggests common platforms — tap one to fill in the key name.

## [1.36.1]

### Changed

- Web storage, IndexedDB, the tech-stack detector and the 2FA dialog show a skeleton while loading instead of plain text.
- Skeletons stay visible for at least a quarter of a second, so fast results no longer flash.

### Fixed

- Web storage: the popup no longer freezes when a page has a lot of large storage entries, and switching tabs responds right away.
- Web storage: an entry's JSON is only parsed when you open it.

## [1.36.0]

### Added

- 2FA codes: a new header dialog that keeps your authenticator keys and shows their live one-time codes (click to copy).
- Add keys by dropping or choosing a QR image from an authenticator export, or by typing a key or `otpauth://` link.
- Optional PIN lock that encrypts the saved keys, with a shuffled number pad that unlocks as soon as the PIN length is entered.
- Edit mode to drag keys into order or remove them, and a share mode that turns selected keys into a QR code you can copy or download.
- Pasting an `otpauth-migration://` link into the popup input opens the 2FA dialog and saves its keys.
- Keys sync with your browser account.

## [1.35.12]

### Fixed

- Web storage: opening an entry in the viewer no longer forgets the dialog — it reappears when you reopen the popup.

## [1.35.11]

### Changed

- Web storage list: every entry now has Copy and Open in viewer buttons next to the expand arrow, and the expanded JSON no longer repeats its own header.

## [1.35.10]

### Fixed

- Date and UUID previews: the relative time now keeps updating every second instead of stopping after the first change.

## [1.35.9]

### Added

- Tech stack detector: now also detects React Router, Waku, TanStack, nuqs, Zod, PixiJS, Prism, Turbopack, Cypress, Glean, Databuddy, Gravatar, Google Sign-In and OneTrust.

### Fixed

- Tech stack detector: black/dark logos (Next.js, X, Mapbox GL, Socket.IO, Three.js, Zendesk, …) are no longer invisible on the dark theme.

## [1.35.8]

### Fixed

- Viewer: the Formatter and Compare buttons are now hidden for files too large to hand off (over 2 MB) instead of opening an empty tool.
- Viewer: the Edit button now only appears for files with a real preview (Markdown, SVG, Lottie) — other types just showed two identical editors side by side.

## [1.35.7]

### Added

- New **My IP** quick action (or type `detect:ip`): shows your public IPv4 and IPv6, plus approximate location (country, city, coordinates with a map link), ISP/ASN and timezone, all copyable.

### Changed

- `detect:tech-stacks` and `detect:ip` results get a reload button next to the input's clear button.
- "Detect tech stacks" moved from the popup header into the quick actions row under the input.

## [1.35.6]

### Added

- Markdown viewer now opens `.mdx` files: JSX components show as labelled boxes (components that aren't imported are flagged "unresolved"), `<Kbd>` renders as a key, `{expressions}` show as chips, and import/export lines are hidden.

### Changed

- Markdown viewer: front matter now shows as an accent card (like the GitHub alerts) with monospace keys, and lists read as comma-separated values.

## [1.35.5]

### Changed

- Markdown viewer: new Print button (and Ctrl/Cmd+P) prints or saves the whole preview as PDF, named after the document title, with cleaner page breaks (headings stay with their text; code blocks, tables and quotes aren't split).

## [1.35.4]

### Changed

- Edit mode: the left editor is now labeled "Editor" and the preview on the right no longer repeats a Source tab (Markdown, SVG, Lottie).
- Markdown viewer: the outline panel now adapts to the window width — narrower on small windows and hidden on very narrow ones, so the preview is no longer squeezed. The Outline checkbox is now remembered.

## [1.35.3]

### Fixed

- Markdown viewer: code blocks no longer show an extra blank line at the end.

## [1.35.2]

### Fixed

- Markdown viewer: relative images and links (e.g. a README's screenshots) now show when opening a local `.md` file.

## [1.35.1]

### Changed

- Popup: every detected-input preview (JWT, URL, date, color, cURL, SVG, Base64, UUID, etc.) now uses one consistent card layout with icon-only Copy / Open / Download actions.
- Popup: input history rows now have a Copy button.
- Popup/Viewer: epoch-timestamp hints in decoded JSON and JWT now only appear for 10-digit (seconds) or 13-digit (milliseconds) values, so ids and small numbers aren't mislabeled as dates.
- Viewer: the Raw tab now has the same top and bottom padding as the editor view.

## [1.35.0]

### Changed

- Cron expression preview: next 5 runs now switch between Local and UTC, and a field breakdown table (field, raw, expanded) is shown under the description.

## [1.34.0]

### Added

- Viewer: Download can now convert XML → JSON, YAML → JSON, and JSON → YAML / XML.

## [1.33.0]

### Added

- Popup: Settings, Add-ons and WebStorage reopen if you closed the popup while one was open (within 10 minutes); Settings also remembers its last tab and WebStorage its last storage type.

### Changed

- Viewer: on narrower windows the toolbar buttons and theme picker become compact icon buttons with tooltips, and the toolbar wraps onto a second row later than before.
- Popup: "Recommended Web Tools" opens as a full-width dialog with two columns.

### Fixed

- Popup: long Saved files, Shared files and Input history lists now scroll instead of being cut off.

## [1.32.0]

### Changed

- Icons across the popup, viewer and tools now use one consistent icon set, with consistent sizes in the popup header menus.

### Fixed

- SVG viewer now opens more icon-sprite formats as an icon grid: sprites without an `xmlns`, with a BOM or HTML entities, icons defined as `<g>` under `<defs>`, stacks of nested `<svg>` icons, shared gradients/clip paths, `<style>` classes, and icons that `<use>` other icons.

## [1.31.0]

### Added

- Viewer: new Focus button hides the toolbar and the view tabs (Viewer/Raw etc.) for distraction-free reading (remembered across tabs and reloads); move the mouse to the top edge to slide the toolbar back in.
- Viewer: word wrap, minimap and font size are now remembered the next time a viewer opens.

## [1.30.0]

### Added

- Popup: new "Input history" tab next to Saved files and Shared files, listing every input the auto-parser detected. Click an entry to reuse it, remove one, or Clear all.

### Changed

- Popup: Clear all on Saved files, Shared files and Input history now asks for confirmation first.
- Popup: Saved files and Shared files show timestamps in the same shorter format as Input history.

## [1.29.0]

### Added

- Popup: pasted text containing invisible characters (zero-width spaces, no-break spaces, BOM, bidi marks) now shows an "Invisible" view with Copy cleaned / Replace input; when the text is also another type (date, URL, ...) a chip bar switches between the two previews.
- Popup: the tool list on the right collapses to icons only while a preview is showing, giving the output more room (hover an icon for its name).
- Popup: the empty preview now shows compact quick actions (Date.now(), UUID v4/v7, random color, active tab URL) instead of a text block; the supported-types hint moved into the "?" button's tooltip, leaving more room for the saved files list.

### Changed

- Popup: the preview area is now borderless and the "?" samples button sits under Paste.

## [1.28.3]

### Changed

- Network viewer: requests that are still in progress (including open WebSockets) now show "Pending" in the Time column and appear dimmed.
- Popup: the Help button moved into Settings as a new "Help" tab, freeing a slot in the header.

## [1.28.2]

### Fixed

- Network+ DevTools panel no longer sometimes shows "Capture isn't available on this page" on pages that can be captured.

## [1.28.1]

### Changed

- Date preview now shows the Local and UTC times as `hh:mm:ss dd/mm/yyyy`, with the timezone (e.g. `UTC+7`) after the Local value.

### Fixed

- Epoch timestamp hints (`// ...` after 10/13-digit values) now show your local time as `hh:mm:ss dd/mm/yyyy UTC+7` instead of a UTC ISO string.

## [1.28.0]

### Added

- Markdown preview now renders ` ```mermaid ` code blocks as diagrams, GitHub alerts (`> [!NOTE]`), footnotes and YAML front matter.

## [1.27.0]

### Added

- Log viewer now detects and colors Android logcat, Go/Kubernetes (glog) and `level=...` logfmt/JSON lines, plus Java `SEVERE`/`FINE`/`VERBOSE` levels and stack traces.
- Log viewer now colors timestamps, pid/tid, tags, class names, numbers, booleans, IPs, paths and strings, with a new Syntax dropdown (Auto / Android Logcat / Generic Log / Plain Text) and a Row tint option (Off / Warnings+ / All levels). Rows are now tinted only for warnings and errors by default.

## [1.26.0]

### Added

- Toggle Quotes in editable editors (viewer Edit mode, Code Formatter): right-click or press Alt+Q to cycle the quotes around the cursor between `"`, `'` and `` ` ``.

## [1.25.2]

### Changed

- JSON tree's copy value, copy path and open buttons are now compact icon buttons.

## [1.25.1]

### Fixed

- Network Viewer's floating button and drawer showed up unstyled on pages.

## [1.25.0]

### Added

- CSV, TSV and JSONL viewers can now download as any of .csv, .tsv, .jsonl or .json; JSON arrays of objects can download as .csv or .tsv.
- While a search or filter is active in these viewers, Download can export only the filtered rows.

## [1.24.3]

### Fixed

- Viewer: CSV files separated by semicolons (`;`), pipes (`|`) or tabs now show as proper columns

## [1.24.2]

### Fixed

- Viewer: the Raw view (and colorized log view) now shows line numbers, like the other views, with the same gutter width and line height as the editor views
- Viewer: the log view's line-number column now matches the other views' width
- Viewer: dropping a .har file onto the viewer page now opens it in the HAR viewer
- Network+ DevTools panel now works on local `file://` pages (needs "Allow access to file URLs"), and says so when it can't capture

## [1.24.1]

### Added

- Viewer: Markdown edit mode keeps the editor and preview scrolled to the same section — scrolling either side moves the other

## [1.24.0]

### Added

- Viewer: SVG files can be downloaded as PNG, JPG or WebP from the Download dropdown
- Viewer: SVG preview shows the detected width and height — edit them (up to 8192px, with an aspect-ratio lock and a reset button) to set the size of image downloads

## [1.23.1]

### Added

- Network Viewer: SVG responses open in an image Preview next to Raw in the Response tab, scaled to fit the pane

### Changed

- Network+ DevTools panel: follows the browser's own DevTools light/dark theme, with the same JSON colors and a denser font size like the built-in Network tab
- Network Viewer: the Payload tab is hidden for requests with no body

## [1.23.0]

### Added

- Viewer: Lottie animations (`.json` and dropped `.lottie` files) open in an animated preview with play/pause, scrubber, speed and loop controls, plus an option to hide a baked-in solid background
- Viewer: Download is now a dropdown that can convert a file — Lottie to `.json` or `.lottie`, JSONC/JSONL to `.json`, a JSON array to `.jsonl`

## [1.22.2]

### Changed

- Popup: the "?" sample picker is now a full-screen dialog — pick a type on the left, then its sample formats on the right

## [1.22.1]

### Fixed

- Network Viewer: the list header no longer changes height when a request's details open
- Network Viewer: request type icons no longer show over the list header while scrolling

## [1.22.0]

### Added

- Network Viewer: each request row shows an icon for its type (JSON, image, CSS, script, font, WebSocket…)
- Network Viewer: "Copy as" menu on a request — cURL, or a `fetch()` call to paste into the DevTools Console

### Changed

- Network Viewer: press Esc to close the request details
- Network Viewer: a warning or error response (4xx, 5xx, failed) now colours its whole row, not just the Status column
- Network Viewer: the request details' Headers tab colours Status (and Method on a warning/error) like the list

### Fixed

- Network Viewer: the Headers tab shows "200 OK" / "403 Forbidden" like DevTools, instead of just the number, when the server sent no status text
- Network Viewer: "Copy as fetch" no longer fails with "Request with GET/HEAD method cannot have body" for a GET that had an empty body
- Network Viewer: a request that was still running when you pressed Clear no longer comes back as a row with no URL

## [1.21.0]

### Added

- Network Viewer is now also available as a "Network+" tab inside the browser's DevTools — the same viewer without covering the page

## [1.20.0]

### Added

- JSON viewer: epoch timestamps (seconds or milliseconds) now show their date inline, with an Epoch Hints toggle

## [1.19.0]

### Added

- Network Viewer: a Clear button for a WebSocket's messages

### Changed

- Network Viewer: record/pause and clear are now icon buttons with tooltips

## [1.18.1]

### Fixed

- Network Viewer: clicking it no longer closes a modal or popup on the page behind it

## [1.18.0]

### Added

- Network Viewer can now be docked to the bottom, left or right of the page; double-click a layout icon to reset its size

## [1.17.3]

### Fixed

- Network Viewer: Socket.IO messages whose data is a stringified JSON string now parse into a tree

## [1.17.2]

### Added

- Network Viewer: hover any value in a parsed body to copy it, copy its property path, or (for objects and arrays) copy the object or open just that part in the viewer
- Network Viewer: WebSocket messages and bodies containing a SIP message or SDP data get a parsed view, with the SDP body of a SIP message broken out

### Changed

- Network Viewer: parsed request, response and WebSocket bodies start with nested objects collapsed (SIP and SDP stay expanded)
- Network Viewer: click anywhere on an object or array row to expand or collapse it, and rows highlight on hover

## [1.17.1]

### Fixed

- Network Viewer: the request list and WebSocket messages stay smooth with thousands of entries

## [1.17.0]

### Added

- UUID decoder: paste a UUID (plain, `{...}` or `urn:uuid:`) to see its version, variant, created time (v1/v6/v7), clock sequence and node, random sections, sortability and bytes

## [1.16.1]

### Added

- Network Viewer: Up/Down (and Home/End) select the previous/next request or WebSocket message instead of scrolling the list
- Network Viewer: filter by value from the column headers — Method, Status and Type for requests; Direction, Namespace and Event for WebSocket messages

### Fixed

- Network Viewer: date hints in parsed bodies only appear on whole-number seconds or milliseconds timestamps (10 or 13 digits, as a number or a digit string), not on every number

## [1.16.0]

### Added

- Network Viewer add-on: a draggable button that opens a Network drawer on any site, listing fetch, XHR and WebSocket traffic with headers, payloads and responses, and exporting HAR
- WebSocket messages show sent/received direction, auto-parse JSON (including Socket.IO and newline-delimited JSON), and show binary frames as hex
- Network Viewer: "Preserve log" keeps the captured requests across reloads and navigations of a tab (off by default)
- Network Viewer: the popup shows whether it is on or off for the current site, and the drawer offers a reload when the page's first requests were missed
- Drop a `.har` file on the popup to browse it in a new HAR Viewer tab
- Socket.IO frames show namespace and event badges with the event's data as a tree; JSON nested inside strings and JSON after a short text prefix is now parsed too

## [1.15.1]

### Added

- CSV/TSV and JSONL table views: columns start at their content's width, can be resized by dragging a header's edge (double-click to fit content), and follow the toolbar's Wrap button for long cells

## [1.15.0]

### Added

- Websites can detect the extension by posting `FVE_PING` to the window; it replies with `FVE_PONG` and its version

## [1.14.0]

### Added

- The popup's storage button is now "WebStorage", with a left-hand tab list: Local Storage, Session Storage, Cookies, and IndexedDB (replacing the separate IndexedDB button)
- Cookies tab lists the current page's cookies, with JSON values shown as a tree
- Local Storage, Session Storage, and Cookies JSON values expand nested JSON and have an "Open" button to view them in the viewer

### Changed

- "Open as Log / JSON / Code" are merged into a single "Open Viewer" button that detects the content type automatically
- Shorter popup menu list and a shorter hint on the empty popup

### Fixed

- Loading spinner in popup panels (e.g. Settings) is now centered

## [1.13.0]

### Added

- Paste a magnet link into the popup to download its .torrent file (fetched from public torrent caches)
- New Add-ons toggle: a download-.torrent button appears next to magnet links on any page

## [1.12.0]

### Added

- Markdown preview now has a right-hand outline listing the file's headings; click one to jump to it, or hide it with the Outline checkbox

### Fixed

- Selection Assist card no longer shrinks or inflates on websites with a very small or very large page font size
- Browser Simulator tabs now report their URL and title as soon as a framed page starts loading

## [1.11.0]

### Added

- New Browser Simulator add-on: a draggable, resizable in-page browser window with tabs, an address bar, back/forward/reload, and minimize/maximize/close
- After a page reload, the simulator comes back minimized with your last tabs on that site until you close it

## [1.10.0]

### Added

- New Quick Screenshot button in the popup header: one click saves the current tab's visible area as a PNG, named `screenshot-{host}-{timestamp}.png`

## [1.9.1]

### Fixed

- FreeSWITCH-style VOIP dial strings using square-bracket `[var=val,...]` variable blocks (e.g. ring-group/enterprise-strategy legs), or both a `{}` and `[]` block together, are now recognized by the VOIP auto-detector

### Changed

- The VOIP auto-detect preview for FreeSWITCH dial strings now shows global variables and leg-only variables as separate sections instead of merging them together

## [1.9.0]

### Added

- File viewer now has an Edit mode toggle — it opens an editable pane next to the normal preview, so you can change the content and see it reflected live as you type
- Any edit made in Edit mode marks the file as unsaved (like Quick View), with a Save option to keep it — this applies whether the file originally came from a paste or from a real URL/local file

## [1.8.3]

### Added

- The file viewer's type badge now lets you manually switch the detected file type for any file opened from a URL, not just pasted/Quick View content — useful when auto-detection guesses wrong

### Fixed

- A `.md` URL that actually returns a MinIO/S3-style XML error page (e.g. a missing file) is no longer mislabeled and rendered as Markdown

## [1.8.2]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.8.2/dev-tools-extension.zip

### Added

- JSONL viewer table rows now have a "View" button that opens the full line as JSON in a dialog
- That JSON dialog (shared with the Cookies Viewer) now has Expand Nested / Sort Keys / Smart Format options, matching the JSON viewer, plus an "Open" button to open the JSON in a new viewer tab

### Fixed

- Copy buttons across the popup (auto-detect previews, saved-files sharing, quick password), standalone tools (Bcrypt, Password Generator, Format, QR Code, Cookies Viewer), and the file viewer's JSON preview dialogs now fall back to a legacy copy method when the browser blocks the clipboard permission, instead of silently doing nothing

## [1.8.1]

### Fixed

- Opening a raw file link (e.g. a `.md`/`.js`/`.json` URL) that actually returns an error page no longer mislabels it using the URL's extension — the viewer now trusts an unambiguous response type (like a JSON error body) over a stale-looking file extension

## [1.8.0]

### Added

- Popup now has a Web Storage viewer — browse the current page's Local Storage and Session Storage entries (values that are JSON show as an expandable, syntax-colored tree), and export all entries as a JSON file

## [1.7.2]

### Fixed

- Popup and Selection Assist's date auto-detect now recognizes Unix timestamps from any year, not just roughly 2001-2100 (pre-2001 timestamps were previously missed)

## [1.7.1]

### Added

- Popup and Selection Assist now recognize pasted "event headers" dumps — FreeSWITCH's plain event format (e.g. a `CHANNEL_DATA` event) and Asterisk's Manager Interface (AMI) events — showing every header as JSON, ready to open in the code viewer

### Fixed

- A JavaScript file (or pasted text) that merely contains an embedded `<svg>...</svg>` snippet — like a bundled app's inline icon component — is no longer mistakenly opened/detected as a raw SVG image

## [1.7.0]

### Added

- Popup and Selection Assist now recognize pasted SIP (Session Initiation Protocol) messages — call requests and responses like INVITE, 100 Trying, and 183 Session Progress — showing their headers (Via, From, To, Call-ID, CSeq, Contact, User-Agent, etc.) plus the embedded SDP session/media details when a body is present

### Changed

- JWT, cookie, URL, TLV, VOIP dial string, Flatted, and SDP previews now show their data as a collapsible, syntax-colored JSON tree instead of a flat list, so nested details (SDP media codecs/candidates, TLV nested fields, etc.) are fully readable and can be expanded/collapsed
- A cookie value that's itself JSON (or URL-encoded JSON) now expands inline in its preview instead of needing a separate "Open as JSON" button
- Popup opens faster: its paste-and-detect preview area now loads on demand instead of being bundled into the popup's initial load

### Fixed

- Long values (e.g. UUIDs, long URLs) in a detected preview no longer force the preview panel to scroll sideways
- SDP preview no longer mislabels its session id/version numbers as a date/timestamp
- Nested object/array braces in a JSON tree preview now line up in a straight column instead of rendering slightly crooked

## [1.6.6]

### Fixed

- Popup's base64 auto-detect now recognizes base64 text with its trailing `=` padding stripped off, instead of only matching fully-padded base64

## [1.6.5]

### Changed

- Format tool's JS minify now produces smaller output, closer to what a bundler like webpack would produce, for self-contained bundled scripts

## [1.6.4]

### Changed

- Selection Assist (the popup icon shown next to selected text on any page) is now on by default, instead of needing to be turned on first in the Add-ons menu

## [1.6.3]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.6.3/dev-tools-extension.zip

### Added

- Popup's date auto-detect now recognizes more date formats: full localized dates with a UTC offset (e.g. "Sunday, February 15, 2026 at 9:13:36 AM UTC+07:00"), Vietnamese-formatted dates ("14:17:54 20 thg 8, 2026"), dates with the time written before the day ("12:34 20/08/2026"), and ordinal-day dates ("15th February 2026")

## [1.6.2]

### Fixed

- Popup's "More Tools" flyout menu no longer closes itself before a click on one of its items actually registers
- Pasting/selecting text copied from a browser DevTools console (e.g. a quoted HTML/SVG string value) now correctly unwraps it before detecting its content type, instead of misdetecting it as plain text
- Fixed the code editor occasionally failing to load in viewers due to unrelated desktop-app code accidentally being bundled into the extension build
- Fixed `yarn dev` slowly re-optimizing unrelated desktop-app dependencies on first page load, which made the popup (or whichever page opened first) feel slow to open during development

## [1.6.1]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.6.1/dev-tools-extension.zip

### Fixed

- Log viewer no longer fails to detect a file as a log, or fails to color-highlight its level, when the log's level is wrapped in ANSI terminal color codes

## [1.6.0]

### Added

- New "Gravatar Checker" tool: look up a public Gravatar profile by email address or a SHA-256 hash, showing avatar, name, bio, location, verified accounts, links, interests, payment info, contact details, and photo gallery, with a loading placeholder for the avatar/header banner while they load
- Gravatar Checker keeps a local history of every profile you've looked up in a separate "History" tab, so reopening one later doesn't spend another lookup — entries can be removed individually or all at once, each with a confirmation prompt
- Gravatar Checker shows a verified badge next to the name once a profile has more than one verified account, plus how much of Gravatar's API rate limit remains
- Gravatar Checker's Contact Info values (email, phone numbers, contact form, calendar) are now clickable links that open your mail app, dialer, or the linked page
- Popup's tool menu now collapses extra tools into a "More Tools" flyout once there are more than fit in the list, instead of the popup growing indefinitely

### Changed

- Pasting/selecting raw SVG markup, or opening a raw SVG file served under a mismatched extension or content type, now correctly opens it in the SVG viewer instead of misclassifying it as HTML, XML, or plain text

### Fixed

- Selection Assist / paste auto-detect no longer misdetects HTML markup (e.g. an `<img>` tag) as a URI Component just because one of its attributes contains a percent-encoded value
- Popup/Selection Assist paste auto-detect no longer misdetects URLs (e.g. a Gravatar avatar link) as a valid date/timestamp

## [1.5.4]

### Added

- Markdown viewer's preview now renders GitHub-style `:shortcode:` emoji (e.g. `:rocket:` → 🚀)

## [1.5.3]

### Added

- QR Code tool: save the current style (colors, dot/corner shapes, logo, error correction level, etc.) as a named preset, and reload it later from a dropdown
- QR Code tool: saved styles can be renamed or deleted
- QR Code tool: hover tooltips for the "Randomize style" and "Reset to default" buttons

### Fixed

- QR Code tool: "Reset to default" no longer makes the saved-styles menu briefly flicker

## [1.5.2]

### Added

- Popup auto-detect and Selection Assist now recognize percent-encoded ("URI-encoded") strings and show the decoded text with a Copy button
- SVG viewer now detects icon-sprite files (a single SVG holding a library of icons meant to be referenced elsewhere via `<use>`) and shows them as a browsable grid — hover any icon to view, copy, or download it individually
- Opening a sprite file via its own icon-id link now shows just that one icon instead of the full grid, with a button to go back to browsing all icons

### Fixed

- SVG viewer's Minify option no longer strips icon-sprite files down to nothing

## [1.5.1]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.5.1/dev-tools-extension.zip

### Added

- Popup auto-detect and Selection Assist now recognize VOIP dial strings and SDP session descriptions and show a dedicated preview for each
- Text inputs can now show a small "×" button to clear their value once something is typed (e.g. the Cookies Viewer's URL field)

### Changed

- CryptoJS tool: Algorithm is now picked from two rows of buttons (Encrypt/Decrypt, Hash) instead of a dropdown
- CryptoJS tool: switching between hash algorithms, or between cipher algorithms once a key is already entered, now recomputes the output automatically instead of requiring another click
- Cookies Viewer: URL field can now be cleared with one click, and each cookie's "Delete" action is listed before "View"
- Standalone tool tabs (CryptoJS, Bcrypt, Password Generator, etc.) now show their tool name in the browser tab title instead of a generic one
- Popup opens a little faster — the header's dropdown menus (Settings, Help, Recommended web tools, Add-ons, IndexedDB Exporter) now load their content the first time you open them instead of all upfront

### Fixed

- CryptoJS, Bcrypt, and Password Generator tool pages no longer let their centered card touch the edges when the page needs to scroll

## [1.5.0]

### Added

- New opt-in "Selection Assist" (Add-ons menu): select text on any webpage and a small icon appears next to it when it looks like a JWT, date, URL, color, cron expression, Base64, and more — click it to preview the decoded result right there, without opening the extension popup
- TLV preview's field values now show a tooltip with the full value on hover instead of being silently cut off

### Changed

- QR Code tool: Copy now shows a toast notification instead of temporarily relabeling the button "Copied!"
- QR Code tool: "Reset to default" no longer resets the export format (PNG/SVG/JPG) — only the style options
- QR Code tool: Padding is now a percentage of size instead of a fixed pixel amount, so it stays proportional at every size
- QR Code tool: An empty input now shows a faded placeholder QR code instead of a plain "Enter some data..." message
- QR Code tool: The Frame section is marked "Coming soon" and disabled — it's not ready for use yet

### Fixed

- Dates typed without a year (e.g. "Jul 4") now assume the current year instead of defaulting to 2001
- Regex test-string box now fills its available space correctly
- SVG Preview now renders `<use>` elements that link to icons in another SVG file (e.g. `<use href="https://example.com/icons.svg#icon-id">`), which browsers otherwise refuse to display
- Popup auto-detect no longer mistakes a phone number (e.g. a zero-prefixed national number like "0987654321") for a Unix epoch timestamp
- QR Code tool: Preview no longer looks jagged for non-square dot/corner styles (rounded, dots, classy, etc.)
- QR Code tool: WiFi, vCard, Email, and SMS templates no longer generate a QR code from blank required fields
- QR Code tool: Camera scan failures now show the actual reason (permission denied, camera already in use, no camera found) instead of one generic message

## [1.4.0]

### Added

- The QR Code tool is now fully available (previously showed a "Coming soon" placeholder)
- SVG preview now supports mousewheel zoom and click-and-drag panning, plus a zoom control menu (zoom in/out, reset to 100%, center view) in the top-right corner

## [1.3.4]

### Added

- Warns when the browser's "Allow access to file URLs" permission is off for this extension, since local file viewing needs it — shown as a badge on the toolbar icon and in the popup's Add-ons menu, with a button to jump straight to the extension's settings page to enable it

### Changed

- Disabled toggle buttons in Settings (default Beautify options, password character sets) now show an outlined style instead of a flat background, making it easier to tell which ones are on

## [1.3.3]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.3.3/dev-tools-extension.zip

### Added

- Files opened directly from a URL (e.g. a CDN link) now show their origin and path in the toolbar (e.g. `https://cdn.example.com/.../file.js`) instead of just the bare filename, so you can tell where the file actually came from at a glance

## [1.3.2]

### Added

- The JSON viewer can now expand string fields that are themselves JSON text nested multiple levels deep, via a new "Expand Nested JSON" option (shown only when applicable)

### Fixed

- JSON wrapped in a stray quote (e.g. `'{"a":1}'` copied from a console log) is now detected and parsed correctly instead of showing as plain text or a garbled escaped string

## [1.3.1]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.3.1/dev-tools-extension.zip

### Added

- The popup's auto-detector now recognizes and decodes EMVCo/VietQR-style TLV (Tag-Length-Value) strings, showing a field-by-field breakdown

### Fixed

- Diff Compare no longer goes blank when clearing one side of a two-file comparison
- Hover tooltips in Monaco editors (e.g. the Find widget's button hints) no longer render pinned to the top-left corner of the page instead of near the button — most noticeable in Diff Compare's single-file view
- Short hover tooltips (e.g. keyboard-shortcut hints) no longer flicker by wrapping onto two lines and overlapping a neighboring toolbar button

## [1.3.0]

### Added

- The popup's date auto-detect preview now also shows an ISO 8601 row
- Quick View now shows an "Undo" button next to Save right after a drop/paste replaces existing content, so an accidental drop/paste can be reversed

### Changed

- Hid the Format tool's "Print width" option for the CSS tab, since Prettier doesn't apply it there

### Fixed

- Copying a color swatch from the popup's color auto-detect preview now shows confirmation feedback (it silently did nothing visible before)
- Pasting into Quick View no longer shows a "not valid JSON" warning for content that was never meant to be JSON; pasted content is now named with a timestamp instead of always "pasted"
- Sharing a dropped file from the popup no longer permanently changes which tab ("Saved files"/"Shared files") opens by default next time — it now only jumps there for that one action
- Log-level detection (log file coloring, and the "is this a log?" auto-detect) no longer misidentifies a lowercase word like "error" inside an XML/HTML tag as a real log level
- Pasted log content containing embedded XML/HTML fragments is no longer misdetected as an HTML document

## [1.2.56]

### Added

- Viewer support for `.yaml`/`.yml`, `.sql`, and `.graphql`/`.gql` files — including drag-and-drop, Diff Compare, and sharing to dpaste/Pastebin

### Fixed

- Syntax highlighting colors (strings, numbers, keywords, types, etc.) weren't actually being applied in the viewer for any language due to a stale internal mapping — now fixed

## [1.2.55]

### Added

- Tooltips on the popup's "Saved files"/"Shared files" tabs explaining what populates each list
- Sharing unsaved Quick View content now also saves it into the "Shared files" list; hitting Save afterward carries that share link over into the new saved-file entry too

### Changed

- The popup's "Open as Log/JSON/Code" and auto-detect preview "open" buttons, plus the right-click context menu's "Open selection as ..." and its keyboard shortcuts, now open content in Quick View instead of saving it straight to your file history — use the viewer's Save button if you want to keep it
- Dropping a supported file onto the popup now asks whether to Quick View it or upload & share a link, instead of always uploading right away; the choice can be remembered in Settings. An unsupported file type still just shows an error toast
- Removed the now-unused "Keep saved clipboard entries for" setting

### Fixed

- The viewer no longer flashes its empty drop-zone state behind the loading spinner while a CDN/shared-link file or a saved/Quick View handoff is still resolving
- A local `.js`/`.ts`/`.css` file whose source happened to contain an HTML-like string (e.g. `el.innerHTML = '<div>...</div>'`) was sometimes misclassified and shown as HTML instead of its real type

## [1.2.54]

### Added

- Viewer tabs can now open a file by dropping it anywhere on the page, even while another file is already open — no need for a new tab
- Pasting text anywhere on the page loads it directly as a new file, and the empty-state drop zone also has Browse/Paste buttons
- A dropped/pasted file's detected type can now be corrected from the toolbar's type badge, same as a saved file
- A brief loading spinner now shows while a file is being opened, whether dropped/pasted in or loaded normally

### Changed

- Renaming works again for a file you've dropped/pasted in but haven't saved yet, and the name you pick is used once you save it
- Removed the old "Paste" button from the viewer toolbar, replaced by pasting anywhere on the page
- The "Copy origin link" button is hidden for a dropped/pasted file that hasn't been saved yet, since there's no real link to copy until then
- Saving a dropped/pasted file updates the address bar in place instead of a full page reload
- Right-clicking while dragging a file over the page no longer pops open the browser's context menu
- Code viewer now beautifies JS/JSX/TS/TSX/CSS by default — except plain `.js`, which still shows as-is by default since it's usually already-minified

### Fixed

- Dropping or pasting an unsupported file (e.g. an image) now shows an error message instead of displaying garbled binary content

## [1.2.53]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.53/dev-tools-extension.zip

### Added

- New shared `Badge` component (color/variant/size props, daisyUI-backed) used by the demo page's toast samples

### Changed

- Tooltip color variants now match daisyUI's own tooltip colors exactly, including the default (no color) tooltip
- `btn-secondary`/`btn-accent`/`badge-secondary`/`badge-accent` no longer render the same color as `btn-primary`/`badge-primary` in every theme

## [1.2.52]

### Added

- New viewer for `.csv` and `.tsv` files — a searchable/filterable table view (same layout as the JSONL viewer) plus a Raw tab

### Changed

- Popup's quick-copy password button show tooltip

### Fixed

- Sharing a saved file now shows the actual upload error (e.g. the server's own error message) in the toast instead of a generic "Share failed"

## [1.2.51]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.51/dev-tools-extension.zip

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.51/dev-tools-extension.zip

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.51/dev-tools-extension.zip

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.51/dev-tools-extension.zip

### Added

- Popup auto-detect now recognizes pasted cURL commands and converts them into a JS fetch/axios, Node, Python, Go, or PHP request snippet — last-picked language is remembered across popup sessions

### Fixed

- Viewer's "Compare" button now forwards the current file's real name into Diff Compare instead of a generic timestamp-based one

## [1.2.50]

### Added

- IndexedDB export menu now shows per-store details (record count, key path, auto-increment, indexes) in an expandable section for each database

### Changed

- IndexedDB export menu is now a centered dialog matching Settings/Help/Web Tools, instead of an anchored dropdown

## [1.2.49]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.49/dev-tools-extension.zip

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.49/dev-tools-extension.zip

### Added

- Share a local file opened directly from disk (not just pasted/clipboard content) straight from the viewer toolbar
- New "Shared files" tab in the popup, next to "Saved files", listing local files you've shared with copy-link/remove/clear-all
- Drag and drop a supported file straight onto the popup to share it — duplicate drops of the same content reuse the existing link instead of re-uploading
- Configurable link expiration for Pastebin and dpaste shares (Settings → Upload), so shared links don't pile up against provider storage limits
- Optional dpaste API token, so shares can be tied to your dpaste account instead of uploading anonymously
- Client-side file-size check before sharing, with a clear error instead of an opaque upload failure
- Shared-link expiry now shows in the "Shared by ..." tooltip
- Popup remembers which of Saved/Shared files was last active

### Changed

- Popup's "Open as Log/JSON/Code" now clears the input box after opening it

### Fixed

- Sharing a dropped file no longer crashes when the popup's clipboard write fails right at drop time
- dpaste's "Link expires (days)" setting now clamps to its 1–365 day range as you type

## [1.2.48]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.48/dev-tools-extension.zip

### Added

- Added Tech-stack detectors for Mintlify, MediaWiki, Datadog RUM, Magento Hyva theme, Axeptio, and reCAPTCHA

### Fixed

- Right-click "Open as ..." menu items now work on `view-source:` pages
- "Copy Paste Enable" add-on no longer breaks copy/paste inside embedded code/rich-text editors (Monaco, Lexical, CodeMirror, ProseMirror, Slate, Quill, Draft.js)

## [1.2.47]

### Added

- Validated and replace with offical log for all of current supported Tech-stack detector
- Replaced a few more emoji/text placeholders (Add-ons menu icons) with proper icons

## [1.2.46]

### Changed

- Restyled the viewer toolbar's filename/rename area, showing file size and line count under the name instead of off to the side
- QR Code popup menu item is no longer disabled

### Fixed

- Toast notification colors weren't applying — react-toastify's own default styles were winning over our theme
- Fixed several small viewer toolbar and font-size control styling issues

## [1.2.45]

### Fixed

- Fixed the Code/HTML/SVG viewers sometimes showing a blank page for `.css`, `.js`, `.html`, `.svg`, `.ts`, `.jsx`, and `.tsx` files
- `.jsx`/`.tsx` files were sometimes wrongly detected as HTML, which broke Beautify on them
- Fixed a "process is not defined" error breaking Beautify in the Code/HTML/SVG/XML viewers

## [1.2.44]

### Added

- Add-ons menu's "Auto-detect viewer by type" now shows a count badge (e.g. "3/9") of how many file types are currently enabled
- Replaced several emoji/text placeholders (QR Code, expand/collapse arrows, keyboard shortcuts) with proper icons for a more consistent look

### Changed

- Settings' "Formatting style" toggles and the Add-ons "Auto-detect viewer by type" toggles now use the same button style as other toggles across the extension (e.g. Quick-password fallback)
- Restyled the viewer toolbar's save/discard/rename/font-size controls for a more compact, consistent look
- Cookies Viewer's Refresh and Copy All buttons moved next to Load for easier access
- QR Code tool is temporarily marked "Coming soon" while it's finished for a future update

### Fixed

- Safe Password Generator no longer lets you turn off every character set at once (previously only showed a warning)
- Fixed several CSS/layout issues across the standalone tool pages (Password, Cookies, Diff Compare, Code Formatter)

## [1.2.43]

### Fixed

- Diff Compare no longer guesses a dropped/picked file's type from its content — it now trusts the file's own extension, fixing Markdown files (and others) sometimes being shown with the wrong syntax highlighting
- Fixed a crash in Diff Compare when replacing one side of an active comparison with a file of a different format

### Changed

- Viewer and standalone tool pages now fade in once fully loaded instead of possibly flashing the wrong color theme for an instant

## [1.2.42]

### Changed

- Continued consolidating the extension's buttons, text fields, checkboxes, toggles, and sliders into a shared set of reusable components — no user-visible changes
- Reworked the two color-picker components to no longer depend on the DaisyUI styling library, keeping them portable for reuse in other projects — no user-visible changes
- Renamed a few internal styling class names for clarity — no user-visible changes

## [1.2.41]

### Changed

- Finished migrating the remaining hand-rolled CSS (Cookies viewer, Diff Compare, QR Code, SVG preview) to Tailwind + DaisyUI, and every button across the extension now shares the same DaisyUI styling — one consistent, more polished look everywhere
- Replaced several custom-built UI pieces (dropdown/select menus, toast notifications, drag-and-drop file dropping) with well-established open-source libraries for more reliable, consistent behavior
- Reorganized the codebase's internal file structure for maintainability — no user-visible changes

## [1.2.40]

### Added

- New XML file viewer — syntax-highlighted with a Beautify option and a Raw tab, matching every other supported file type
- Added a Prettier settings section to set default formatting options for Beautify/Code Formatter
- Popup's Add-ons menu now has an "Auto-detect viewer by type" option — toggle which file types (JSON, Log, JS, XML, etc.) the extension intercepts, individually or all at once
- Added CSS Gradient (cssgradient.io) to the popup's Recommended Web Tools list

### Changed

- Beautify no longer runs automatically on JS/TS/CSS files — most CDN-hosted files are already minified, and auto-formatting mangled them; word wrap still applies by default
- Improved text contrast for muted/secondary text across many color themes, where it was previously hard to read
- Replaced the beautify engine with Prettier for more consistent formatting and updated options to match — JSX/TSX files can now be beautified too, no longer limited to plain JS/TS/CSS/HTML

### Fixed

- File-type detection now double-checks the server's response against the URL's extension for every file type (previously only done for SVG) — a 404/error page served at a `.js`/`.css`/etc. URL now correctly falls back to the HTML/XML viewer instead of showing garbled code
- Fixed XML files opened directly from disk (`file://`) sometimes showing "This XML file does not appear to have any style information..." instead of the actual file content

## [1.2.39]

### Added

- Pasting a CSS gradient (e.g. `linear-gradient(...)`) into the popup now shows a live color swatch preview, same as other auto-detected formats

## [1.2.38]

### Changed

- Migrated every standalone tool page (Password, Bcrypt, CryptoJS, Diff Compare, QR Code, Cookies, Code Formatter) and the file viewer from hand-rolled CSS to Tailwind CSS + DaisyUI — buttons, inputs, checkboxes, and alerts now share one consistent design system across the whole extension, matching the same look in every color theme

## [1.2.37]

### Fixed

- QR Code tool's scan camera preview now keeps a fixed square aspect ratio instead of stretching
- Switching QR content templates (Website, WiFi, vCard, etc.) now clears the previous template's value and fields instead of carrying over stale, likely-incompatible text
- QR Code tool's Create tab now reflows properly instead of overflowing on narrower windows, and the generated preview image no longer leaves blank space inside its frame

## [1.2.36]

### Added

- Added a QR Code tool — generate a QR Code with custom colors, dot styles, and an embedded logo, and scan QR codes from an image file or your camera
- Right-click selected text and choose "Create QR from selection" to open it straight into the QR Code tool
- Added an instant screenshot-select QR scanner — drag-select any area of the page (via the popup's new header button or the Alt+Shift+Q shortcut) to decode a QR Code on screen without saving a screenshot first
- New "Shortcuts" tab in popup Settings, listing all of the extension's keyboard shortcuts with a link to your browser's own page to customize them; hover a shortcut to see its full name (e.g. "⌥⇧Q" → "Alt+Shift+Q")
- Every right-click "Open as ..." action now has a matching keyboard shortcut — Alt+Shift+L/J/C for Log/JSON/Code are bound by default; Diff Compare, Create QR from selection, and the standalone tools (Password, Bcrypt, CryptoJS, Code Formatter) are ready to bind from the Shortcuts tab (Chrome only allows 4 shortcuts to have a default binding)
- QR Code tool's Scan Image now works from any tab (Create, Scan Camera, ...) — drop an image or paste one (Cmd/Ctrl+V) anywhere on the page and it switches over and scans it automatically, without losing whatever you had typed on the other tabs
- QR Code tool's Create tab can now build a Website, Multi-URL, contact (vCard), SMS, WiFi, Email, Plain Text, or Phone QR code from a plain form instead of hand-typing the raw encoding, with inline validation for required fields
- QR Code tool: "Reset to default" button, a "Randomize style" button, gradient and transparent background color options, theme-color presets, plain-English error correction labels, and logo size/background controls
- QR Code tool: size and padding are now preset chips (128–1024px), and you can export as PNG, SVG, or JPG
- QR Code tool: pick a decorative frame (birthday, wedding, holidays, and more) to preview your QR code centered on top of it

## [1.2.35]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.35/dev-tools-extension.zip

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.35/dev-tools-extension.zip

### Added

- Settings' Upload tab now warns that dpaste.com (the default, no-account provider) occasionally has downtime, and suggests switching to GitHub Gist or Pastebin if a share fails

### Changed

- "Copy Paste Enable" is now a one-click action in the popup's Add-ons menu that runs on just the current tab, instead of a setting that silently ran on every page all the time

### Fixed

- Fixed "Copy Paste Enable" breaking the extension's own editor pages (viewer, Diff Compare, Code Formatter, etc.) — it was overriding copy/paste/select-all/right-click handling everywhere, including on Monaco's own editor, which relies on that same behavior internally

## [1.2.34]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.34/dev-tools-extension.zip

### Added

- New "IndexDB Exportor" popup header menu — lists the current tab's IndexedDB databases (name, version, store count, record count) with a one-click download of each database's contents as JSON

## [1.2.33]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.33/dev-tools-extension.zip

### Added

- Extension logo now shows a small dev-build badge in the corner whenever the app is running from `yarn dev`, so a development build is never mistaken for a production one — shown consistently across the popup, viewer, Diff Compare, and every standalone tool
- Every viewer/diff/tool page header now shares one `ExtensionLogo` component instead of each repeating its own copy of the same logo markup and styling

### Changed

- The extension's logo is now the vector `icon.svg` everywhere in the app (popup, viewer, Diff Compare, standalone tools, and the file-viewer tab's favicon) instead of the low-resolution `icon-32.png` raster image

### Fixed

- Fixed the build breaking after upgrading `monaco-editor` to 0.56.0 — that release restructured how Monaco's languages and core editor are loaded; the extension now follows the new layout, and editors still load only the specific languages each page needs rather than pulling in Monaco's full language set
- Fixed log lines being mis-colored when their message text happens to contain another level's keyword (e.g. an INFO line mentioning "notice") — a bracketed `[LEVEL]` tag, when present, now takes priority over a bare keyword match anywhere in the line

## [1.2.32]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.32/dev-tools-extension.zip

### Added

- New "detect:tech-stacks" auto-detect command in the popup — type it into the input to scan the current tab for frameworks, libraries, CMS/e-commerce platforms, and analytics/marketing scripts, each shown with its logo

## [1.2.31]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.31/dev-tools-extension.zip

### Added

- New "Add-ons" popup header menu for toggling injected page behaviors on/off, with a count badge showing how many are enabled
- "Copy Paste Enable" add-on (on by default) — re-enables copy/paste/right-click/text-selection on pages that try to block them, including CSS-only and keyboard-shortcut-based blocking

## [1.2.30]

### Added

- Viewer toolbar "Paste" button — quick, throwaway swap of the current tab's content with whatever's on the clipboard, reusing the same already-open Monaco editor instead of the popup's "Open as ..." flow (which always opens a brand-new tab). Keeps the current file type as-is (no re-detection) and never writes to the saved-files history — it's an in-memory, this-tab-only preview

### Fixed

- `Button` (`src/viewer/components/Button.tsx`) wasn't a `forwardRef` component, so wrapping it in a `Tooltip` handed the clone's ref to the component instance instead of the real `<button>` DOM node, silently breaking that tooltip's floating-ui positioning

## [1.2.29]

### Added

- Popup auto-detect now recognizes pasted cookie strings (`name=value; name2=value2; ...`, an optional leading `Cookie:` prefix stripped), previewing each cookie as a copyable name/value row
- New "View Cookies" popup menu item and standalone Cookies Viewer tool (`src/cookies/`) listing every cookie for a page (name, value, domain, path, expires, secure, httpOnly, sameSite), with Copy/Copy all/Refresh/Delete actions — the page also has its own editable URL field, so it works as a deep-link destination on its own, not just something opened from the popup
- Cookie values that parse as JSON (raw or percent-encoded) get a "View" button — opens a read-only dialog with the value rendered in a read-only Monaco JSON editor (syntax highlighting, folding, matching the app's theme) plus its own Copy button, without saving the value anywhere
- `Tooltip` content is now capped to 10 lines instead of growing unbounded for long/JSON content

### Changed

- `Tooltip` no longer wraps its child in an extra `<span>` — it clones the single child element via `cloneElement` and forwards the positioning ref plus hover/focus handlers directly onto it, so it no longer breaks flex/grid layout or `:first-child`/button semantics around the wrapped element
- Cookies Viewer's target page is now carried as a `?url=` query param on the tool page's own address instead of a one-shot `chrome.storage.local` handoff — fixes a "This link has expired" error on reloading the tab, since a one-shot key is consumed on first read

## [1.2.28]

### Added

- Auto-detection of the extension's own dpaste.com/Pastebin.com/GitHub Gist share links — opening a link created by the Share feature (tagged with `?source=dev-tools&key=...&fileType=...`) now extracts the shared content straight from the provider's page and swaps in our viewer, instead of showing the provider's own paste page
- Viewer toolbar shows a "detected from ..." chip (provider logo + origin host domain) whenever content came from one of these share links, with a button to copy the origin share link back to the clipboard
- Provider logos (dpaste, GitHub Gist, Pastebin) now render in the Settings → Upload provider picker, the popup's saved-files list, and the viewer toolbar's "Share with .../Shared by ..." tooltips (`shareProviderMeta.tsx`'s `ShareProviderLabel`)
- Saved-files list rows show size/line-count meta text alongside the filename, and a "Share with ..." tooltip naming the currently configured provider before a file has been shared
- Help menu lists the sites the extension intentionally leaves alone (`IGNORED_HOSTS`) so it's clear why those need paste-into-popup instead of automatic detection

### Fixed

- `raw.githubusercontent.com`/`gist.githubusercontent.com` raw file viewing silently broke — those hosts serve a CSP `sandbox` header with no `allow-scripts` token, which blocks script execution in any iframe injected into the page in place. Detected up front now, falling back to the existing background-worker handoff (tab navigation) instead of a blank/broken frame
- Detected GitHub Gist share links now use that same background-handoff navigation — `gist.github.com`'s own CSP blocks framing a `chrome-extension://` iframe, so an in-place rewrite never rendered anything
- Downloaded filename for a detected share link now always carries the correct extension — previously an opaque paste ID (e.g. `HBJBRRRWB`) was used verbatim with no extension at all
- `Tooltip` content can now be rich JSX (not just plain strings), and long tooltip text wraps instead of overflowing

## [1.2.27]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.27/dev-tools-extension.zip

### Added

- Toast notifications (popup's saved-files list) on share/upload/copy — success, error, "not configured", and re-share results now surface feedback instead of failing silently
- Re-upload button for already-shared saved files, letting a stale/expired share link be replaced with a fresh upload without losing the existing "copy link" action
- `Toast` and `Tooltip` (`src/tools/shared/`) both gained a shared `color` prop (`info` / `success` / `warning` / `error`) mapped to the existing theme log-level tokens
- Saved-files list rows now show a tooltip with the full date/time on the file-type chip, and an "Open viewer" tooltip on the row itself

### Changed

- `Toast` component moved from `src/viewer/components/Toast.tsx` to the shared `src/tools/shared/Toast.tsx` so the popup can reuse it alongside the viewer
- Saved-files list row layout split into two lines (type chip + action buttons on top, timestamp + filename below) to fit the new re-upload button

## [1.2.26]

### Added

- Shared `PasswordInput` component (`src/tools/shared/`) with a 👁/🙈 show/hide toggle; replaces the raw masked inputs for the GitHub Gist token and Pastebin dev/user keys in Settings → Upload
- Settings → Upload provider select now has a quick "open provider website" link button (skipped for the custom endpoint), and each provider's setup hint text is now a clickable link
- CLAUDE.md rule documenting how to log new emoji/char icons into `src/icons/icon_name.*.md` when adding new UI

## [1.2.25]

### Added

- Share feature — upload the current file to a cloud paste provider (GitHub Gist, dpaste.com, Pastebin, or a custom endpoint) and copy back a shareable link, from both the viewer toolbar and the popup's saved-files list
- Settings → new "Upload" tab to configure the share provider (API keys/tokens, custom endpoint URL/method/headers/response path)
- `host_permissions: ['<all_urls>']` so the share upload `fetch()` calls aren't blocked by CORS, needed since the "custom" provider allows any server URL

## [1.2.24]

### Added

- `.svg` file viewer — Preview tab (rendered like a browser would) + Source tab (Monaco) with Beautify, Minify, and Download controls, including proper support for Chrome's native SVG viewer
- `svgMinify.ts` no longer shortens element `id`s, avoiding collisions between multiple minified SVGs on the same page (popup and viewer both)

### Changed

- Viewer toolbar rename is now only available for clipboard/"Open as ..." content, where a new name can actually be saved
- Toolbar filename tooltip now uses the shared `Tooltip` component instead of native `title`, removing its slow hover-delay

## [1.2.23]

### Added

- New `src/icons/` set of hand-authored SVG icon components (`Archive`, `Checked`, `Copy`, `DeleteSign`, `Dice`, `DiffFiles`, `DownloadV1`, `Edit`, `Error`, `Fantasy`, `GoodPincode`, `HashtagLarge`, `Help`, `Json`, `Log`, `OverviewPages4`, `Save`, `Search`, `Settings`, `ShowRightSidePanel`, `Shuffle`, `SourceCode`, `Sparkling`, `Toolbox`, `Trash`, `WordWrap`, plus the pre-existing `PasswordV2`/`Synchronize` restyled) replacing every literal special character and emoji previously used as a button/menu-item icon across the popup, viewer toolbar, and all standalone tool pages (Diff Compare, Password Generator, Bcrypt, CryptoJS, Code Formatter) — fixes inconsistent glyph rendering across platforms/fonts
- `src/viewer/paletteMeta.ts` — new `PALETTE_META` record (`{ emoji, name, logo? }` per theme) replacing the emoji baked directly into `PALETTE_LABELS` strings; themes with a known official/community logo (Claude, Codex, GitHub, Linear, Notion, Slack, Vercel, Raycast, Ayu, Dracula, Gruvbox, Everforest, Rosé Pine, VS Code, Xcode, Atom/One, Cobalt2, Catppuccin, Material Design, Synthwave '84, Tokyo Night, Sentry, Shades of Purple) now render their real logo (`src/logos/*`) in `ThemeSelect` instead of a generic emoji
- `PopupMenus.tsx`'s "Open as JSON/Code/Log" menu items and `WebToolsMenu.tsx`'s external tool entries (color tools, regex tester, favicon generator, image compression, Lottie preview, meta-tag preview) gained matching real logos/icons in place of their emoji
- `ThemeSelect` now collapses to icon-only at the `md` breakpoint using each theme's dedicated icon node, instead of the previous sliver-width text truncation (unblocked by moving the per-theme emoji out of the `PALETTE_LABELS` string)

### Changed

- `src/utils/settings.ts`'s `PALETTE_LABELS` dropped its baked-in emoji prefix (now plain display names); the emoji/logo lives in the new `PALETTE_META` in `src/viewer/paletteMeta.ts` instead, kept separate because it imports image assets and `settings.ts` is also pulled into the `background/index.ts` service worker bundle, which must not carry image assets

## [1.2.22]

### Added

- 39 new viewer/Monaco color themes cloned from Claude Code's and Codex's own "code appearance" theme lists (`theme.css`/`types/index.ts`/`settings.ts`/`useTheme.ts`/`monacoSetup.ts`): Claude Light/Dark, Pierre Light/Dark, One Light, Vitesse Light/Dark, Min Light/Dark, Rosé Pine Dawn/Rosé Pine, Slack Light/Dark, GitHub Dark Dimmed, Dracula Soft, Absolutely Light/Dark, Codex Light/Dark, Everforest Light/Dark, Gruvbox Light/Dark, Linear Light/Dark, Notion Light/Dark, Proof Light, Raycast Light/Dark, Vercel Light/Dark, Xcode Light/Dark, Lobster, Material Dark, Matrix, Oscurange, Sentry, Temple — skipping palettes already covered (One Dark Pro, VS Code Light+, Ayu Dark)

### Changed

- `PALETTE_ORDER` (`settings.ts`) now sorts the theme picker alphabetically by family name instead of by when each theme was added, with the light variant of any family listed before its dark counterpart (e.g. `claude-light` before `claude-dark`, `vscode-light` before `vscode-dark`)

### Fixed

- The shared `Select` component (`src/tools/shared/Select.tsx`, used by the theme picker and every other in-app dropdown) didn't reliably focus its currently-selected option when opened: the dropdown stays `visibility: hidden` until `@floating-ui/dom` resolves its position asynchronously, so the focus effect's `.focus()` call — previously gated on `open` alone — fired before the list was actually visible and silently failed, leaving arrow-key navigation dead until the user manually `Tab`bed onto an option. The effect now also waits on `ready`
- `Select`'s dropdown scrolled the active option to the bottom edge of the list instead of centering it (`scrollIntoView({ block: 'nearest' })` → `{ block: 'center' }`), and its focus-only-on-`:focus-visible` option styling could stay unhighlighted after a mouse-opened menu (chromium's focus-visible heuristic doesn't always fire for a script-triggered `.focus()`) — switched to plain `:focus` so the highlighted option always matches the hover style
- `Select`'s closed toggle button ignored `ArrowUp`/`ArrowDown` (only Enter/Space opened it, matching native `<button>` click semantics); it now opens the dropdown straight on either arrow key, same as a native `<select>`

## [1.2.21]

### Added

- `.md` file viewer (`MarkdownViewer.tsx`) — Preview tab renders GFM markdown via `marked`, sanitized with `DOMPurify` (markdown can embed raw HTML/scripts), plus a Source tab (Monaco, `markdown` language); wired through `FileType`, `detectFileType` (URL extension + `text/markdown` Content-Type), and the toolbar's type switcher
- Relative `img`/`a` paths in rendered markdown now resolve against the file's real source URL instead of the extension's own iframe origin (which previously left any relative path broken)

### Fixed

- `LogViewer`'s ANSI "Colors" view never actually applied any foreground/background color — `ansi_up` (with `use_classes: true`) emits classes named `ansi-<color>-fg`/`ansi-<color>-bg`, but `LogViewer.css` defined the reverse (`ansi-fg-<color>`/`ansi-bg-<color>`), so only bold/underline (always inlined by the library) ever rendered
- Viewer content panes with real DOM content taller than the viewport (e.g. the new Markdown preview) weren't scrollable — `.app__content`'s flex-column default `min-height: auto` let it grow to fit content instead of shrinking to the available space, and `body`'s `overflow: hidden` then silently clipped the rest instead of scrolling

### Removed

- Viewer toolbar's font-family and tab-size pickers (`EditorControls`/`Toolbar`) — Diff Compare and popup Settings keep theirs; the viewer toolbar now only exposes font-size

## [1.2.20]

### Added

- Popup Settings gained a "Font family" selector for the viewer/standalone-tool text (`useAppFont.ts`/`fontFamily.ts`), offering five self-hosted monospace presets (Fira Code, JetBrains Mono, Cascadia Code, Roboto Mono, Source Code Pro — bundled as `public/fonts/*.woff2`) alongside the existing "system" default, applied consistently across Monaco (`monacoSetup.ts`'s `MONACO_FONT_FAMILY`) and the shared `--font-mono`/`--font-sans` CSS vars
- Popup Settings and the viewer's `EditorControls`/`Toolbar` gained a "Tab size" control (`viewerTabSize` in `settings.ts`), synced across all viewers (Log/Json/Jsonl/Code/Html) the same way `viewerFontSize` already was

### Fixed

- "Open selection as..." context-menu actions (Log/JSON/HTML/Code) lost real line breaks in the selected text — Chrome's own `info.selectionText` collapses them into spaces, which silently corrupted `.jsonl` content (each line is a separate JSON object) when opened or copied back out. `background/index.ts` now re-extracts the selection from the page itself via `innerText` (preserving `\n`), falling back to `info.selectionText` only if that injection fails (e.g. restricted `chrome://` pages)

## [1.2.19]

### Removed

- Dropped HSV from the color auto-parser's format list (`ColorPreview`/`color.ts`) — CSS has no `hsv()` color function (unlike `hsl()`, which covers the same cylindrical remapping of sRGB with no gamut/precision difference), so the value could never be rendered as a real swatch or reliably round-tripped back through the auto-parser if copied and pasted back in

### Changed

- Popup's shared `.popup__btn` sizing switched from a hardcoded `7px 10px` padding to the `--space-*` token scale (new `--space-7`/`--space-8`/`--space-9` tokens added to `theme.css`), growing button height slightly — `index.html`'s popup `min-height`/width recalculated accordingly (568×401 → 572×413) and `CLAUDE.md`'s sizing formula doc updated to match
- `DataUriPreview`/`SvgPreview`'s near-identical `.data-uri-preview__thumb`/`.svg-preview__thumb` thumbnail styles consolidated into one shared `.popup__preview_thumb` class, with its max-height increased (120px → 188px) to make better use of the taller popup
- Auto-parser's regex "test string" preview font bumped a step (`--font-size-1` → `--font-size-2`) with explicit `line-height: 1.5` for readability
- Sample "SVG (extension icon)" input (`sampleInputs.ts`) now sourced by importing `public/icon.svg` directly (via `?raw`) instead of duplicating its markup as a hardcoded string, so the sample can't drift out of sync with the real extension icon
- Extension icon (`public/icon.svg`) re-exported at a larger canvas size (512×512 → 1048×1048, same `viewBox` so the artwork itself is unchanged) for a sharper source asset

### Housekeeping

- Started an `icons/` folder to stage SVG icon replacements for the emoji currently used as button icons across the popup/standalone tools (tracked in `icons/icon_name.txt`), toward eventually converting them to real SVGs for consistent rendering across platforms/fonts

## [1.2.18]

### Fixed

- Popup Settings panel closed itself before a theme/clipboard-retention/font-size selection could register — `Select`/`ThemeSelect` dropdowns portal to `document.body` as siblings, not DOM descendants, of `.popup-settings-menu__dropdown`, so `SettingsMenu`'s outside-click check saw the option click as outside and dismissed the whole panel on `mousedown`. Now ignores clicks landing in `.select__dropdown`

### Changed

- Popup's "Open as HTML" replaced with "Open as Code", reusing the same `detectCodeKind` sniff "Open selection as Code" (context menu) already uses, so pasted/clipboard text resolves to HTML/CSS/JS/log/plain-text automatically instead of always being forced into HTML
- Viewer toolbar's file-type badge/switcher (`Toolbar.tsx`) now colors per `FileType` instead of one flat accent color, matching the popup's saved-files chip colors
- Extracted the type→color mapping shared by the popup's saved-files chips and the viewer toolbar's badge into one `src/styles/fileTypeColors.css` (`--file-type-<type>` custom properties), replacing ~20 duplicated per-type CSS blocks across `popup.css`/`main.css` with a single generic `--file-type-color`-driven rule in each; `Select` gained a `style` passthrough prop so the color can be set on its wrapper and inherit into the nested `.select__toggle`

## [1.2.17]

### Changed

- Every Monaco editor mount (viewer's `CodeViewer`/`HtmlViewer`/`JsonViewer`, Diff Compare's `SingleEditor`, Code Formatter's `Editor`) now sets `lineNumbersMinChars: 4`, matching `LogViewer`'s existing value — the line-number gutter no longer visibly resizes/shifts content right after the editor mounts, since Monaco no longer has to auto-grow it from a 1-2 char default
- Shared `<Select />` (`src/tools/shared/Select.tsx`, used by every custom dropdown across the viewer, standalone tool pages, and popup) swapped its `▾` text glyph for an inline SVG chevron, and now explicitly `scrollIntoView`s the selected option when the dropdown opens — it previously relied on `.focus()` alone, which doesn't reliably scroll a long list since the dropdown renders into a `document.body` portal outside its own in-flow position
- Viewer toolbar (`Toolbar.tsx`/`main.css`) is now responsive at two new breakpoints (this codebase's first `@media` queries) — at 1280px (`xl`) and below, `toolbar__left`/`toolbar__right` each take full width and stack instead of clipping, and `toolbar__right` wraps its own buttons, now that its growing button count no longer fits one row on narrower viewports; this has to trigger at a wider viewport than the icon-only collapse below, otherwise the filename/badges stay squeezed onto the same row as a still-mostly-full-width `toolbar__right` for one breakpoint too long and clip even a short filename. At 1024px (`lg`) and below, every toolbar button's text label collapses to icon-only (`EditorControls`' Format/Compare/Wrap/Map, plus Toolbar's own Copy/Download) — each keeps its existing `title` tooltip as the accessible name. The theme picker's label can't drop to icon-only the same way yet (its emoji+name is one string, not a separate icon node — see `PALETTE_LABELS`), so it's capped to a sliver-width truncation instead as an interim measure
- Added `-webkit-font-smoothing: antialiased` / `-moz-osx-font-smoothing: grayscale` / `text-rendering: optimizeLegibility` to the viewer/standalone-tool-pages' and popup's base `body` rule (`main.css` and `popup.css` each define their own `body`, so both needed the change) for crisper text rendering, matching how most native macOS/Windows apps render UI text

## [1.2.16]

### Changed

- JS/TS/CSS/HTML syntax highlighting is now themed per-app-theme instead of sharing one hardcoded `vs`/`vs-dark` base palette — every one of the 17 themes gets its own comment/keyword/type/tag/attribute/regexp colors, matching the per-theme treatment JSON viewing already had. Six new `theme.css` tokens (`--comment-color`, `--keyword-color`, `--type-color`, `--tag-color`, `--attribute-color`, `--regexp-color`) back this, extracted at build time the same way as the existing `--key-color`/`--string-color`/`--number-color`/`--bool-color`/`--null-color` (renamed `src/viewer/jsonTokenColors.ts` → `src/viewer/syntaxTokenColors.ts`, now covering both JSON and code tokens). `monacoSetup.ts`'s per-theme rules replace the old base-only `VSCODE_SYNTAX_FIXUPS`, using Monaco's prefix-based token matching (`comment`, `keyword`, `type`, `tag`, `regexp`, `attribute.name`) to cover every language's tokenPostfix variant in one entry per concept
- `jsoncLanguage.ts`'s custom tokenizer now distinguishes `true`/`false` from `null` (`keyword.bool` vs `keyword.null`), so JSONC gets a distinct null color that plain `.json` can't (Monaco's built-in JSON tokenizer lumps all three into one `keyword.json` token)

## [1.2.15]

### Added

- **Editable type badge** in the viewer toolbar for clipboard-sourced content (paste/"Open selection as ..."/`window.postMessage` flows) — a dropdown (`Toolbar.tsx`'s `onFileTypeChange`) lets the user correct a wrong content-sniffed type instead of being stuck with it. A "?" tooltip (new shared `Tooltip` component) flags the badge as a guess. The override updates the filename's extension and persists for saved files via `putSavedFileMeta`. Real files loaded by URL keep the static badge, since their type isn't a guess
- `'txt'` as a new fallback `FileType` for content "Open selection as Code"/Diff Compare/paste-as-JSON can't recognize as HTML/CSS/JS/log — rendered via the existing `LogViewer` instead of being mislabeled `log`

### Changed

- Consolidated content-type sniffing into one shared `detectCodeKind` (new `src/utils/detectCodeType.ts`, covering log/html/css/js/txt), replacing separate regex heuristics in "Open selection as Code" (context menu, Monaco action, `window.postMessage`), Diff Compare's pasted-content language guess, and `detectContentType.ts`'s non-JSON fallback
- Context menu's separate "Open Selection as HTML" and "as Code" (JS-only) actions merged into one auto-detecting "Open Selection as Code"
- Viewer toolbar's "Compare" button now passes its known `fileType` to `buildCompareSide`, skipping re-detection when the type is already known
- Added a `--font-size-10` (26px) design token; popup header's Help/web-tools menu toggle icons and the "days remaining" chip switched from hardcoded pixel `font-size`s to the shared token scale
- Popup history list gained distinct type-chip colors for `jsonc`/`js`/`jsx`/`ts`/`tsx`/`css` entries, matching the existing per-type chip styling already used for other file types
- Pinned `@types/culori` and `@types/html-minifier-terser` to specific patch versions instead of open major-only ranges

## [1.2.14]

### Changed

- "Saved files" (`src/utils/savedFilesStore.ts`) now split each entry across two IndexedDB object stores instead of one combined record — `filesMeta` (fileName/fileType/size/expiresAt) and `filesContent` (just the content string). The popup's saved-files list only ever needs the former, so it no longer has to deserialize every saved file's full (up to 2MB) content on every popup open just to show a filename/type/timestamp; renaming a file (`viewer/App.tsx`'s `handleRename`) is now a small metadata-only write instead of rewriting the whole record including its content. Existing v1 single-store data migrates automatically via IndexedDB's `onupgradeneeded`

## [1.2.13]

### Changed

- Introduced a shared design-token scale in `src/styles/theme.css` — `--space-*` (4px-based spacing), `--font-size-*`, `--font-weight-*`, `--radius-*`, and `--z-*` (named layering levels) — and converted every `padding`/`margin`/`gap`, `font-size`, `font-weight`, `border-radius`, and `z-index` declaration across the viewer, standalone tool pages, and popup CSS that matched an exact scale value to use the corresponding token, so spacing/type/radius/layering stay consistent instead of ad hoc per-file px values
- Native `<select>` dropdowns across the viewer, standalone tool pages, and the popup (theme picker, dev sample switcher, clipboard retention, viewer font size, CryptoJS algorithm, Obfuscate/Beautify/Minify options, JSONL level/field filters) replaced with a shared custom `Select` component (`src/tools/shared/Select.tsx`), styled consistently with the new design tokens and supporting grouped options (replacing CryptoJS's `<optgroup>`). Its floating-ui portal/positioning logic (`src/tools/shared/useDropdownMenu.ts`) was extracted from the popup's `SamplesMenu`, which now uses the same shared hooks instead of its own hand-rolled version
- "Saved files" (clipboard-loaded viewer content, listed in the popup's history) now live in IndexedDB (`src/utils/savedFilesStore.ts`) instead of `chrome.storage.local` — unlike the one-shot compare/format handoff keys, a saved file's size is arbitrary and its lifetime is unbounded (retention up to 30 days, or pinned forever by renaming it), which doesn't fit `chrome.storage.local`'s ~5MB default quota. Any pre-existing `clipboard_*` entries are migrated over automatically the first time the popup loads its history

### Fixed

- Viewer toolbar's "Format" button opened a blank Code Formatter tab instead of handing off the file being viewed. It now sends the file's content + type through `chrome.storage.local` (same singleton-tab handoff `background/index.ts` already used for Diff Compare), and the Code Formatter auto-selects the matching language tab (JS/CSS/HTML) and fills it in, reusing an already-open Formatter tab if there is one — this button no longer shows for `.jsx`/`.ts`/`.tsx` viewers, since the formatter has no matching language tab for them
- The Diff Compare / Code Formatter handoff keys (`compare_*`/`format_*` in `chrome.storage.local`) had no expiry and were only ever removed by the tab that successfully read them — closing that tab before it loaded (or a dropped runtime message) left the entry orphaned in storage forever. They now carry a 5-minute TTL and a `chrome.alarms`-driven periodic sweep (`background/index.ts`) removes anything that expires unread

### Security

- `content/index.ts`'s `window.postMessage` listener for "Open as .../Add to Compare" is reachable by any page script — including an injected/malicious one — with no cap on content size or call frequency, so a hostile page could force large storage writes or flood the extension with tabs. Content over 2MB (`MAX_OPEN_AS_CONTENT_BYTES`, `src/types/index.ts`) is now rejected outright rather than stored, and calls are rate-limited to 5 per 10 seconds; the same 2MB cap is enforced again in `background/index.ts`'s `openViewerTab` (covers the right-click context menu's selected text, and doubles as the sanity ceiling for the Diff Compare/Code Formatter toolbar handoff writes). A previously-added `unlimitedStorage` permission was reverted in favor of this hard cap — removing the quota outright would have removed the one backstop against a hostile page's content ending up fully written to disk

## [1.2.12]

### Added

- **"Open as Code" viewer** for `.js`/`.jsx`/`.ts`/`.tsx`/`.css` files, mirroring the existing HTML viewer: auto-detected from a raw file's URL extension or content-type (`src/content/index.ts`) the same way `.log`/`.json` already are, plus a new "Open selection as Code" context-menu entry and Monaco right-click action. Rendered by a new generic `CodeViewer` component (read-only Monaco + Raw tab + optional Beautify), with `javascript`/`typescript`/`css` Monaco language contributions registered in `src/viewer/main.tsx`
- **"Format" button** in the viewer toolbar (`EditorControls.tsx`) — opens the standalone Code Formatter tool directly from an HTML/JS/JSX/TS/TSX/CSS viewer
- Full js-beautify option set (indent size/char, brace style, wrap length, ...) now available from both `HtmlViewer` and `CodeViewer` via a new shared `FormatOptionsButton` gear-icon dropdown (`src/tools/shared/`), reusing the same `BeautifyOptionsPanel` the standalone Code Formatter uses, instead of a single fixed beautify config
- `samples/` folder at the repo root with one real file per supported viewer file type (`sample.log`, `.json`, `.jsonc`, `.jsonl`, `.html`, `.js`, `.jsx`, `.ts`, `.tsx`, `.css`) — usable both as drag-and-drop test fixtures for the content script's file:// auto-detection, and (via `import.meta.glob`, dev-only) to pre-fill the viewer and Code Formatter with real content in `yarn dev`. The viewer's toolbar gained a dev-only file-type switcher to jump between every sample without leaving the page; none of this is included in production builds

### Changed

- `sample.log` now exercises all 10 recognized log levels (previously 5) plus a few level-less lines (stack-trace continuations, a closing banner) to verify undecorated lines render correctly
- JSONL table view's font size, row padding, and line-height now actually follow the toolbar's font-size control and read less cramped — previously several cells had hardcoded `px` font sizes that ignored the shared `fontSize` prop

### Fixed

- `jsonc` files had no syntax highlighting at all (not even plain JSON coloring) — Monaco has no built-in `jsonc` language, so `JsonViewer`'s `language: 'jsonc'` silently fell back to unhighlighted plain text. Added a small Monarch tokenizer (`src/viewer/jsoncLanguage.ts`) covering JSON plus `//`/`/* */` comments
- `CodeViewer`'s default "Beautify" pass mangled `.jsx`/`.tsx` content, since js-beautify's JS beautifier has no JSX parser (splits `<div className="x">` across lines, breaks expression braces, ...). Beautify is now disabled (with an explanatory tooltip) for those two file types

### Removed

- `.txt` as a distinct viewer/file type — its "Viewer" and "Raw" tabs rendered near-identical content, so the extra file type added complexity without adding a real feature. Removed from `FileType`, content-script auto-detection, `App.tsx` routing, and the dev sample set; a `.txt` page (or any non-JSONL `text/plain` page) is now left alone rather than intercepted. Also deleted `src/viewer/services/fileDetector.ts`, an unused dead-code duplicate of the content script's own detection logic

## [1.2.11]

### Added

- Firefox support: `yarn build:firefox` produces a Firefox-targeted build/zip (`dist-firefox/`, `release/dev-tools-extension-firefox.zip`), with `browser_specific_settings.gecko` (add-on ID + `data_collection_permissions: { required: ['none'] }`) and a `background.scripts` fallback alongside `service_worker`, satisfying AMO's MV3 submission requirements

### Changed

- Extension `description` in the manifest rewritten to be more descriptive of the full feature set (was a stale one-liner from before Diff Compare/Password/Bcrypt/CryptoJS/Code Formatter existed)
- `release/` now contains only the built zip — the loose `dist`/`dist-firefox` build output is removed right after zipping instead of being unzipped back into `release/<name>/` for inspection
- The zip for a given build target is deleted up front, before the build starts, so a build that fails partway can't leave a stale zip behind that looks current

### Fixed

- Diff Compare's whole-line log-level background highlighting (`.log-level-error`/`-warn`/etc.) was being applied to every pane regardless of language, so plain JS/TS/CSS/HTML/JSON content containing words like `error:`, `warning:`, `info:` (e.g. an object literal key) got miscolored as if it were log output. Now gated to `language === 'plaintext'` panes only, matching the standalone Log Viewer's actual use case
- Removed Monaco's rich TypeScript language service (`vs/language/typescript`) from Diff Compare and Code Formatter — it pulled in a ~7MB `ts.worker` chunk just to highlight JS syntax, which the much lighter `vs/basic-languages/javascript` tokenizer already handles, and that one file was large enough to trip Firefox AMO's addons-linter "file too large to parse" check. JS panes now fall back to indentation-based code folding instead of TS-aware folding/diagnostics, which isn't meaningful for a diff/format tool
- Firefox AMO validation errors: missing `background.scripts` fallback, missing add-on ID, oversized file (all three above)

## [1.2.10]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.10/dev-tools-extension.zip

### Added

- **VS Code Dark+** and **VS Code Light+** theme palettes, joining the other 13 in the popup's Settings panel and every viewer/tool-page theme picker

### Changed

- Default **Dark**/**Light** palettes' neutrals (`--bg`, `--bg-2`, `--bg-3`, `--fg`, `--fg-muted`, `--border`) now match Catppuccin Mocha/Latte's actual published hex values instead of hand-picked approximations
- All monospace UI (Bcrypt/CryptoJS/Password-generator textareas, every viewer/tool-page CSS file, and every Monaco editor instance — viewer, Diff Compare, Code Formatter) now reads font family from one shared source: the CSS side from `--font-mono`/`--font-sans` in `src/styles/theme.css`, the Monaco side from the new `MONACO_FONT_FAMILY` constant in `src/viewer/monacoSetup.ts`. Previously each file hardcoded its own `'JetBrains Mono', 'Fira Code', ...` stack, so fonts could silently drift out of sync between tools
- Log-level colors (used by the overview-ruler markers in `LogViewer.tsx` and Monaco's token colors in `monacoSetup.ts`) are now both derived from a single new module, `src/viewer/logLevelColors.ts`, which parses the hex values straight out of `theme.css` at build time — previously each file kept its own hand-copied color table per theme, which could drift from `theme.css` and from each other
- Popup header dropdown order: **Help** now sits before **Settings** (was Settings then Help)
- Popup's Samples menu (📋) now opens to the left of its trigger (`left-start`) instead of below it (`bottom-end`)
- Popup auto-detect textareas: single-line-preview types (date, color, cron) vs. taller-preview types are now driven by an explicit `isSingleLineDetected()` helper instead of a hardcoded per-type pixel-height table
- Date sample labels in the "?" samples menu shortened (e.g. "Slash format (US, MM/DD/YYYY)" → "MM/DD/YYYY (US)")

### Fixed

- Popup flashed the default theme palette before switching to the user's saved one, since settings load from `chrome.storage` asynchronously and `dataset.theme` isn't set until that resolves. `usePopupTheme` now reports whether settings have loaded, and `Popup.tsx` keeps the popup hidden (`opacity: 0`) until then, fading in over 250ms once the real theme is applied

## [1.2.9]

### Added

- 8 new theme palettes, joining Dracula/Solarized Light/Nord/Monokai/GitHub Light in the popup's Settings panel and every viewer/tool-page theme picker: **GitHub Dark**, **One Dark Pro**, **Tokyo Night**, **Night Owl**, **SynthWave '84**, **Ayu Dark**, **Shades of Purple**, and **Cobalt2** — each with its own literal accent/status colors (`src/styles/theme.css`) and matching Monaco editor theme (`src/viewer/monacoSetup.ts`)

### Changed

- Default **Dark** theme now uses Catppuccin Mocha's real published hex values directly instead of the shared `--brand-*` tokens, and default **Light** is now genuine **Catppuccin Latte** (also relabeled accordingly in the theme picker) — the `--brand-*` indirection layer is removed entirely, so every theme (light and dark) sets its own colors literally from its own palette

### Fixed

- Monaco editors for javascript/css/html (Code Formatter and the HTML Viewer) had no syntax highlighting — only the `vs/language/<lang>` contribution was imported, which bolts on rich features (workers, diagnostics, completions) but assumes the language id is already registered. The actual registration + Monarch tokenizer lives in `vs/basic-languages/<lang>`, which was missing, so those editors silently rendered plain unhighlighted text. Now imported alongside the rich contribution in `src/format/main.tsx` and `src/viewer/main.tsx`
- Diff Compare panes only ever rendered as `json` or `plaintext`, so any compared `.js`/`.ts`/`.css`/`.html` file (dropped, browsed, or pasted) showed as unhighlighted plain text. `src/diff/main.tsx` now registers the same javascript/css/html language contributions as Code Formatter, and `paneLanguage` in `src/diff/App.tsx` maps the compared file's extension (or, for pasted text with no real filename, a lightweight content sniff) to the matching Monaco language
- Diff Compare never applied the log-severity line highlighting (`ERROR`/`WARN`/`INFO`/...) that the standalone Log Viewer has — `applyLogDecorations` is now shared out of `src/viewer/components/LogViewer.tsx` and applied in `src/diff/components/SingleEditor.tsx` and `MonacoDiffEditor.tsx` so `.log` panes get the same whole-line severity coloring

### Changed

- **JS Beautify**, **JS/CSS Minify**, and **JS Obfuscator** are merged into a single **Code Formatter** tool (`src/format/`): language tabs (JS/CSS/HTML) drive one input/output editor pair, with a middle panel toggling between Beautify, Minify, and (JS-only) Obfuscate mode and showing the options for whichever `(language, mode)` pair is active — replacing the three separate popup entries with one. Full-page drag-and-drop (previously Obfuscator-only) now works for any language tab
- Minify now also supports **HTML** (via the new `html-minifier-terser` dependency), alongside the existing JS (`terser`) and CSS (`clean-css`) support, so all three languages get both Beautify and Minify
- Right-click context menu's separate "JS Beautify" / "JS/CSS Minify" / "JS Obfuscator" entries are likewise replaced by one "Code Formatter" entry
- Code Formatter's mode toggle now shows **Minify above Beautify**, and defaults to Minify mode on load

## [1.2.8]

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.2.8/dev-tools-extension.zip

### Added

- Settings panel header gains a **Reset defaults** button that restores the theme palette, clipboard retention, quick-password fallback config, and viewer font size to their defaults in one click

### Changed

- Popup header dropdowns (**Settings**, **Help**, **Recommended web tools**) now render through a shared `PopupMenuPanel` component: instead of a `@floating-ui/dom` dropdown anchored below their trigger button, each is a fixed panel centered in the popup viewport, with a sticky title/close header above a scrollable body

## [1.2.7]

### Added

- Popup auto-detection recognizes raw **SVG markup** (any input containing an `<svg>...</svg>` element) — renders an image thumbnail (via a `data:image/svg+xml` URI) with Copy/Minify toggle buttons and a size readout; Minify runs the markup through `svgo` (browser build) client-side and shows the size reduction. Sample added to the "?" menu (the extension's own toolbar icon) and `docs/auto-detect-samples.md`
- Data URI samples menu now covers one option per image mime type (PNG, GIF, JPEG, base64-encoded SVG) instead of just PNG, so the thumbnail preview is exercised for each format

### Changed

- `sampleInputs.ts` (the "?" samples menu data, and `RegexPreview`'s test-string prefill) is now loaded via a dynamic `import()` instead of a static one, so its ever-growing list of sample strings no longer bloats the popup's main bundle — it's only fetched once the samples menu is opened or a regex is detected

## [1.2.6]

### Changed

- Monaco is no longer bundled through the default `monaco-editor` entry, which unconditionally registers ~80 basic languages and all four rich language contributions (json/css/html/typescript) into every page regardless of what it actually uses. Every consumer now imports a shared `monaco` from the new `src/viewer/monaco.ts`, backed by the bare `edcore.main.js` core, and each entry (viewer, Diff Compare, Beautify, Minify, Obfuscator) statically imports only the rich language contribution(s) it needs, so Rollup code-splits and modulepreloads just those chunks instead of shipping one page-agnostic Monaco bundle everywhere
- `src/viewer/monacoSetup.ts`'s theme registration collapsed from ~380 lines of near-duplicate `monaco.editor.defineTheme` calls (one per palette) into a data-driven `LOG_LEVEL_THEMES` array of `{ name, base, background?, palette }` plus a shared `LOG_LEVELS` fontStyle table, consumed by a single loop — adding a theme now only requires one palette object

## [1.2.5]

### Changed

- Right-click context menu is now scoped to what you actually clicked instead of showing every entry everywhere: a focused input/textarea/contenteditable shows only "Fill / Copy random password", selected text shows only the "Open selection as ..." / "Add to Compare" entries, and any other right-click (page/link/image/etc.) shows only the standalone tool pages (Password, Bcrypt, CryptoJS, Obfuscator, Beautify, Minify)

## [1.2.4]

### Added

- Popup header gains a **Settings** (⚙) button and a **Help** (?) button, each a floating dropdown (same positioning mechanics as the existing samples menu) over a dimmed/blurred backdrop
- Settings panel: pick a **theme palette** (7 total — Default Dark, Default Light, Dracula, Solarized Light, Nord, Monokai, GitHub Light), set how long saved clipboard entries are kept before auto-expiring, set a default/fallback quick-password length + character sets, and set a default viewer font size
- Help panel: full feature list across the popup, standalone tools, and right-click context menu, plus documented `window.postMessage` integration surface (message types/payloads) for external page scripts
- The viewer, Diff Compare, and every standalone tool page can now pick from all 7 theme palettes via a dropdown (`ThemeSelect`, reused by the popup's Settings panel too) instead of a dark/light toggle button, each with its own matching Monaco editor theme
- Popup auto-detection recognizes **regex literals** (`/pattern/flags`) — shows explained flags, capturing-group count/names, and a live test-string box that highlights every match; 14 sample patterns (email, URL, IPv4, UUID, semver, etc.) added to the "?" samples menu and `docs/auto-detect-samples.md`
- Popup's one-click quick-generate password button now reuses the last-used length/character-set config from the Password Generator tool page (persisted), falling back to the Settings default if nothing's been generated yet

### Changed

- Popup itself now follows the selected theme palette instead of only ever tracking the OS light/dark preference
- Dracula, Solarized Light, Nord, Monokai, and GitHub Light each use their own authentic accent/status colors instead of the shared `--brand-*` tokens (previously every non-default palette showed the same accent blue/error red) — only Default Dark/Light are still brand-token-driven
- `RegexPreview` no longer re-echoes the `/pattern/flags` text next to its label, since that's already visible in the input box above it

## [1.2.3]

### Added

- Color preview now converts the detected input into every other common format — Hex, Hex8, RGB, HSL, OKLCH, OKLAB, HWB, HSV, LAB, LCH, CMYK, ordered by real-world usage on the modern web (widely-used CSS formats first, print-only CMYK last) — each shown as a copyable row via the shared `PreviewRow` component
- Auto-detection recognizes `cmyk(c%, m%, y%, k%)` as a color format — parsed/converted manually since it isn't a real CSS color syntax and neither browsers nor `culori` understand it
- New `hex8` sample (`#3b82f680`) added to the Color samples submenu and `docs/auto-detect-samples.md`

### Changed

- Color palette swatches redesigned: flush square strip with no gaps between steps, step number moved above/outside each swatch instead of overlaid on the color
- All color tokens consolidated into one shared `src/styles/theme.css` (imported by the viewer, every standalone tool page, and the popup), replacing several duplicated/hardcoded `:root` blocks — the single place to restyle the app going forward
- Light theme recolored around a new brand palette (`--brand-accent`/`--brand-success`/`--brand-danger`/`--brand-warning`/`--brand-indigo`/`--brand-text`); popup gains a real light theme for the first time, following `prefers-color-scheme` since it has no toggle
- Fixed several spots (JSON/JSONL/Log viewer tints, ANSI fg/bg colors, bcrypt match indicators, color-preview contrast badges) that were hardcoded to old literal colors instead of the theme tokens, so they never actually tracked the current theme

## [1.2.2] - 2026-07-15

### Added

- Popup auto-detection now recognizes six new input types, each with its own preview:
    - **Data URI** — renders the decoded asset (e.g. image thumbnail) with mime type and size
    - **URL** — parsed scheme/host/path/query/fragment breakdown, each copyable, split into "Endpoint" and "Search Params" sections
    - **Basic Auth header** — decoded `user:pass` from a `Basic ...` header
    - **Color** — any CSS color format (hex/rgb/hsl/hwb/lab/lch/oklab/oklch/named), with an OKLCH palette and contrast badges
    - **Cron expression** — human-readable description plus next 5 run times
    - **Base64** — decoded UTF-8 text
- Popup: a "?" samples menu next to the input lets you fill a sample value for any auto-detect type; types with multiple sample formats (Date, Color) open as a hover submenu
- `DatePreview` / `UrlPreview` / `BasicAuthPreview` share a new `PreviewRow` component for their copyable "label / value / Copy" rows

### Changed

- Renamed the "Timestamp" detector/preview to "Date" (`src/utils/timestamp.ts` → `src/utils/date.ts`) and taught it to fall back to a day-first `DD/MM/YYYY`-style parse whenever `Date.parse`'s US `MM/DD/YYYY` reading fails, so EU/international dates are recognized too
- JWT preview now shows only the payload section (header section removed)
- Popup auto-detection rewritten around a shared `Detector[]` array (`useDetectedInput.ts`), tried in order with cheapest/most-specific gates first, instead of a chain of if-statements
- Sample inputs for every detector centralized in `src/popup/sampleInputs.ts` and kept in sync with the new `docs/auto-detect-samples.md`

### Fixed

- Dark theme: the textarea resize-corner handle no longer shows a stray white square (themed via `::-webkit-resizer` / `::-webkit-scrollbar-corner`)
- Samples menu submenus no longer briefly show two open at once when moving the pointer from one group straight to another, and no longer visibly jump from the top-left corner to the trigger on first open

## [1.2.1] - 2026-07-15

### Added

- Right-click context menu (`Dev Tools`):
    - one entry per "Open as..." type (Log/JSON/HTML/Compare + the six standalone tools), opening the same viewer/tool tab as the popup buttons
    - `Fill / Copy random password` on any editable field — generates a password, fills the right-clicked input/textarea/contenteditable in place (dispatched via the native value setter so React/Vue-controlled fields pick it up), and copies it to the clipboard
- Popup: a quick "🎲" action next to `Gen Pass` copies a fresh 32-character password straight to the clipboard without opening the Password Generator tab
- Popup: pasted/dropped input that's JSON wrapped in a single stray outer quote or backtick (e.g. `'{"a":1}'`, `` `{"a":1}` ``) is now unwrapped and detected correctly instead of failing to parse

### Changed

- Popup internals refactored into dedicated hooks/components (`useDraftInputText`, `useDetectedInput`, `useSavedFiles`, `PopupHeader`, `PopupAutoParser`, `PopupSavedFiles`, `PopupMenus`) — no behavior change
- Password generation logic shared between the Password Generator tool and the new popup/context-menu quick-password feature via `src/utils/password.ts`
- JWT preview label now reads "JWT (header)" / "JWT (payload)" instead of just "header" / "payload"

## [1.2.0] - 2026-07-13

### Added

- Seven new standalone dev tools, opened from the popup like `Diff Compare`:
    - 🔐 `Password Generator` — configurable length (8-128) and character sets (upper/lower/digits/safe symbols), `crypto.getRandomValues`-backed, with copy-to-clipboard
    - 🔒 `CryptoJS Encrypt/Decrypt` — AES/DES/TripleDES/Rabbit/RC4 ciphers plus MD5/SHA1/SHA256/SHA512 hashes, with a Swap button and inline error banners (no `alert()`)
    - 🕵️ `JS Obfuscator` — `javascript-obfuscator` with a full options panel (control flow flattening, dead code injection, string array encoding, self-defending, etc.), Monaco editors, and full-page drag-and-drop for `.js` files; version badge in the header
    - ✨ `JS Beautify` — `js-beautify` for JS/CSS/HTML with a beautifier.io-style dual-editor layout and per-language options (indent size/char, brace style, wrap length, etc.)
    - 🗜️ `JS/CSS Minify` — `terser` (JS) + `clean-css` (CSS) dual-editor minifier with compress/mangle/level options
    - 🧂 `Bcrypt Hash/Verify` — `bcryptjs` hash generation (configurable salt cost 4-15) with copy-to-clipboard, plus password/hash verification
    - Shared header/card UI (`src/tools/shared/`) reused across all seven pages
- Popup:
    - pasted/dropped input is now also auto-detected as a [Flatted](https://github.com/WebReflection/flatted)-stringified value (after JWT and timestamp), with an inflated JSON preview, Copy, and "Open" actions
    - the input textarea is now auto-focused when the popup opens
- Thin, theme-aware scrollbars applied across the popup and every standalone/viewer page

### Fixed

- Popup: "Open as Log/JSON/HTML" no longer opens the raw input text when it was auto-detected as a JWT/timestamp/Flatted value — it now falls back to the clipboard instead, since the detected preview's own "Open" action is the intended path for that content
- JWT preview: decoding a header/payload containing non-ASCII characters (e.g. Vietnamese names) no longer garbles them — `atob`'s output is now decoded as UTF-8 via `TextDecoder` instead of being read byte-per-char

## [1.1.3] - 2026-07-10

**MinIO release:** http://192.168.2.190:9000/dev-tools/releases/1.1.3/dev-tools-extension.zip

### Added

- Diff Compare: added a `Paste` button to each side (empty placeholder and populated file meta) to load a side's content directly from the clipboard, with an inline error message if the clipboard is empty or unreadable

## [1.1.2] - 2026-07-10

### Changed

- Viewer toolbar: renaming a file now only edits the base name — the extension is shown as a fixed suffix and is always preserved

## [1.1.1] - 2026-07-09

### Changed

- Popup: the persisted input draft now expires after 10 minutes instead of being restored indefinitely
- Convert all tag `<button>` to component `<Button>`

## [1.1.0] - 2026-07-08

### Added

- Rebrand from `File Viewer` to `Dev Tools`: new extension name/icon/description, updated across the manifest, popup, README, and CI/release config
- Popup: pasted or dropped input is now auto-detected as a JWT or a timestamp and previewed live in a new Output column — JWTs show decoded header/payload (with epoch claims like `exp`/`iat` annotated with their ISO date, per-section Copy, and "Open" to view as JSON), timestamps show UTC/Local/Relative/Unix(s)/Unix(ms), each copyable
- Popup: input text is now persisted as a draft and restored when the popup is reopened
- Popup: the saved files list now shows an empty-state message instead of disappearing when there are no saved files

### Fixed

- `JsonViewer`/`LogViewer`: switching between `Viewer` and `Raw` tabs no longer resets scroll position; re-clicking the active tab now scrolls it back to top
- `useTheme`: fixed a cross-tab echo loop where a theme change received via `BroadcastChannel` was rebroadcast back out

## [1.0.15] - 2026-07-07

### Added

- Viewer toolbar: a `⇄ Compare` button in the editor controls sends the current file straight to `Diff Compare`, and a matching `Open Selection to Compare` context-menu action was added alongside the existing `Open Selection as ...` entries

## [1.0.14] - 2026-07-07

### Added

- New `Diff Compare` page, opened via a dedicated button in the popup: pick or drop two files and compare them side by side with a Monaco diff editor, with per-side file info (type chip, name, size, line count, replace/clear actions), JSON-aware `Sort Keys`/`Smart Format` options, and the usual editor controls (word wrap, minimap, font size) and theme toggle

### Changed

- Popup: add icons to the `Open as Log/JSON/HTML` and `Open Diff Compare` buttons; lay out the menu as a 2-column grid above the paste/drop input, with the "from input · auto-detect" hint overlaid at the bottom of the input instead of next to the menu

## [1.0.13] - 2026-07-07

### Changed

- Merge `LogViewer`'s `ANSI Colors` tab into `Raw`: when a log has ANSI escape codes, `Raw` now renders them as colored text via `ansi_up` instead of showing a separate, largely redundant tab

## [1.0.12] - 2026-07-06

### Added

- Auto-repair malformed JSON (e.g. from logging data) using `jsonrepair` in `JsonParser.parse`, with a notice shown when repair was applied
- `detectJsonType` now also tries `jsonrepair` before falling back to JSONL/log detection, so malformed JSON is correctly recognized as `json`/`jsonc` instead of erroring

## [1.0.11] - 2026-07-04

### Changed

- Switch clipboard history storage from `chrome.storage.session` to `chrome.storage.local` so saved files survive extension reloads/updates and browser restarts
- Add a 1-day TTL to new clipboard history entries; expired entries are pruned whenever the popup loads or a new file is saved
- Renaming a clipboard history file now clears its TTL so it's kept indefinitely

## [1.0.10] - 2026-07-04

### Added

- Add `Open as Log/JSON/HTML` from every viewer

### Changed

- Rename `LogViewer` tab `Monaco` to `Viewer`
- Rename `JsonViewer` tab `Raw` to `Viewer`; replace unused `Tree View` tab with a real `Raw` tab showing unformatted text
- Rename `HtmlViewer` tab `Source` to `Viewer`; add a real `Raw` tab showing unformatted text; remove the `Preview` tab

### Fixed

- Fix `Missing requestHandler or method: getFoldingRanges` error in `HtmlViewer`

## [1.0.9] - 2026-07-02

### Added

- Support triggering `Open as Log/JSON/HTML` from a `window.postMessage` (e.g. `VHS_FVE_OPEN_AS_JSON`) — lets page/content scripts open the viewer for selected text, same as the popup buttons

## [1.0.8] - 2026-06-29

### Changed

- Update web viewer <title> format
- Support change file name of clipboard history

## [1.0.7] - 2026-06-29

### Changed

- Support new file format `jsonc`

## [1.0.6] - 2026-06-29

### Changed

- Add `IGNORED_HOSTS`, that render their own file viewer

## [1.0.5] - 2026-06-25

### Changed

- Fix issues missing parse log level for some special ones from FreeSWITCH
- Increase the intensity of the background color

## [1.0.4] - 2026-06-25

### Changed

- Update UI of list item for `Saved files`
- Support options for `JsonViewer`: `Sort Keys` and `Smart Format`

## [1.0.3] - 2026-06-24

### Changed

- Support new file format `HTML`, with options: `Line Wrap` and `Beautify HTML`
- Update popup menu hint UI + add clear input button

## [1.0.2] - 2026-06-22

### Changed

- Fix case json stringied twice

## [1.0.1] - 2026-06-19

### Changed

- Support view content from Clipboard

## [1.0.0] - 2026-06-18

### Changed

- Initial of project with main functions
