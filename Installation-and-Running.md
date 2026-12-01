# Installation &amp; Running

Fermion runs on x64 Windows, x64 Linux and arm64 macOS. You can grab a pre-built package or run it from source.

## Releases

Pre-built packages for x64 Windows, x64 Linux and arm64 macOS are on the [releases](https://github.com/watson0x90/Fermion/releases) page.

## Run from source

Clone the repository, then from the `Fermion` folder:

```
npm install
npm start
```

`npm start` builds the interface first (`npm run build`) and then launches the app.

> Frida 17's Node bindings ship **N-API prebuilds**, so a plain `npm install` fetches a binding that works inside Electron. The old `npm_config_runtime=electron` / `npm_config_target=...` environment variables are no longer needed. A recent Node.js is recommended; it is only used to drive `npm` and the build.

## Build a package

After the steps above, build a standalone package with [`@electron/packager`](https://github.com/electron/packager):

```
# Windows
npx @electron/packager . --icon ./src/images/fermion-ico.ico

# Linux
npx @electron/packager . --icon ./src/images/fermion-ico.png

# macOS (arm64)
npx @electron/packager . --platform=darwin --arch=arm64 --icon ./src/images/fermion-ico.icns
```

On Apple Silicon an unsigned app is blocked from launching, so ad-hoc sign the bundle before running it:

```
codesign --force --deep --sign - Fermion-darwin-arm64/Fermion.app
```

---

Next: **[Your First Session](Your-First-Session)** walks through attaching to a process and loading a script.
