# zo — Zotero https→scheme redirect

A one-page redirector so `zotero://` links work where custom URI schemes are
stripped (Notion, most web apps).

`https://michaelsedbon.github.io/zo/?to=<url-encoded zotero:// link>` opens the
page, which immediately fires the `zotero://` scheme — the browser then asks to
open the Zotero desktop app.

Only the `zotero://` scheme is accepted (open-redirect guard).

Used by the **Copy Zotero Link** plugin's *"Copy Notion Link"* menu item
(`tools/zotero-copy-link/` in the PhD repo).

Deployed via GitHub Pages from the `main` branch root.
