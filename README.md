# skyrim-srd (Sound Record Distributor)

Fork of **Sound Record Distributor (v1.5.3)** — an SKSE64 plugin built on [CommonLibSSE-NG](https://github.com/CharmedBaryon/CommonLibSSE-NG) for unified Skyrim SE / AE / VR deployment.

## Fork Highlights

- **USVFS B-tree path corruption fix**: Fixes path handling in `ScanConfigDirectory` under Mod Organizer 2 / USVFS.
- **Mod-load check fix**: Fixes `IsModLoaded` always returning `true` (`#9`).
- **Modernized vcpkg & CI build**: Updated vcpkg baseline with pinned `fmt@10.2.1` and `spdlog@1.12.0` overrides, `pkgconfiglite` pre-install, disabled `commonlibsse-ng` tests feature, and updated GitHub Actions (Node.js 24 + filesystem binary caching).

## Building

### GitHub Actions (Recommended)
Push or trigger the workflow under `.github/workflows/` to produce a Release DLL artifact automatically.

### Local Windows Build (MSVC + CMake + vcpkg)
Ensure `VCPKG_ROOT` is set, then run:

```bat
"Build Release.bat"
```

Or configure directly via CMake presets (`CMakePresets.json`):

```bash
cmake --preset release
cmake --build --preset release
```

## Development Note

Updates, bug fixes, and CI maintenance in this fork were developed with AI assistance and verified via automated builds and live gameplay testing.

## License

Released under the [MIT License](LICENSE).
