# Changelog

All notable changes to the GPU module. Versions are independent of the app's.
From 2.3.5 the module needs Bored Manager **0.4.0**, for the `initialFrom`
field source on the Auto power cap page.

## 2.3.8

- **Declares the storage it uses.** Bored Manager 0.5.0 lets a module say in its
  manifest what it needs kept for it, and grants that rather than applying one
  fixed cap to everything. This module asks for what it already used: the same
  512 KB for its settings and for what it remembers per machine.
  It writes one history stream of its own (`gpu`) and is granted 32 MB of the
  metrics store for it.
- **Nothing else changed**, and nothing about it needs a newer app. `minAppVersion`
  is untouched: an app that has never heard of a `storage` block ignores it, so
  this release installs on 0.4.3 exactly as the previous one did. On 0.5.0 and
  later it also shows up in Settings → Data & storage with its own figures.

## Earlier releases

Notes for older versions are in the `CHANGELOG.md` inside each release archive on [GitHub Releases](https://github.com/FireStarsSoft/Bored-Manager-GPU/releases).
