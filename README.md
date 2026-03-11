<div align="center">
  <h1>🌊 Kansō Zen — OpenCode Theme 🌊</h1>
</div>

<div align="center">
  <p>
    A dark theme for <a href="https://opencode.ai">OpenCode</a> inspired by the Kansō palette.
    <br/>
    Deep, quiet, focused.
  </p>
</div>

<div align="center">

[![OpenCode](https://img.shields.io/badge/OpenCode-%230F1419.svg?style=for-the-badge&logoColor=white)](https://opencode.ai)
[![WCAG 2.1 | AA](https://img.shields.io/badge/WCAG_2.1_%7C_AA-756891?logo=w3c&logoColor=fff&style=for-the-badge)](https://www.w3.org/TR/WCAG21/#contrast-minimum)

  <img src="https://raw.githubusercontent.com/webhooked/kanso.nvim/main/kanso.png" width="1000" />
</div>

<br/>

<div>
  <img src="screenshot.png" width="1000" />
</div>

## 📦 Installation

**Step 1** — Clone the repo:

```bash
git clone https://github.com/pentago/opencode-theme-kanso-zen.git
```

**Step 2** — Copy the theme file to your themes directory.

User-wide (available in all projects):

```bash
mkdir -p ~/.config/opencode/themes
cp opencode-theme-kanso-zen/kanso-zen.json ~/.config/opencode/themes/
```

Project-specific:

```bash
mkdir -p .opencode/themes
cp opencode-theme-kanso-zen/kanso-zen.json .opencode/themes/
```

**Step 3** — Activate the theme.

Option A: Run the `/theme` command in the OpenCode TUI and select `kanso-zen`.

Option B: Add to your `tui.json`:

```json
{
  "$schema": "https://opencode.ai/tui.json",
  "theme": "kanso-zen"
}
```

## 📋 Requirements

- Terminal with truecolor support
- Verify: `echo $COLORTERM` should output `truecolor` or `24bit`

## 💎 Credits

Palette inspired by the Kansō Zen variant from:

- [Kansō.nvim](https://github.com/webhooked/kanso.nvim) by [@webhooked](https://github.com/webhooked)
- [Kansō VS Code](https://github.com/webhooked/kanso-vscode) by [@webhooked](https://github.com/webhooked)

## 📄 License

MIT
