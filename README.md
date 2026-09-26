# ipa-build-template

Build **unsigned** iOS apps (`.ipa` = `Payload/<App>.app` zipped) on GitHub Actions macOS runners,
for sideloading with SideStore / LiveContainer / FlareStore (they re-sign on the device).

## Reusable workflow

`.github/workflows/build-unsigned-ipa.yml` (`workflow_call`). From any repo:

```yaml
name: IPA
on: { workflow_dispatch: {} }
permissions: {}
jobs:
  ipa:
    uses: Jeho974/ipa-build-template/.github/workflows/build-unsigned-ipa.yml@main
    permissions: { contents: write }
    with:
      kind: xcode          # xcode | xcodegen | swiftpm | flutter
      project_dir: .
      # project: MyApp.xcodeproj   # optional (auto-detected)
      # scheme: MyApp              # optional (defaults to project name)
      app_name: MyApp
```

| kind | What it runs |
|---|---|
| `xcode` | `xcodebuild archive` on the `.xcodeproj`/`.xcworkspace` (runs `pod install` if a Podfile exists) with `CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO` |
| `xcodegen` | `xcodegen generate` from `project.yml`, then as `xcode` |
| `swiftpm` | xtool-style SwiftPM app (`Package.swift` + `xtool.yml`): an XcodeGen spec is generated from `Sources/<Name>` + `bundleID` (no external package deps), then as `xcode` |
| `flutter` | `flutter build ios --release --no-codesign` |

Outputs: workflow artifact + GitHub release `<tag_prefix>-<UTCdate>-<sha>` with the `.ipa` and a
`sidestore-source.json` (AltStore/SideStore source format). The release asset URL can be opened
directly in SideStore; the source JSON can be added as a source.

Public repos: macOS minutes are free. Private repos: macOS minutes count 10x against the plan quota.

Limits: no push notifications / associated domains / app groups with free Apple IDs; strip those entitlements.

## Example

`examples/HelloIPA` (SwiftUI) — run the **Hello IPA (example)** workflow (kind `xcodegen` or `swiftpm`).
The same folder builds locally on Linux with xtool: `cd examples/HelloIPA && xtool dev build --ipa`.
