# Markdown Actors Syntax Extension

This extension adds syntax highlighting for `@actors` in your Markdown files.

## Pattern

Matches: `@` followed by alphanumeric characters, hyphens, underscores, and periods.

**Important:** The `@` must be preceded by whitespace or be at the start of a line. This prevents email addresses from being highlighted.

**Examples:**
- `@thisWorks` ✓
- `@as-does-this` ✓
- `@AsDoesThis` ✓
- `@drew.todd` ✓
- `@jim.jones` ✓
- `@first.middle.last` ✓
- `@1person_also_works` ✓
- `@This Does Not` (captures `@This` only)
- `@actor's` (captures `@actor` only)
- `user@example.com` ✗ (won't highlight - no space before @)
- `Email: @support` ✓ (space before @)
- `contact@company.org` ✗ (won't highlight)

## Installation

1. Copy the `markdown-actors-extension` folder to your VS Codium extensions directory:
   - **Linux**: `~/.vscode-oss/extensions/`
   - **macOS**: `~/.vscode-oss/extensions/`
   - **Windows**: `%USERPROFILE%\.vscode-oss\extensions\`

2. Restart VS Codium

3. Open any `.md` file and your `@actors` will be highlighted!

## Customization

Add styling rules to your VS Codium `settings.json` file. Open it via:
- `File` > `Preferences` > `Settings`
- Search for "settings json"
- Click "Edit in settings.json"

### Basic Teal Color

```json
"editor.tokenColorCustomizations": {
  "textMateRules": [
    {
      "scope": "entity.name.actor.markdown",
      "settings": {
        "foreground": "#00CED1"
      }
    }
  ]
}
```

### Teal + Bold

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

### Teal + Italic

```json
"editor.tokenColorCustomizations": {
  "textMateRules": [
    {
      "scope": "entity.name.actor.markdown",
      "settings": {
        "foreground": "#00CED1",
        "fontStyle": "italic"
      }
    }
  ]
}
```

### Teal + Bold + Italic

```json
"editor.tokenColorCustomizations": {
  "textMateRules": [
    {
      "scope": "entity.name.actor.markdown",
      "settings": {
        "foreground": "#00CED1",
        "fontStyle": "bold italic"
      }
    }
  ]
}
```

### Different Theme-Specific Colors

You can also set different colors for different themes:

```json
"editor.tokenColorCustomizations": {
  "[Default Dark+]": {
    "textMateRules": [
      {
        "scope": "entity.name.actor.markdown",
        "settings": {
          "foreground": "#00CED1",
          "fontStyle": "bold"
        }
      }
    ]
  },
  "[Default Light+]": {
    "textMateRules": [
      {
        "scope": "entity.name.actor.markdown",
        "settings": {
          "foreground": "#008B8B",
          "fontStyle": "bold"
        }
      }
    ]
  }
}
```

## Color Suggestions

Some nice teal/cyan variations:
- `#00CED1` - Dark Turquoise
- `#20B2AA` - Light Sea Green
- `#008B8B` - Dark Cyan
- `#48D1CC` - Medium Turquoise
- `#00FFFF` - Cyan/Aqua

## Troubleshooting

**Extension not working?**
1. Make sure the folder is in the correct extensions directory
2. Restart VS Codium completely
3. Check the Developer Tools console: `Help` > `Toggle Developer Tools`

**Want to also style the `@` symbol separately?**
Add a second rule for the punctuation:

```json
{
  "scope": "punctuation.definition.actor.markdown",
  "settings": {
    "foreground": "#00CED1"
  }
}
```

By default, both the `@` and the actor name will have the same styling. If you want them different, style both scopes separately.

## Technical Details

The extension injects a TextMate grammar into Markdown files that captures the pattern `(?<=^|\s)@[a-zA-Z0-9_.-]+` and assigns it the scope `entity.name.actor.markdown`, which you can then style however you like.

The regex uses a positive lookbehind `(?<=^|\s)` to ensure the `@` is either at the start of a line or preceded by whitespace, preventing email addresses like `user@domain.com` from being highlighted.
