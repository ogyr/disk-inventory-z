# Building Disk Inventory Z

## Requirements

- macOS 13 (Ventura) or later
- Full Xcode with a macOS SDK (local build tested on Xcode 27.0)

## Build from source

```sh
# Run from the root of this checkout.
xcodebuild -project "Disk Inventory Z.xcodeproj" \
           -scheme "Disk Inventory Z" \
           -configuration Release build
```

Xcode chooses its normal DerivedData folder unless you supply one. Use
`-configuration Debug` for debugging.

## Local MCP build

Use this checkout with full Xcode. The following produces an ad hoc signed
Release app for the current Mac and runs the integration checks. Python 3.10+
is needed only for the tests.

```sh
derived="$PWD/build/DerivedData"
xcodebuild -project "Disk Inventory Z.xcodeproj" -scheme "Disk Inventory Z" \
  -configuration Release -destination "platform=macOS,arch=$(uname -m)" \
  -derivedDataPath "$derived" ONLY_ACTIVE_ARCH=YES CODE_SIGN_IDENTITY=- \
  CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM= COMPILER_INDEX_STORE_ENABLE=NO build
app="$derived/Build/Products/Release/Disk Inventory Z.app"
codesign --verify --deep --strict "$app"
python3 tests/test_mcp.py "$app/Contents/MacOS/Disk Inventory Z" -v
tests/build-model-scan.sh "$derived" "$PWD/build/model-scan"
build/model-scan "$PWD/src" --check
```

For a new install with write access to Applications, copy the verified bundle
and register its command. Keep the executable path and argument separate.
If this location already has an app, choose a distinct path or back up that
version before replacing it.

```sh
target="/Applications/Disk Inventory Z.app"
test ! -e "$target" && ditto "$app" "$target" &&
  codex mcp add disk_inventory -- "$target/Contents/MacOS/Disk Inventory Z" --mcp
codex mcp get disk_inventory
```

New Codex sessions can discover the two tools. Other MCP clients can run the
same executable and argument. To unregister, use
`codex mcp remove disk_inventory`. The app continues to work normally.
Replacing the local bundle with an upstream release can remove the MCP mode.

See the [design and verification notes](docs/disk-usage-mcp.md).

## Project layout

The Xcode target builds its sources and resources from `src/`.

| Path                 | Contents                                                        |
| -------------------- | --------------------------------------------------------------- |
| `src/Source/`        | Application Objective-C sources                                 |
| `src/Resources/`     | Images, toolbar definition, and other bundled assets            |
| `src/Vendor/`        | Third-party / derived code (OmniAppKit shims, CocoaTech helpers)|
| `src/TreeMapView/`   | The folded-in treemap rendering sources                         |
| `src/*.lproj/`       | Localized nibs and strings (en, de, es, fr)                     |
| `src/Images.xcassets`| App icon and asset catalog                                      |
| `src/Info.plist`     | App bundle configuration and entitlements                       |
| `scripts/`           | Build and maintenance scripts                                   |
| `docs/`              | Developer notes and reference material                          |

## Releases

Tagged builds (`v*`) run [`.github/workflows/release.yml`](.github/workflows/release.yml)
on macOS. The workflow signs the app with the project's Developer ID,
notarizes it through Apple's notary service, and attaches a stapled `.dmg`
to the GitHub release.

To cut a release, push a tag:

```sh
git tag v2.1.0
git push origin v2.1.0
```

## Lineage

Disk Inventory Z is a fork of
[Disk Inventory X](https://gitlab.com/tderlien/disk-inventory-x) by
Tjark Derlien. Notable structural changes from upstream:

- Removed the OmniAppKit / OmniFoundation / OmniBase dependencies (the
  original framework set is no longer maintained for current macOS / Xcode).
- Folded the standalone
  [`treemapview-framework`](https://gitlab.com/tderlien/treemapview-framework)
  sources directly into the app target — one repo, one build, no embedded
  framework.
- macOS 13+ targeting, hardened runtime, Developer ID signing, and
  notarization driven by GitHub Actions.

The parallel bulk scanner (`DIXBulkScanner`), multiple selection and
background rendering are ported from Nick Winans' fork,
[Nicell/disk-inventory-z](https://github.com/Nicell/disk-inventory-z).
