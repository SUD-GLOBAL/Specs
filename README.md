# SUD CocoaPods Specs

[简体中文](README_zh.md)

This repository hosts versioned CocoaPods specifications for SUD iOS SDKs. CocoaPods downloads SDK binaries from the URL in each podspec.

## Integration

Add both sources to your `Podfile`, with the SUD source first:

```ruby
source 'https://github.com/SUD-GLOBAL/Specs.git'
source 'https://cdn.cocoapods.org/'

platform :ios, '15.0'

target 'YourApp' do
  use_frameworks!
  pod 'SUDGI', '3.3.0'

  # Optional advertising integration: choose the combination you need.
  # pod 'SUDM/china', '3.3.0'
  # pod 'SUDM/global', '3.3.0'

  # Optional speech recognition. Use SudASR/Base for base features only.
  # pod 'SudASR', '3.3.0'
end
```

Then run:

```bash
pod install --repo-update
```

`SUDGI`, `SUDGI-pro`, `SUDM`, and `SudASR` resolve their `SUDCoreKit` and `SUDReport` dependencies automatically. Keep the CocoaPods CDN source for third-party dependencies. `SUDM` defaults to its `global` subspec; use `SUDM/base` for the mediation runtime without advertising adapters.

For the Pro SDK, replace the `SUDGI` declaration with `pod 'SUDGI-pro', '3.3.0'`. Both editions import as `SUDGI`; choose one per app target. Pro supports arm64 devices and x86_64 simulators, and its pod excludes arm64 for simulator builds.

## Available versions

| Pod | Version |
| --- | --- |
| SUDCoreKit | 3.0.0, 3.1.0, 3.2.0, 3.3.0 |
| SUDReport | 3.0.0, 3.1.0, 3.2.0, 3.3.0 |
| SUDGI | 3.0.0, 3.1.0, 3.2.0, 3.3.0 |
| SUDGI-pro | 3.1.0, 3.2.0, 3.3.0 |
| SUDM | 3.0.0, 3.1.0, 3.2.0, 3.3.0 |
| SudASR | 3.2.0, 3.3.0 |

The initial `3.0.0` specifications mirror the metadata already published on CocoaPods trunk.

## Publishing a version

1. Build and upload the release ZIPs, then verify their actual SHA256 values.
2. Finalize each podspec with its version, ZIP URL, SHA256, framework paths, platform requirements and dependency constraints.
3. Add it as `Specs/<PodName>/<Version>/<PodName>.podspec` or `<PodName>.podspec.json`. Preserve existing version directories. Versions of dependencies follow their own releases; they do not need to share the SDK version.
4. Check metadata, then validate dependency resolution and integration in a clean host app using this source and the CocoaPods CDN. `--quick` only checks metadata; it does not download binaries or build the SDK:

   ```bash
   pod spec lint Specs/SUDGI/3.3.0/SUDGI.podspec.json --quick
   ```

5. Commit and push the new specs to `main`. Include newly required dependency versions in the same update, or publish them first in this order: `SUDCoreKit`, `SUDReport`, then `SUDGI` / `SUDGI-pro` / `SUDM` / `SudASR`.
6. Verify the published source with a clean host app before announcing the release.

CocoaPods versions are discovered from the `Specs` directories; this repository does not require a Git tag for each SDK release. Swift Package Manager releases continue to use tags in the individual SDK repositories.

The standard `3.3.0` specifications use SDK build `3.3.0.1506`; `SUDGI-pro 3.3.0` uses build `3.3.0.1506-pro`. Keep previously published version directories intact when adding later releases.

## Swift Package Manager

For Swift Package Manager integration, use the corresponding SDK repository:

- [SUDGI](https://github.com/SUD-GLOBAL/sud-gi-ios)
- [SUDGI-pro](https://github.com/SUD-GLOBAL/sud-gi-ios-pro)
- [SUDM](https://github.com/SUD-GLOBAL/sud-m-ios)
- [SUDCore](https://github.com/SUD-GLOBAL/sud-core-ios)
- [SudASR](https://github.com/SudTechnology/sud-asr-ios/tree/release/3.x)
