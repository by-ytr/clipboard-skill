# clipboard-skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that reads the system clipboard and displays its contents — text, images, or file lists.

Works on **Windows**, **macOS**, and **Linux**.

## Install

Copy `SKILL.md` into your project's `.claude/skills/` directory:

```bash
# From your project root
mkdir -p .claude/skills
curl -o .claude/skills/clipboard.md https://raw.githubusercontent.com/by-ytr/clipboard-skill/main/SKILL.md
```

Or clone and symlink:

```bash
git clone https://github.com/by-ytr/clipboard-skill.git
ln -s "$(pwd)/clipboard-skill/SKILL.md" .claude/skills/clipboard.md
```

## Usage

In Claude Code, type:

```
/clipboard
```

Claude will automatically detect your OS and read the clipboard in the correct format.

## Supported Formats

| Format | Windows | macOS | Linux |
|--------|---------|-------|-------|
| Text   | `Get-Clipboard` | `pbpaste` | `xclip` / `xsel` |
| Image  | `System.Windows.Forms` | `osascript` | `xclip -t image/png` |
| Files  | `Get-Clipboard -Format FileDropList` | — | — |

## Requirements

- **Windows**: PowerShell (built-in)
- **macOS**: No extra dependencies
- **Linux**: `xclip` or `xsel` (`sudo apt install xclip`)

## License

MIT
