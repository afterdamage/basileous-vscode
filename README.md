<p align="center"><img src="images/icon.png" width="128" alt="Basileous Theme"></p>

<h1 align="center">Basileous Theme for Visual Studio Code</h1>

<p align="center">An oxblood-and-blood dark theme, with a stained-cream light companion.</p>

---

Basileous comes in two variants:

- **Basileous Dark**: a stain-black base (`#150c0d`) with an oxblood selection (`#3f1820`) and a blood-red accent (`#ff4d6d`).
- **Basileous Light**: a stained-cream base (`#f8f3f3`) with a deep blood accent (`#d6234a`). Every syntax colour meets WCAG AA contrast.

## Install

### Marketplace

1. Open **Extensions** (`Ctrl+Shift+X`).
2. Search for **Basileous Theme**.
3. Click **Install**.
4. Choose the variant with `Ctrl+K Ctrl+T`.

### From a .vsix

1. Download `basileous-x.y.z.vsix` from [Releases](https://github.com/afterdamage/basileous-vscode/releases).
2. Run `code --install-extension basileous-x.y.z.vsix`.
3. Alternatively, open **Extensions**, click `…`, and choose **Install from VSIX…**.

### Follow your OS appearance

```jsonc
// settings.json
"window.autoDetectColorScheme": true,
"workbench.preferredDarkColorTheme": "Basileous Dark",
"workbench.preferredLightColorTheme": "Basileous Light"
```

## Palette

| Role       | Name     | Dark      | Light     |
| ---------- | -------- | --------- | --------- |
| Background | stain    | `#150c0d` | `#f8f3f3` |
| Foreground |          | `#eee6e8` | `#1c1415` |
| Selection  | oxblood  | `#3f1820` | `#f2d0d6` |
| Comments   | muted    | `#958a8c` | `#6f6466` |
| Keywords   | blood    | `#ff4d6d` | `#d6234a` |
| Strings    | gold     | `#ffd166` | `#946500` |
| Parameters | ember    | `#ff8a4c` | `#b84a0a` |
| Functions  | absinthe | `#a6f26b` | `#3f7d08` |
| Types      | glacier  | `#4de8e0` | `#087a75` |
| Properties | sapphire | `#6cb6ff` | `#1c66cc` |
| Operators  | rose     | `#ff6ac1` | `#c2288a` |
| Constants  | amethyst | `#b48cff` | `#7c4ddb` |

## Building

Both theme files are generated from the palette in `scripts/generate.py`. To change a colour, edit the palette in that script, then rebuild:

```sh
npm install -g @vscode/vsce
npm run package
```

## Other apps

Basileous is also available for Firefox, Ghostty, Alacritty, Neovim and Omarchy. See [basileous.com](https://basileous.com).

## License

[MIT](LICENSE) © Vasil Vasilev
