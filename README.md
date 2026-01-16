# Dark Horizon Theme

A beautiful dark VS Code theme that combines the best of Dark Horizon and Dark Modern aesthetics.

## Features

- **Eye-friendly dark background** - Deep charcoal colors (#0e0e0e) reduce eye strain during extended coding sessions
- **Vibrant accent colors** - Orange cursor (#FB8B24) and purple selections (#a42aeb) for great contrast
- **Semantic highlighting** - Enhanced code understanding with semantic color support
- **Professional appearance** - Clean, modern interface with consistent styling throughout

## Setup & Build

1. Clone this repository:

   ```bash
   git clone <repository-url>
   cd dark-horizon-theme
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Package the extension using vsce:

   ```bash
   npm install -g vsce
   vsce package
   ```

4. Install the packaged extension in VS Code:

   - Go to the Extensions view (`Ctrl+Shift+X` / `Cmd+Shift+X`)
   - Click on the three dots menu and select "Install from VSIX..."
   - Select the `.vsix` file created in step 3

5. Select the theme:

   - Use the command palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
   - Type "Preferences: Color Theme"
   - Select "Dark Horizon"

## Color Palette

| Element       | Color                |
| ------------- | -------------------- |
| Background    | #0e0e0e              |
| Activity Bar  | #080808              |
| Editor Widget | #141414              |
| Cursor        | #FB8B24 (Orange)     |
| Selection     | #a42aeb (Purple)     |
| Text          | #D5D8DA (Light Gray) |

## Requirements

- VS Code version 1.80.0 or higher

## Version

Current version: 0.0.1

## Author

Aryan

---

Enjoy coding with Dark Horizon! 🌌
