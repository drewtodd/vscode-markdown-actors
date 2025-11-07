# Quick Start: Installing Your @Actor Highlighter

## Step 1: Download & Place the Extension

1. Download the `markdown-actors-extension` folder
2. Copy it to your VS Codium extensions directory:

**Linux/macOS:**
```bash
cp -r markdown-actors-extension ~/.vscode-oss/extensions/
```

**Or manually:** Place the folder at `~/.vscode-oss/extensions/markdown-actors-extension`

**Windows:**
Place at: `%USERPROFILE%\.vscode-oss\extensions\markdown-actors-extension`

## Step 2: Restart VS Codium

Completely close and reopen VS Codium.

## Step 3: Add Styling (Optional but Recommended)

1. Open VS Codium settings: `File` > `Preferences` > `Settings`
2. Search for "settings json"
3. Click "Edit in settings.json"
4. Add this styling block:

```json
"editor.tokenColorCustomizations": {
  "textMateRules": [
    {
      "scope": "entity.name.actor.markdown",
      "settings": {
        "foreground": "#00CED1",
        "fontStyle": "bold"
      }
    }
  ]
}
```

## Step 4: Test It!

Open the included `test-actors.md` file in VS Codium. All the `@actors` should now be highlighted in teal!

## Customization

Change the color by modifying the `foreground` value.
Remove `"fontStyle": "bold"` if you don't want bold.
Use `"fontStyle": "italic"` or `"fontStyle": "bold italic"` for other styles.

See the full README.md for more options!
