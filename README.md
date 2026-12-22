# MECHCAD AI — Multi-platform packaging foundation (0.3.1)

This package contains the MECHCAD AI 0.3 web prototype plus initial packaging configuration for:
- Windows/macOS desktop with Tauri 2
- Android with Capacitor 7
- Browser/PWA manifest and a minimal service worker

**Important:** this is a source-code package and build scaffold, not prebuilt `.exe`, `.dmg`, or `.apk` installers. Native installers must be built and tested on the corresponding development environments. The CAD prototype is not production engineering software.

## Requirements

- Node.js 20.19+ or 22.12+
- npm
- For Windows desktop: Windows 10/11, Rust toolchain, and Microsoft C++ Build Tools / WebView2 prerequisites for Tauri.
- For macOS desktop: macOS, Xcode Command Line Tools, and Rust toolchain.
- For Android: Android Studio, Android SDK, JDK 17, and a supported Android build environment.
- For publishing web: an HTTPS static hosting service.

## Run in browser locally

```bash
npm install
npm run dev
```

Open the URL printed by Vite (normally http://localhost:5173).

## Build web/PWA assets

```bash
npm run build
npm run preview
```

The deployable web files are written to `dist/`. Publish that folder to an HTTPS host. The PWA manifest and service worker are included; final installability should be checked with browser devtools after deployment and icons should be added before public release.

## Windows installer

On a Windows development computer:

```bash
npm install
npm run desktop:build
```

Tauri outputs installer artifacts under `src-tauri/target/release/bundle/` (exact subfolder depends on target). For a signed public release, configure a Windows code-signing certificate and test the installer on clean Windows machines.

## macOS installer

On a Mac:

```bash
npm install
npm run desktop:build
```

Tauri outputs `.app` and `.dmg` artifacts under `src-tauri/target/release/bundle/`. Public distribution should use Apple signing and notarization. Build separately for the required Intel/Apple Silicon targets.

## Android APK

On a computer with Android Studio, Android SDK and JDK 17 installed:

```bash
npm install
npm run build
npx cap add android
npm run android:sync
npm run android:open
```

Build a debug APK from Android Studio for device testing. For release distribution, configure a secure signing key and create a signed release APK or AAB. Do not publish an unsigned debug APK as the official release.

## Current prototype limitations

The included application is an early 2D vector CAD interaction prototype. It includes line, rectangle, ellipse, selection, basic property editing, layers, grid/snap toggle, undo/redo, JSON project save/open and SVG export. It does not yet include DXF/DWG/STEP, robust geometric constraints, production-grade snapping/transforms, dimensions, hatching, blocks, 3D solid modeling, BIM semantics, or validated engineering calculations. The zoom control currently changes the displayed percentage only. Do not use this preview as the sole basis for manufacturing or construction documents.

## Release checklist

Before publishing installers:
1. Install dependencies and run `npm run build` successfully.
2. Build each native target on its supported OS/toolchain.
3. Test installation, launch, file save/open/export, update behavior and uninstall.
4. Add application icons, version metadata, privacy/support pages and release notes.
5. Sign installers and publish checksums.
6. Test on clean devices before marking a release as stable.

## Automated build through GitHub Actions

The `.github/workflows/` directory includes workflows for Windows/macOS desktop bundles and an Android debug APK. To use them:

1. Create a GitHub repository and upload this project source.
2. Open the repository's **Actions** tab and enable workflows.
3. Run a workflow manually with **Run workflow**, or push a version tag such as `v0.3.2`.
4. Download the generated files from the workflow run's **Artifacts** section. The workflows currently publish build artifacts, not a signed public release.

The Android workflow creates a **debug APK for testing**, not a signed production release. The desktop bundles are also unsigned unless signing credentials are configured. Public distribution requires signing, clean-device installation tests, and release review. GitHub Actions must complete successfully before any artifact can be considered build-verified.
