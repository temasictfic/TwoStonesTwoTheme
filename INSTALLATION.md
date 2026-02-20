# Installation and Development Guide

This guide explains how to test, install, and publish the **Two Stones Two** VS Code theme.

## Local Development & Testing

The fastest way to test changes is using the Extension Development Host.

1. Open the `twostonestwo` folder in VS Code.
2. Press **F5** to launch a new VS Code window with your theme loaded.
3. In the new window, press `Ctrl+Shift+P` and search for **"Preferences: Color Theme"**.
4. Select **"Two Stones Two"** to see your changes in real-time.

---

## Local Installation (.VSIX)

To install the theme permanently in your local VS Code without publishing:

1. **Install `vsce`** (if you haven't already):
   ```bash
   npm install -g @vscode/vsce
   ```
2. **Package the extension**:
   ```bash
   vsce package
   ```
3. **Install the generated `.vsix` file**:
   - Open the **Extensions** view in VS Code (`Ctrl+Shift+X`).
   - Click the `...` (More Actions) menu.
   - Select **Install from VSIX...**.
   - Select the `.vsix` file created in step 2.

---

## Publishing to the Marketplace

### 1. Setup Accounts
- **Create a Publisher Account**:
  - Go to the [Visual Studio Marketplace Management Portal](https://marketplace.visualstudio.com/manage).
  - Sign in with a Microsoft account.
  - Create a publisher and choose a **Publisher ID**.
- **Create a Personal Access Token (PAT)**:
  - Go to [Azure DevOps](https://dev.azure.com).
  - Navigate to **User settings** (profile icon) > **Personal access tokens**.
  - Create a **New Token**.
  - **Organization**: Select "All accessible organizations".
  - **Scopes**: Choose "Custom defined" and find **Marketplace** > **Manage**.
  - **Important**: Copy and save this token immediately; you won't see it again.

### 2. Configure `package.json`
Update the following fields in your `package.json`:
- Replace `"YOUR-PUBLISHER-ID"` with your actual ID.
- Update or remove the `repository` URL.
- (Optional) Add an `"icon": "icon.png"` (128x128px square).

### 3. Publish
Run these commands from the project root:
```bash
vsce login YOUR-PUBLISHER-ID
vsce package
vsce publish
```

> **Note:** Before publishing, ensure you have a screenshot at `images/screenshot.png` as referenced in your `README.md`, or update the README accordingly.
