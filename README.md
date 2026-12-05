# Pith

Pith is a compact Obsidian theme for reading and writing notes in English and Chinese. It uses a 900 px maximum content width, compact headings, and shared typography and spacing in Reading view and Live Preview. Both light and dark modes include styling for callouts, tables, and code blocks. On desktop, Pith also styles the tabs and file explorer.

[简体中文](README.zh-CN.md)

![Pith in light mode](images/pith-light.png)

[View the dark mode preview](images/pith-dark.png)

## Installation

### Install from the community theme browser

1. In Obsidian, open **Settings → Appearance**.
2. Next to **Themes**, click **Manage** and search for **Pith**.
3. Select Pith and click **Install and use**.

### Manual installation

1. Download `manifest.json` and `theme.css` from the Assets section of the [latest GitHub release](https://github.com/chennanwu/pith/releases/latest).
2. Create a folder named `Pith` in your vault's `.obsidian/themes/` directory. Place both files inside it.
3. Restart Obsidian and select **Pith** under **Settings → Appearance → Themes**.
4. If you previously used the standalone `notion-compact` or `obsidian-ui` CSS snippets, disable them under **Settings → Appearance → CSS snippets** when switching to Pith.

## Usage and customization

Use **Settings → Appearance → Base color scheme** to select Light, Dark, or Adapt to system. The Obsidian accent color also applies to accents such as the desktop file explorer icons.

Pith works on its own. If you use Editing Toolbar, Pith styles its fixed toolbar. Configure the toolbar's commands and icons in the plugin's settings.

Pith has no Style Settings options. To adjust note text size or maximum content width, add a CSS snippet and enable it under **Settings → Appearance → CSS snippets**. This example sets the text to 14 px and the maximum width to 960 px.

```css
.workspace-leaf-content[data-type="markdown"]
:is(.markdown-preview-view, .markdown-source-view.mod-cm6) {
  --nc-font-size: 14px;
  --nc-page-width: 960px;
}
```

## Development

`src/notes.css` styles note content and typography. `src/interface.css` styles the desktop interface. Run these commands from the repository root after editing either file.

```sh
python3 scripts/build.py
python3 scripts/build.py --check
```

On macOS, you can link the repository into a separate test vault. Replace both example paths with your local paths.

```sh
mkdir -p "/path/to/test-vault/.obsidian/themes"
ln -s "/path/to/pith" "/path/to/test-vault/.obsidian/themes/Pith"
```

Restart Obsidian after adding or changing `manifest.json`. After rebuilding `theme.css`, reload the app from the command palette to see the new styles.

## Compatibility

Pith was tested in Obsidian 1.15.1 on macOS in light and dark modes, in Reading view and Live Preview, and with community plugins disabled. Some desktop window and sidebar styles are macOS-specific. Windows, Linux, and mobile are untested.

## Releases

Run `python3 scripts/build.py --check` before releasing. Use the same version in `manifest.json` and the GitHub release tag. Attach `manifest.json` and `theme.css` to the release. The community theme listing uses `images/cover.png` as its screenshot. [Obsidian theme submission guide](https://docs.obsidian.md/themes/app-themes/submit-theme)

## Credits

Pith draws on Cupertino's desktop sidebar, Baseline's search box, and Minimal's status bar. The distributed CSS retains the original MIT notices. [Cupertino](https://github.com/svnaxis/obsidian-cupertino) · [Baseline](https://github.com/svnaxis/obsidian-baseline) · [Minimal](https://github.com/kepano/obsidian-minimal)

## License

Pith is licensed under the [MIT License](LICENSE).
