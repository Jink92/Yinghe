# 影盒 / Yinghe

基于 [takagen99/Box](https://github.com/takagen99/Box) 二次开发的 Android 影音客户端。仓库同时维护 **TV 版** 和 **手机版** 两个独立应用，共用播放器与公共代码，但保留各自的 UI、Manifest 和部分业务逻辑。

> 当前版本：**1.4.0 / versionCode 42**，TV 与手机版版本号保持一致。

## 功能特性

- 点播、直播、回看一体化
- 全站搜索、快速搜索、搜索历史
- 观看历史、收藏、推送播放
- 多播放器：系统播放器、IJK、ExoPlayer 2.19.1，支持硬解/软解切换
- 多线路、多解析，自定义 UA / Referer / Cookie
- JSON 接口配置数据源，支持站点、直播源、解析规则、DoH
- Python 爬虫（Chaquopy，仅 TV 版 `python` flavor）
- 投屏 / 推送播放
- TV 版支持遥控器方向键导航和弹幕；手机版使用触屏和底部导航

## 两个版本

| 项目 | TV 版 | 手机版 |
|---|---|---|
| 应用名 | 影盒TV | 影盒 |
| 包名 | `yinghe.tv.jink` | `yinghe.mobile.jink` |
| 版本 | 1.4.0 / 42 | 1.4.0 / 42 |
| minSdk | 19（`python` flavor 为 24） | 24 |
| targetSdk | 28 | 30 |
| ABI | armeabi-v7a + arm64-v8a | arm64-v8a |
| 播放器 | 共用 `:player`（IJK + ExoPlayer 2.19.1） | 共用 `:player`（IJK + ExoPlayer 2.19.1） |
| QuickJS | `quickjs`（精简版） | `quickjs_mobile`（完整版） |
| UI | TV 遥控方向键 | 触屏 + 底部导航 |

release 包使用同一签名（YingheOSC），两个应用可以共存。debug 包使用 Android 默认调试签名，不能覆盖已安装的 release 包。

## 技术栈

- Java 8 字节码；手机版部分 UI 使用 Kotlin
- Gradle 8.5 Wrapper、Android Gradle Plugin 8.3.2、compileSdk 33
- ExoPlayer 2.19.1、IJK、DKPlayer
- OkHttp / OkGo、Room、Gson、Glide / Picasso、EventBus、Hawk
- NanoHTTPD、Cling DLNA、QuickJS、Chaquopy

## 项目结构

```text
Yinghe/
├── app/                  # TV 版主模块
├── app_mobile/           # 手机版主模块
├── player/               # 双端共用播放器（IJK + ExoPlayer 2.19.1）
├── common_java/          # 双端完全一致的 Java 代码
├── common_player_java/   # 双端完全一致的播放器代码
├── common_res/           # 双端共用资源
├── common_assets/        # 双端共用 assets（js/lib、ua.db 等）
├── quickjs/              # TV 版 QuickJS 引擎
├── quickjs_mobile/       # 手机版 QuickJS 引擎
├── pyramid/              # Python 爬虫引擎（Chaquopy）
├── TabLayout/            # 手机版 Kotlin DSL TabLayout
├── ViewPager1Delegate/   # 手机版 ViewPager1 代理
├── crash/                # 手机版崩溃捕获
├── outputs/              # 打包输出目录（gitignore）
└── .github/workflows/    # release 签名文件存放位置（未纳入版本控制）
```

`player_mobile` 已移除，双端统一使用 `:player`。新增播放器能力时只改 `player` 或 `common_player_java`，不要再引入第二套播放器模块。

## 构建环境

| 组件 | 版本 |
|---|---|
| JDK | 17 |
| Gradle | 8.5（Wrapper 自动下载） |
| AGP | 8.3.2 |
| Android SDK | platform-33 |
| Build Tools | 34.0.0 |
| Python | Python 3（仅构建 TV `python` flavor 时需要） |

首次构建前配置 `local.properties`：

```properties
sdk.dir=/path/to/AndroidSDK
```

Windows 路径需要转义，例如：

```properties
sdk.dir=D\:\\Android\\Sdk
```

## 构建变体

### TV 版（`app`）

| Variant | ABI | minSdk | 说明 |
|---|---|---|---|
| `java` | armeabi-v7a + arm64-v8a | 19 | 通用包，纯 Java 爬虫，日常默认构建 |
| `java32` | armeabi-v7a | 19 | 仅 32 位 |
| `java64` | arm64-v8a | 21 | 仅 64 位 |
| `python` | armeabi-v7a + arm64-v8a | 24 | 带 Python 爬虫引擎 |
| `python32` | armeabi-v7a | 24 | Python 仅 32 位 |
| `python64` | arm64-v8a | 24 | Python 仅 64 位 |

### 手机版（`app_mobile`）

无 flavor，默认构建 `arm64-v8a`，`minSdk 24`，`targetSdk 30`。

## 常用构建命令

```bash
# TV 版 debug
./gradlew :app:assembleJavaDebug

# TV 版 release
./gradlew :app:assembleJavaRelease

# 手机版 debug / release
./gradlew :app_mobile:assembleDebug
./gradlew :app_mobile:assembleRelease
```

双端 release 一起构建并复制到 `outputs/`：

```bash
./gradlew :app:assembleJavaRelease :app_mobile:assembleRelease
./gradlew copyApks
```

`copyApks` 没有依赖 assemble 任务，建议在 release 构建完成后再单独执行。它会选择 release/debug 中修改时间最新的 APK，并保留最近 2 个时间戳快照。

输出文件：

| 文件 | 说明 |
|---|---|
| `outputs/Yinghe_TV_latest.apk` | TV 版最新包 |
| `outputs/Yinghe_TV_Release_YYYYMMDD_HHMMSS.apk` | TV 版 release 快照 |
| `outputs/Yinghe_Mobile_latest.apk` | 手机版最新包 |
| `outputs/Yinghe_Mobile_Release_YYYYMMDD_HHMMSS.apk` | 手机版 release 快照 |

## 签名与版本

release 签名读取 `.github/workflows/Yinghe.jks`，alias 为 `yinghe`。该文件未纳入版本控制，请单独备份；签名丢失后已安装用户无法覆盖升级。

版本号需要同时修改：

- [app/build.gradle](app/build.gradle) 中的 `versionCode` / `versionName`
- [app_mobile/build.gradle](app_mobile/build.gradle) 中的 `versionCode` / `versionName`

两端应保持相同的 `versionCode` 和 `versionName`。

## 数据源配置

应用内“设置 → 配置”可填入远程 JSON 接口地址：

```json
{
  "spider": "./your.jar",
  "wallpaper": "./api/img",
  "sites": [],
  "parses": [],
  "hosts": [
    "cache.ott.ystenlive.itv.cmvideo.cn=base-v4-free-mghy.e.cdn.chinamobile.com"
  ],
  "lives": [],
  "rules": [],
  "doh": [
    { "name": "腾讯", "url": "https://doh.pub/dns-query" },
    { "name": "阿里", "url": "https://dns.alidns.com/dns-query" }
  ]
}
```

| 字段 | 说明 |
|---|---|
| `spider` | 爬虫 jar 包路径，支持本地或远程 |
| `wallpaper` | 壁纸接口 |
| `sites` | 站点配置；`searchable` 控制搜索，`filterable` 控制首页筛选，`playerType` 指定播放器（0 系统、1 IJK、2 EXO） |
| `parses` | 解析接口（0 嗅探，1 返回直链） |
| `lives` | 直播配置（`ua` / `epg` / `logo`） |
| `rules` | 爬虫替换规则 |
| `doh` | DNS over HTTPS 服务器列表 |

## 版本更新配置

TV 版和手机版读取不同的更新地址，字段格式也不同。

TV：

```text
https://tv.jink.top/tvbox/releases/tv/version.json
```

```json
{
  "versionCode": 42,
  "versionName": "1.4.0",
  "updateMsg": "更新说明：\n1. 播放器升级并统一到 ExoPlayer 2.19.1\n2. 优化 HLS 直播/点播的容错与换源稳定性\n3. 播放进度条与拖动圆点统一为主题蓝\n4. 清理重复播放器模块，版本号统一为 1.4.0",
  "apkUrl": "https://tv.jink.top/tvbox/releases/tv/TvBox_v1.4.0.apk"
}
```

手机版：

```text
https://tv.jink.top/tvbox/releases/mobile/version.json
```

```json
{
  "versionCode": 42,
  "versionName": "1.4.0",
  "updateLog": "更新说明：\n1. 播放器升级并统一到 ExoPlayer 2.19.1\n2. 保留 ffmpeg 音频解码与音轨/字幕名称显示\n3. 优化 HLS 直播/点播的容错与换源稳定性\n4. 清理重复播放器模块，版本号统一为 1.4.0",
  "url": "https://tv.jink.top/tvbox/releases/mobile/Yinghe_mobile_v1.4.0.apk"
}
```

仓库根目录的 `version.json` 是双端更新内容的合并参考（包含 `tv` / `mobile` 两段）。实际部署时需要按上面的地址拆成两个扁平 JSON 文件，否则现有解析器读不到。

## 测试与验证

当前仓库没有自动化单元测试或 UI 测试。发布前建议至少完成：

1. `:app:assembleJavaDebug` 与 `:app_mobile:assembleDebug` 构建通过
2. `:app:assembleJavaRelease` 与 `:app_mobile:assembleRelease` 构建通过
3. TV 端验证：首页、详情、点播、直播、换源、IJK/EXO 切换、收藏、历史
4. 手机版验证：首页、详情、点播、直播、播放器切换、收藏、历史
5. 用 `aapt2 dump badging` 确认两端 `versionCode` / `versionName` 一致
6. 检查 `outputs/` 中 `latest` 与对应 release 快照的 SHA-256 是否一致

## 维护说明

- 双端完全一致的 Java 代码优先放入 `common_java`
- 播放器相关公共代码放入 `common_player_java` 或 `player`
- `app` 与 `app_mobile` 仍存在部分同名但已分叉的业务代码，修改公共逻辑时要确认两端是否需要同步
- 当前没有 CI；建议至少增加双端 debug 构建检查，避免只改一端导致另一端编译失败

## 来源与致谢

基于 [takagen99/Box](https://github.com/takagen99/Box) 二次开发，使用或参考了 TVBox、DKPlayer、ExoPlayer、QuickJS、Chaquopy、Cling、OkHttp、Room 等开源项目。

## 免责声明

本项目仅供技术学习与交流使用，请勿用于任何非法用途。所有数据源均来自互联网，版权归原作者所有，使用者请遵守当地法律法规。

## 许可

请遵守仓库 [LICENSE](LICENSE) 及所依赖开源项目的许可协议。
