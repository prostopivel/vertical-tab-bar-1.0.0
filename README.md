# Vertical Tabs Right for VS Code

Move your editor tabs from the top to the right side vertically.
![Example](images/preview-large.png)

## Features

- 📐 Vertical tabs on the right side
- 🎨 Respects VS Code theme colors
- 📏 Adjustable width (200px default, 150px on small screens)
- 🔄 Smooth animations
- 🖱️ Drag & drop support
- 🎯 Active tab indicator on the left
- 📜 Scrollable tab list

## Installation

1. Download the extension files
2. Copy to `~/.vscode/extensions/vertical-tabs-right`
3. Restart VS Code

## Manual Installation

If you want to install manually:

1. Open VS Code
2. Press `Ctrl+Shift+P`
3. Run "Extensions: Install from VSIX..."
4. Select the VSIX file

## Configuration

The extension automatically applies the vertical layout. No configuration needed.

## How it works

The extension modifies the VS Code DOM structure:
- Moves tabs container to the right
- Changes flex direction to `row-reverse`
- Sets fixed width for tab container
- Adjusts editor area width accordingly

## Compatibility

Works with VS Code 1.85.0 and above. Supports all themes and color schemes.

## Development

To modify the styles:
1. Edit `styles.css`
2. Reload VS Code to see changes

## License

MIT