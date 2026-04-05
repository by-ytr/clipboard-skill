---
name: clipboard
description: Read the system clipboard (text, image, or file list) and display its contents. Works on Windows, macOS, and Linux.
allowed-tools: Bash, Read
user-invocable: true
---

# Clipboard Viewer

Read the system clipboard and display its contents. Supports text, images, and file lists.

## Steps

### 1. Detect OS

Determine the operating system to use the correct clipboard commands.

### 2. Check for text

**Windows:**
```bash
powershell -Command "[Console]::OutputEncoding = [System.Text.Encoding]::UTF8; Get-Clipboard -Format Text"
```

**macOS:**
```bash
pbpaste
```

**Linux:**
```bash
xclip -selection clipboard -o 2>/dev/null || xsel --clipboard --output 2>/dev/null
```

If text is found, display it and stop.

### 3. Check for image

**Windows:**
```bash
powershell -Command "Get-Clipboard -Format Image"
```
If image is found, save and display:
```bash
powershell -Command "Add-Type -AssemblyName System.Windows.Forms; $img = [System.Windows.Forms.Clipboard]::GetImage(); if ($img) { $img.Save([System.IO.Path]::GetTempPath() + 'claude-clipboard.png', [System.Drawing.Imaging.ImageFormat]::Png); Write-Output ([System.IO.Path]::GetTempPath() + 'claude-clipboard.png') }"
```
Then use the Read tool to view the saved PNG file.

**macOS:**
```bash
osascript -e 'try' -e 'set imgData to the clipboard as «class PNGf»' -e 'set filePath to (POSIX path of (path to temporary items folder)) & "claude-clipboard.png"' -e 'set fp to open for access filePath with write permission' -e 'write imgData to fp' -e 'close access fp' -e 'return filePath' -e 'end try'
```
Then use the Read tool to view the saved PNG file.

**Linux:**
```bash
xclip -selection clipboard -t image/png -o > /tmp/claude-clipboard.png 2>/dev/null && echo "/tmp/claude-clipboard.png"
```
Then use the Read tool to view the saved PNG file.

### 4. Check for file list

**Windows:**
```bash
powershell -Command "Get-Clipboard -Format FileDropList"
```

**macOS / Linux:**
If steps 2 and 3 found nothing, report that the clipboard is empty or contains an unsupported format.

### 5. Report

Tell the user what was found. If nothing, say the clipboard is empty.
