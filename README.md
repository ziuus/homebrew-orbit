# Legacy Homebrew tap for Orbit

[Orbit](https://github.com/ziuus/orbit-tui) is the keyboard-driven terminal workspace and system dashboard. This repository (`ziuus/homebrew-orbit`, tap `ziuus/orbit`) is a **legacy tap**, not the current install route. Its formula still points to Orbit 0.11.16 (checked 26 December 2026).

## Current installation

For a new installation, use the [canonical Homebrew tap](https://github.com/ziuus/homebrew-tap) and fully qualified formula:

```bash
brew install ziuus/tap/orbit
```

The canonical formula was verified against the published v0.11.17 release asset metadata on 26 December 2026. This does not establish native Homebrew installation or upgrade compatibility.

## Existing legacy installations

An existing installation from this legacy tap does not automatically switch to the canonical tap. Do not uninstall or force-link a working Orbit installation just to switch taps. The legacy tap migration and preservation of existing settings must be verified in a disposable native Homebrew environment before recommending a migration procedure.

For current package identities and supported platforms, see the [Orbit installation documentation](https://github.com/ziuus/orbit-tui).
