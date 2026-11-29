# Islands Theme

[![Version](https://badgen.net/vs-marketplace/v/congard.vsc-islands-theme)](https://marketplace.visualstudio.com/items?itemName=congard.vsc-islands-theme)

JetBrains-inspired Visual Studio Code theme.

The Islands theme is based on [zed-theme-jetbrains](https://github.com/artemevsevev/zed-theme-jetbrains.git).

> [!NOTE]
> Go support is the first priority; other languages will be added in the future.

> [!NOTE]
> In Go, a method receiver parameter emits the same token as a regular function parameter. So it's impossible to distinguish them for now.

> [!NOTE]
> In Go, `make` and `new` are rendered like other builtin functions (e.g. `append`), while GoLand colors them as function declarations. gopls emits the same semantic token (`function.defaultLibrary`) for all builtins, so they can't be distinguished without disabling semantic highlighting for Go.

![Go](images/vsc-golang.png)

Font: [Source Code Pro](https://fonts.google.com/specimen/Source+Code+Pro)
<br>Icons: [JetBrains New UI File Icon Theme Extended](https://marketplace.visualstudio.com/items?itemName=fogio.jetbrains-file-icon-theme)

> [!TIP]
> For text rendering closest to JetBrains IDEs, disable LCD subpixel antialiasing (which paints colored fringes on glyph edges) in favor of grayscale antialiasing: add `"disable-lcd-text": true` to your `argv.json` (Command Palette → "Preferences: Configure Runtime Arguments") and restart VS Code.

## Build

This project is a Visual Studio Code theme extension. It can be built and packaged into a `.vsix` installable using the VS Code CLI.

### Prerequisites

- [Node.js](https://nodejs.org/)
- [VS Code](https://code.visualstudio.com/)

### Install dependencies

```bash
npm install
```

### Package

```bash
npm run package
```

### Install locally

```bash
code --install-extension ./islands-theme-X.Y.Z.vsix
```