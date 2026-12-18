# MeiloX 源码（已同步上游 2.0.1 + iOS 字体修正）

```
MeiloX-full-source/
├─ MeiloX/     ← 主工程（上游 main @ 83f367db，versionName 2.0.1 / versionCode 19，含字体修正）
├─ Glasmio/    ← Glasmio 源码（必须和 MeiloX 同级，固定在上游 faf80ab63e，2026-12-16）
└─ BUILD.md    ← 本文件
```

> ⚠️ Glasmio 没有跟到最新 main：MeiloX 的 `gradle/patches/*.patch` 是基于 12-16 01:55 之前的
> Glasmio 写的。Glasmio 12-16 的 `9a1ba9d9`（UIKit controls / swipe actions）改了
> `GlassControls.kt`、`GlasmioHeaderSearch.kt`，导致其中两个 patch 打不上（`git apply` 失败）。
> 所以这里把 Glasmio 固定在最后可用的 `faf80ab63e`。等上游 MeiloX 更新 patch 后再一起升 Glasmio。

> `MeiloX/settings.gradle.kts` 在 `-Pglasmio.source=true`（默认值）时依赖 `../Glasmio`。
> 两个文件夹保持同级就能编译，拆开或改名会报
> `-Pglasmio.source=true requires a Glasmio checkout beside MeiloX.`

## 环境要求

| 组件 | 本机路径 / 版本 |
|---|---|
| JDK | `C:\Program Files\Java\jdk-21.0.12`（17 以上） |
| Android SDK | `C:\Android\sdk`（`MeiloX/local.properties` 已指向） |
| Platform | `android-37.1`（compileSdk 37，AGP 会自动补装） |
| Build-Tools | `37.0.0` |
| CMake | `3.22.1` |
| NDK | `27.1.12297006`（2.0.1 起；旧的 29 已不再使用） |
| Gradle | 9.6.0（wrapper 自动下载，走腾讯镜像） |
| **Git** | 必须在 PATH 里。新版本构建脚本会用 `git` 读取版本/提交信息，缺失会直接 `Could not start 'git'` |
| **python3** | 必须在 PATH 里。Glasmio 的 SF Symbols 资源打包脚本调用 `python3`；Windows 上通常只有 `python.exe`，**把 `python.exe` 复制一份为 `python3.exe` 放在同目录即可** |

## 编译

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-21.0.12"
$env:ANDROID_HOME = "C:\Android\sdk"
$env:Path = "C:\Program Files\Git\cmd;$env:Path"   # git 必须在 PATH

cd MeiloX
.\gradlew.bat :app:assembleRelease -Pglasmio.source=true
```

产物：`app/build/outputs/apk/release/app-release-unsigned.apk`（未签名），签名：

```powershell
$bt = "C:\Android\sdk\build-tools\37.0.0"
& "$bt\zipalign.exe" -p -f 4 app-release-unsigned.apk aligned.apk
& "$bt\apksigner.bat" sign --ks 你的.jks --out MeiloX-release.apk aligned.apk
```

> 交付的 APK 用 `C:\Users\MEMZ4\.android\debug.keystore`（别名 `androiddebugkey`，密码 `android`）签名，
> 可直接覆盖安装。

## 相对上游 main 的改动

| 文件 | 改动 |
|---|---|
| `app/src/main/java/com/ljyh/mei/ui/theme/Type.kt` | SF Pro 拆 Text(opsz 17)/Display(opsz 28) 两套光学尺寸；字重轴按 SF 真实停点（含 510/590，并覆盖 100–900）；每个 role 写入 Apple 逐级字距；内置苹方 SC 作为中文回退；新增 `withIosOpticalSize()` 供改字号后重新选光学尺寸 |
| `app/src/main/java/com/ljyh/mei/ui/theme/Theme.kt` | 字距为 0 时不再全局覆盖，交回各样式自己的 Apple 字距 |
| `app/src/main/java/com/ljyh/mei/constants/PreferenceKeys.kt` | `DefaultInterfaceLetterSpacing` 0.4 → 0；字距偏好改用 `interfaceLetterSpacingV2`，清掉历史遗留值 |
| `app/src/main/java/com/ljyh/mei/ui/screen/setting/AppearanceSettings.kt` | 字距滑杆为 0 时显示 “iOS 默认” |
| `LyricScreen.kt`、`PlayerLyricsView.kt`、`AppleMusicPlayer.kt`、`ListeningStatsScreen.kt`、`ArtistScreen.kt`、`PlaylistHeader.kt`、`SourceBrowseScreen.kt` | 字号跨过 20sp 时切换到 Display 光学尺寸；播放页大封面标题用 iOS Title 2（22pt bold，Display）+ Body（17pt）；歌词/队列页小封面头部 18pt bold（Text cut）+ 15pt |
| `app/src/main/java/com/ljyh/mei/ui/component/player/MiniPlayer.kt` | 迷你播放条：歌名 15sp **SemiBold**（590，−0.23 字距，去掉原来的 `letterSpacing = 0.sp`），艺人行 13sp 次级色（onSurface 62% alpha，−0.08 字距） |
| `app/src/main/res/font/sf_pro.ttf` | 换成 Apple 官网 SF-Pro.dmg 里的 22.2d2e1 |
| `app/src/main/res/font/pingfang_sc_*.ttf` | 新增：从 `PingFang.ttc` 拆出的 SC Regular / Medium / Semibold |
| `README*.md`、`THIRD_PARTY_NOTICES` | 增加字体版权与使用免责声明 |

`typography-ios-look.patch` 是相对上游 2.0.1 (`83f367db`) 的完整 diff（不含字体二进制）。上游 2.0.1 已删除 `LiquidLyricsViews.kt`，相关改动随之消失。

## 使用限制与免责声明

本工程在 `app/src/main/res/font/` 内置了 Apple 的 **SF Pro** 和 **PingFang SC**。这两套字体是 Apple 的专有字体，**不随本项目的 GPLv3 授权**，仅限本地个人构建使用，请勿公开分发包含它们的源码包或安装包；公开发布前请删除并替换为可再分发的字体（例如 SIL OFL 的 Noto Sans SC / 思源黑体）。

本项目与 Apple 无任何隶属或授权关系；Apple、Apple Music、iOS、SF Pro、PingFang 为其商标。本工程仅供学习研究，使用产生的一切后果由使用者自行承担。
