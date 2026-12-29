# SUD CocoaPods Specs

[English](README.md)

SUD iOS SDK 的公开 CocoaPods 规格仓库。CocoaPods 按各版本 podspec 指定的地址下载 SDK 二进制。

## 集成

在 `Podfile` 中添加两个源，将 SUD 源放在前面：

```ruby
source 'https://github.com/SUD-GLOBAL/Specs.git'
source 'https://cdn.cocoapods.org/'

platform :ios, '15.0'

target 'YourApp' do
  use_frameworks!
  pod 'SUDGI', '3.3.0'

  # 可选广告集成：按需选择一个组合。
  # pod 'SUDM/china', '3.3.0'
  # pod 'SUDM/global', '3.3.0'

  # 可选语音识别。仅需基础能力时改用 SudASR/Base。
  # pod 'SudASR', '3.3.0'
end
```

随后执行：

```bash
pod install --repo-update
```

`SUDGI`、`SUDGI-pro`、`SUDM` 和 `SudASR` 会自动解析其 `SUDCoreKit`、`SUDReport` 依赖。保留 CocoaPods CDN 源以获取第三方依赖。`SUDM` 默认使用 `global` 子规格；只需要不含广告适配器的聚合运行时时，可选择 `SUDM/base`。

集成 Pro 时，将 `SUDGI` 声明替换为 `pod 'SUDGI-pro', '3.3.0'`。两者导入模块名均为 `SUDGI`，每个 App target 选择一个版本。Pro 支持 arm64 真机和 x86_64 模拟器，Pod 已为模拟器排除 arm64。

## 已收录版本

| Pod | 版本 |
| --- | --- |
| SUDCoreKit | 3.0.0, 3.1.0, 3.2.0, 3.3.0 |
| SUDReport | 3.0.0, 3.1.0, 3.2.0, 3.3.0 |
| SUDGI | 3.0.0, 3.1.0, 3.2.0, 3.3.0 |
| SUDGI-pro | 3.1.0, 3.2.0, 3.3.0 |
| SUDM | 3.0.0, 3.1.0, 3.2.0, 3.3.0 |
| SudASR | 3.2.0, 3.3.0 |

初始收录的 `3.0.0` 规格与 CocoaPods trunk 已发布的元数据保持一致。

## 发布新版本

1. 构建并上传正式 ZIP，核对文件的实际 SHA256。
2. 在 podspec 中确认版本号、ZIP URL、SHA256、framework 路径、平台要求和依赖版本约束。
3. 按 `Specs/<PodName>/<Version>/<PodName>.podspec` 或 `<PodName>.podspec.json` 新增文件，保留已有版本目录。依赖模块按各自实际发布版本填写，无须与主 SDK 使用相同版本号。
4. 检查元数据，再使用本源和 CocoaPods CDN，在干净宿主中验证依赖解析和集成。`--quick` 仅检查元数据，不下载二进制或构建 SDK：

   ```bash
   pod spec lint Specs/SUDGI/3.3.0/SUDGI.podspec.json --quick
   ```

5. 提交并推送新增规格到 `main`。新依赖版本应随本次一并收录，或按 `SUDCoreKit`、`SUDReport`、`SUDGI` / `SUDGI-pro` / `SUDM` / `SudASR` 的顺序先行发布。
6. 使用干净宿主验证公开源后，再对外宣布版本可用。

CocoaPods 从 `Specs` 目录识别版本，本仓库无须为每个 SDK 版本单独打 Git 标签。Swift Package Manager 仍通过各 SDK 仓库的版本标签发布。

标准版 `3.3.0` 规格对应 SDK 构建版本 `3.3.0.1506`；`SUDGI-pro 3.3.0` 对应 `3.3.0.1506-pro`。追加后续版本时，保留所有已发布版本目录。

## Swift Package Manager

通过 Swift Package Manager 集成时，使用对应 SDK 仓库：

- [SUDGI](https://github.com/SUD-GLOBAL/sud-gi-ios)
- [SUDGI-pro](https://github.com/SUD-GLOBAL/sud-gi-ios-pro)
- [SUDM](https://github.com/SUD-GLOBAL/sud-m-ios)
- [SUDCore](https://github.com/SUD-GLOBAL/sud-core-ios)
- [SudASR](https://github.com/SudTechnology/sud-asr-ios/tree/release/3.x)
