# Laurel for Kettu

High-contrast neutral canvas with Laurel botanical accents for [Kettu](https://www.kettu.sh), ported from [samwei12/orca-laurel-theme](https://github.com/samwei12/orca-laurel-theme).

## Included

- **Light & Dark variants** (`kettuTheme: 2`, 118 color tokens per mode)
  - **Laurel Light**: crisp neutral white reading surfaces (`#ffffff`, `#f6f7f6`, `#f4f4f5`, `#f5f5f7`) with deep charcoal ink (`#111311`, `#404540`, `#595e59`), olive accents (`#4d6e32`), and persimmon links (`#b84414`)
  - **Laurel Dark**: deep neutral charcoal surfaces (`#141416`, `#0f1012`, `#1c1d20`, `#222428`, `#18191c`) with crisp ink (`#f2f4f7`, `#adb3bc`, `#8d939e`), evergreen accents (`#a0ca79`), and persimmon links (`#f98b5d`)
- **Matched syntax highlighting**: bundled TextMate code themes in `assets/laurel-light-code.json` and `assets/laurel-dark-code.json`
- **Terminal ANSI palette**: matched terminal foreground, background, cursor, selection, and 16 high-contrast ANSI colors for both modes
- **Preview image**: `assets/cover.png` (1600×1000 side-by-side preview card)

## Recommended Typography & Cross-Tool Pairing

Laurel V2 shares a unified **high-contrast neutral canvas + botanical accent** design language across Kettu (`kettu-laurel-theme`), [samwei12/orca-laurel-theme](https://github.com/samwei12/orca-laurel-theme), and offline HTML reading templates.

Recommended font settings in Kettu:

| Role | Font Family | Size |
| --- | --- | --- |
| UI | `LXGW Bright` | `15px` |
| Prose / CJK | `LXGW Bright` | `18px` |
| Code / Terminal | `Maple Mono NF CN` | `16px` |

## Install Locally

### Option 1: Via Kettu UI

1. Open Kettu and go to **Marketplace › Add › Folder or file**.
2. Select this theme folder (or a `.zip` archive of it).
3. Click **Continue to install** and switch to **Laurel**.

### Option 2: Multi-Device Git Sync (No Cloud Account Required)

On macOS machines without Marketplace cloud sign-in, clone this repository and sync directly into Kettu's local themes directory:

```bash
# First-time clone
git clone https://github.com/samwei12/kettu-laurel-theme.git ~/kettu-laurel-theme

# One-command install or update
git -C ~/kettu-laurel-theme pull --ff-only && \
  mkdir -p "$HOME/Library/Application Support/Kettu/themes/laurel/assets" && \
  cp ~/kettu-laurel-theme/theme.json "$HOME/Library/Application Support/Kettu/themes/laurel/" && \
  cp ~/kettu-laurel-theme/assets/* "$HOME/Library/Application Support/Kettu/themes/laurel/assets/"
```

After updating, switch away from **Laurel** and back (or restart Kettu) to reload the theme.

## Attribution & License

- MIT License — see [LICENSE](./LICENSE).
- Ported from [samwei12/orca-laurel-theme](https://github.com/samwei12/orca-laurel-theme) (MIT).
- Color inspiration adapted from [pengx17/logseq-laurel-theme](https://github.com/pengx17/logseq-laurel-theme) (MIT), based on [PiotrSss/logseq-clean-themes](https://github.com/PiotrSss/logseq-clean-themes) (MIT).
