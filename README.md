# Nutriusterm

A VS Code theme family with a pastel rose and sage palette.

## Themes

- **Nutriusterm Dark** - a low-glare near-black theme using `#0C0E12` for the main dark surfaces, while preserving the bottom-bar styling.
- **Nutriusterm Light** - a warm-white theme with the same palette tuned for readable light surfaces.

## Install locally

1. Open this repository in VS Code.
2. Press `F5` to open a new Extension Development Host window.
3. Open the Command Palette with `Ctrl+Shift+P`.
4. Run **Preferences: Color Theme**.
5. Select **Nutriusterm Dark** or **Nutriusterm Light**.

## Package

This project is a VSIX theme extension with no build step.

Install the official packaging tool:

```powershell
npm install --global @vscode/vsce
```

From the project root, validate and create a VSIX package:

```powershell
vsce package
```

This creates a file such as `nutriusterm-0.4.5.vsix`.

To install that package in VS Code:

1. Open the Extensions view.
2. Open the view menu (`...`) and select **Install from VSIX...**.
3. Choose the generated VSIX file.
4. Select **Preferences: Color Theme** and choose a Nutriusterm theme.

## Publish to the Visual Studio Marketplace

Publishing requires an Azure DevOps organization and a Visual Studio Marketplace publisher.

1. Create or sign in to an [Azure DevOps organization](https://dev.azure.com/).
2. Open [Visual Studio Marketplace publisher management](https://marketplace.visualstudio.com/manage).
3. Create a publisher or copy an existing publisher ID.
4. Replace `"publisher": "gokay-local"` in `package.json` with that publisher ID.
5. Create a Personal Access Token (PAT) for Azure DevOps:
   - Organization: all accessible organizations
   - Scope: **Marketplace - Manage**
6. Sign in to `vsce`:

```powershell
vsce login <publisher-id>
```

Or publish directly by supplying the PAT through a secure prompt:

```powershell
vsce publish
```

VSCE may ask for a PAT on the first publish. Do not commit the PAT or add it to repository files.

Before publishing, package and inspect the extension:

```powershell
vsce package
code --install-extension .\nutriusterm-0.4.5.vsix
```

After publishing, the extension appears under your publisher in the [Visual Studio Marketplace](https://marketplace.visualstudio.com/). Marketplace updates can take a few minutes to become visible.

## Publishing updates

Update `version` in `package.json`, then run:

```powershell
vsce publish
```

For example, to increase the patch version and publish it:

```powershell
vsce publish patch
```