# Tabbed Dividers

A light, colorful theme for [Obsidian](https://obsidian.md), with a matching dark mode. Every top-level folder has its own color, and the note you are reading takes it on: tab, headings, links, tags and checkboxes. In the file explorer, everything inside a folder wears a lighter version of that color.

The idea comes from the tabbed dividers of a ring binder: the color tells you where you are.

![The five looks of Tabbed Dividers side by side: white, paper, pearl gray, folder tint and dark](images/styles.png)

![Tabbed Dividers in light mode](images/hero-light.png)

![Tabbed Dividers in dark mode](images/hero-dark.png)

## One color per folder

| | |
| --- | --- |
| ![A note in a violet folder](images/travel-light.png) | ![A note in a turquoise folder](images/cooking-light.png) |
| ![A note in a yellow folder](images/books-light.png) | ![A note in a coral folder](images/projects-light.png) |

The first letter of the folder name decides:

| Color | First letter or digit |
| --- | --- |
| Coral | A, F, K, P, W, 1, 6 |
| Yellow | B, G, M, R, X, 2, 7 |
| Turquoise | C, H, N, S, V, 3, 8 |
| Violet | D, I, L, Q, T, Y, 4, 9 |
| Blue | E, J, O, U, Z, 0, 5 |
| Slate | Names starting with `_`, and notes at the root of the vault |

A few names have a fixed color: `Reference`, `References` and `Resources` are blue, `Attachments` and `Assets` are slate. Their French equivalents work too. With two-digit prefixes from `00` to `09`, the second digit decides, so `01 Inbox` and `02 Projects` get different colors.

## Page backgrounds

White too bright? Light mode comes with four backgrounds. White is the default.

| | |
| --- | --- |
| **White**<br>![White background](images/page-white.png) | **Paper**, a warm cream<br>![Paper background](images/page-paper.png) |
| **Pearl gray**, neutral and softer<br>![Pearl gray background](images/page-pearl.png) | **Folder tint**, a very light version of the folder color<br>![Folder tint background](images/page-tint.png) |

To change it:

1. Install and enable the community plugin [Style Settings](https://community.obsidian.md/plugins/obsidian-style-settings).
2. In Obsidian, open **Settings > Style Settings > Tabbed Dividers**.
3. Choose a **Page background**.

Without the plugin, the background stays white. Dark mode does not change.

## More screenshots

![Callouts](images/callouts-light.png)

![Code blocks in dark mode](images/code-dark.png)

![Task states](images/lists-light.png)

![A base](images/base-light.png)

## Installation

1. Download `theme.css` and `manifest.json` from the [latest release](https://github.com/Haza/tabbed-dividers/releases/latest).
2. Put them in `.obsidian/themes/Tabbed Dividers/` inside your vault.
3. In Obsidian, open **Settings > Appearance** and select **Tabbed Dividers**.

## Customization

### Set the color of one note

Add the `cssclasses` property to the note:

```yaml
---
cssclasses: folder-color-coral
---
```

Available values: `folder-color-coral`, `folder-color-yellow`, `folder-color-turquoise`, `folder-color-violet`, `folder-color-blue`, `folder-color-slate`.

### Set the color of a folder

Create a CSS snippet with these two rules, then change the folder name and the color name:

```css
.nav-folder-title:is([data-path="My folder"], [data-path^="My folder/"]),
.nav-file-title[data-path*="/"]:is([data-path="My folder"], [data-path^="My folder/"]) {
  --td-bright: var(--coral-bright);
  --td-strong: var(--coral-strong);
  --td-pale: var(--coral-pale);
}
.workspace:has(.nav-file-title.is-active[data-path*="/"]:is([data-path="My folder"], [data-path^="My folder/"])) {
  --note-bright: var(--coral-bright);
  --note-strong: var(--coral-strong);
  --note-pale: var(--coral-pale);
}
```

## Good to know

- The theme finds the active note through the file explorer. When its folder is collapsed, or when it is scrolled far out of view, the note goes back to slate. Turning on **Auto-reveal current file** in the file explorer avoids this, and so does the `cssclasses` property.
- Fonts are Trebuchet MS and Courier New, which ship with Windows and macOS. Other systems use their default fonts. Nothing is downloaded.
- Built and tested with Obsidian 1.16.2 on macOS. Windows was only simulated on a Mac, and mobile has not been tested on a real device.
- In dark mode, selected secondary text has low contrast.

## License

[MIT](LICENSE)
