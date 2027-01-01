# OpenMusic Native (SwiftUI for iOS & iPadOS)

独立开发的原生 SwiftUI iOS / iPadOS 第三方客户端，兼容 **自托管 OpenMusic 服务端** 与公开 OpenMusic 实例，支持 iOS 18.0+ 与 iOS 26/27 Liquid Glass 视觉效果，适配 iPhone 与 120Hz ProMotion iPad 分屏布局。

## 主要特性

- **双端与高刷适配**：兼容 iOS 18.6 与 iOS 26/27（原生 Liquid Glass + iOS 18 毛玻璃回退），支持 iPad 横竖屏双栏分屏与 120Hz 流畅滚动。
- **自托管与服务器切换**：支持在设置中自由切换自托管 OpenMusic 服务端或公开实例；支持账号登录、设备签名与本地启动缓存。
- **完整房间播放与控制**：原生 `AVPlayer` 播放、AirPlay 投屏、滚动歌词、锁屏后台保活、分平台音质选择（标准 / 极高 / 无损 SQ / Hi-Res 及自动降级回退）。
- **队列与互动**：四平台搜歌、本房热榜 / 全站热度 / 网易云热歌榜、个人歌单与收藏（支持设置开关控制是否同步到音乐平台）、点赞 / 踩歌切歌、分享到聊天室、禁播管理、清空列表、打乱队列、8 种播放顺序与播放历史。
- **房间管理与聊天室**：完整复刻房间设置（管理、公告、贵宾角标、自动漫游开关与模式、点歌与踩歌权限、禁播列表）、房间听歌卡，以及支持房主/管理/贵宾角标、Emoji、表情包搜索与发图的实时聊天室。

## 构建说明

仓库内置 `.github/workflows/build-swiftui-ipa.yml`，使用 XcodeGen 生成工程并在 GitHub Actions 上打包未签名 `.ipa` 供个人侧载测试。

## 声明与开源许可

### 1. 非官方客户端与自托管定位
- 本项目为基于 SwiftUI 独立开发的第三方原生 iOS / iPadOS 客户端，**并非 OpenMusic 官方客户端**，与 OpenMusic 原作者及任何第三方音乐平台（包括但不限于网易云音乐、QQ 音乐、酷狗音乐、汽水音乐等）均无官方隶属、合作或背书关系。
- 本客户端面向 **自托管 OpenMusic 服务端** 与个人学习测试场景，默认允许用户在设置中填写自己的服务端地址。仓库内不包含任何个人账号 Cookie、Token、密钥或抓包凭据，也请使用者在 Fork 或二次分发时勿提交任何敏感凭据。

### 2. 原项目致谢、图标归属与开源协议
- 本客户端的接口协议与功能设计参考并兼容开源项目 [OpenMusic](https://github.com/qq01-hub/openmusic)（`MIT License`），原项目版权归属：`Copyright (c) 2026 小Q`。
- 本项目同样采用 **MIT License** 开源，根目录 `LICENSE` 文件中完整保留了本项目与原项目 `Copyright (c) 2026 小Q` 的版权及许可声明。
- 项目当前内置的 App 图标素材源自开源项目 [OpenMusic](https://github.com/qq01-hub/openmusic)（遵循原项目 MIT 许可）；如需完全独立分发，可在 `Resources/Assets.xcassets/AppIcon.appiconset/` 中替换为自定义图标。
- 项目所引入的第三方开源依赖（如 `Socket.IO-Client-Swift` 等）均遵循其各自的开源许可证。

### 3. 音频内容与版权免责声明
- 本客户端仅为纯前端播放器与房间交互界面，**不托管、不存储、不分发任何音频、歌词或图片资源**，所有内容均由用户自行连接的 OpenMusic 服务端或相关第三方接口实时提供。
- 本项目仅限个人学习、SwiftUI 技术交流与自托管使用，请勿用于任何商业或违规用途。
- 各音乐平台的相关商标、名称及内容版权均归其各自权利人所有。若本仓库中的任何内容、图标或链接涉嫌侵犯您的合法权益，请通过 GitHub Issue 联系，核实后将第一时间移除。
