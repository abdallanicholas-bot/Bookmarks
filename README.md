# Bookmarks

A lightweight, single-file bookmark manager that runs entirely in your browser. Save your favorite sites with a name and URL, then click a site's favicon to visit it. Your bookmarks are saved automatically and persist across sessions.

Features
Add bookmarks – enter a site name and URL (github.com works; https:// is added for you).
Click to visit – each bookmark shows the site's favicon; click it to open the site in a new tab.
Persistent storage – bookmarks are saved in your browser's localStorage, so they survive closing the tab or restarting your browser.
Edit & delete – hover over a tile to reveal edit (✎) and delete (✕) buttons.
Filter – quickly search your bookmarks by name or URL.
Favicon fallback – if a site has no favicon, a colored letter tile is shown instead.
Dark mode – automatically follows your system's light/dark theme.
Tab sync – changes made in one open tab appear in your other tabs.
Custom favicon – the page has its own built-in bookmark icon.
Zero dependencies – one HTML file with no build step, frameworks, or server required.
Getting Started
Download bookmarks.html.
Open it in any modern browser (Chrome, Firefox, Edge, Safari).
Start adding bookmarks!

Optionally, set the file as your browser's homepage or new-tab page for quick access.

Usage
Action	How
Add a bookmark	Fill in Site name and URL, then click Add bookmark (or press Enter).
Visit a site	Click the site's favicon.
Edit a bookmark	Hover the tile, click ✎, make changes, then click Save changes. Press Esc to cancel.
Delete a bookmark	Hover the tile, click ✕, and confirm.
Filter bookmarks	Type in the Filter bookmarks… box.
How It Works

Bookmarks are stored as JSON in localStorage under the key bookmarks.v1:

json
[
  { "id": "lx3k9a1b2c", "name": "Example", "url": "https://example.com/" }
]

Favicons are fetched from Google's public favicon service:

https://www.google.com/s2/favicons?domain=<hostname>&sz=64
Notes & Limitations
Per-browser storage – bookmarks live in the browser you saved them in. A different browser, device, or private/incognito window will start with an empty list.
Clearing site data – clearing your browser's cookies/site data for the page will erase your bookmarks.
Internet required for favicons – without a connection, tiles fall back to letter icons.
Only http and https URLs are accepted.


