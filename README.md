# Gilt

A calm, compact Obsidian theme: floating panels, hairline edges and a single gold accent (#D7A322). Light and dark mode, desktop and mobile.

![Gilt](screenshot-full.png)

## Install

In Obsidian, open Settings → Appearance → Themes → Manage, search for **Gilt** and select **Use**.

To install by hand, copy `theme.css` and `manifest.json` into `<vault>/.obsidian/themes/Gilt/`.

## Options

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin, then open Style Settings → Gilt.

- **Accent:** colour picker (default #D7A322), plus "Follow Obsidian accent colour" to use the Appearance accent instead.
- **Layout:**
  - Joined panels: turns off the floating look.
  - Panel gap.
  - Corner radius.
  - Density: Compact or Comfortable.
- **Show on hover:** on by default.
  - Ribbon.
  - Sidebar buttons (new note, new folder, sort, collapse).
  - Note header.
  - Gold line marker beside the line under the pointer.
  - Status bar (off by default).
- **Dark mode background:** Black, Graphite, Espresso, Midnight blue, Forest, Plum, or Custom with a colour picker. Panels take a faint hint of the colour.
- **Panel contrast:** Strong (near-black background, clear edges) or Soft (background close to the panels), in light and dark mode.
- **Show and hide:**
  - Ribbon buttons.
  - Tab bar.
  - Back/forward arrows.
  - Edit/reading toggle.
  - More options button.
  - Sidebar toggles.
  - Header title.
  - Vault switcher.
  - Commander's hidden "add command" buttons (hidden by default).
  - Status bar: floating pill, docked or hidden.
- **File and folder icons:**
  - Folder icons: Gilt folders, Obsidian default arrows, or none.
  - Folder colours: Colourful (eight colours in turn), Gold or Grey.
  - Plain open folders: open folders in grey.
  - File-type icons, on or off.
  - Hide extension badges.
- **Editor:** readable line length, gold headings.
- **Mobile:** docked navigation bar, edge-to-edge sidebars.

## Compatibility

- **Fonts:** only the theme font variables are set, so fonts chosen in Appearance still apply.
- **Iconic:** any item with an Iconic icon (set by hand or by rule) keeps it and keeps its colour. The theme icon only fills items Iconic leaves empty.
- **Typify and tag colourers:** pills, tags and properties are styled only through Obsidian's variables, with no high-specificity rules, so plugin colours win.
- **Snippets:** ordinary specificity and almost no `!important`, so snippets loaded after the theme still override it. The only `!important` is the accent override, because Obsidian sets its accent inline.

## Obsidian 1.16 / 1.16.1

- **Bottom bar:** never moved with `transform` or `translate`, because 1.16 hides it with `translate`. Its width fits its buttons, so a customised set of buttons still lays out correctly.
- **Phone sidebars:** styled for 1.15.1+, where sidebars slide over a note that stays still behind a backdrop.
- **Floating toolbar and navbar:** opaque, as 1.16 recommends for Android.
- **Desktop file list:** no selector depends on the old nesting. 1.16 moved Files, Search and Tags into `ItemView`s.
- **Settings:** styling uses plain classes, so the 1.16 settings pages (community browser, per-screen title bars) inherit the colours without special-casing.

## Licence

MIT. See [LICENSE](LICENSE).
