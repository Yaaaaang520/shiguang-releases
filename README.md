# 拾光分享版下载

在[发布页](https://github.com/Yaaaaang520/shiguang-releases/releases)选择版本，Windows x64 下载 `Shiguang-Share-Windows-x64.exe`，Android ARM64 下载 `Shiguang-Share-Android.apk`。应用使用 `.json` 和 `.bin` 执行签名更新。

拾光分享版原创代码采用 GPL-3.0-only。GitHub 自动生成的本仓库源码归档仅含分发文档。使用下表的源码链接获取应用源码。

| 安装包 | 同版源码和许可 |
| --- | --- |
| [v2.0.0](https://github.com/Yaaaaang520/shiguang-releases/releases/tag/v2.0.0) | [对应源码](https://github.com/Yaaaaang520/Shiguang/tree/v2.0.0) · [源码 ZIP](https://github.com/Yaaaaang520/Shiguang/archive/refs/tags/v2.0.0.zip) · [构建方法](https://github.com/Yaaaaang520/Shiguang/blob/v2.0.0/BUILD.md) · [GPLv3 全文](https://github.com/Yaaaaang520/Shiguang/blob/v2.0.0/LICENSE) · [第三方声明](https://github.com/Yaaaaang520/Shiguang/blob/v2.0.0/THIRD_PARTY_NOTICES.md) · [组件许可](https://github.com/Yaaaaang520/Shiguang/tree/v2.0.0/LICENSES) |
| [v1.9.8](https://github.com/Yaaaaang520/shiguang-releases/releases/tag/v1.9.8) | [对应源码](https://github.com/Yaaaaang520/Shiguang/tree/v1.9.8) · [源码 ZIP](https://github.com/Yaaaaang520/Shiguang/archive/refs/tags/v1.9.8.zip) · [构建方法](https://github.com/Yaaaaang520/Shiguang/blob/v1.9.8/BUILD.md) · [GPLv3 全文](https://github.com/Yaaaaang520/Shiguang/blob/v1.9.8/LICENSE) · [第三方声明](https://github.com/Yaaaaang520/Shiguang/blob/v1.9.8/THIRD_PARTY_NOTICES.md) · [组件许可](https://github.com/Yaaaaang520/Shiguang/tree/v1.9.8/LICENSES) |
| [v1.9.5](https://github.com/Yaaaaang520/shiguang-releases/releases/tag/v1.9.5) | [对应源码](https://github.com/Yaaaaang520/Shiguang/tree/v1.9.5) · [源码 ZIP](https://github.com/Yaaaaang520/Shiguang/archive/refs/tags/v1.9.5.zip) · [构建方法](https://github.com/Yaaaaang520/Shiguang/blob/v1.9.5/BUILD.md) · [GPLv3 全文](https://github.com/Yaaaaang520/Shiguang/blob/v1.9.5/LICENSE) · [第三方声明](https://github.com/Yaaaaang520/Shiguang/blob/v1.9.5/THIRD_PARTY_NOTICES.md) · [组件许可](https://github.com/Yaaaaang520/Shiguang/tree/v1.9.5/LICENSES) |
| [v1.8.11](https://github.com/Yaaaaang520/shiguang-releases/releases/tag/v1.8.11) | [对应源码](https://github.com/Yaaaaang520/Shiguang/tree/v1.8.11) · [源码 ZIP](https://github.com/Yaaaaang520/Shiguang/archive/refs/tags/v1.8.11.zip) · [构建方法](https://github.com/Yaaaaang520/Shiguang/blob/v1.8.11/BUILD.md) · [GPLv3 全文](https://github.com/Yaaaaang520/Shiguang/blob/v1.8.11/LICENSE) · [第三方声明](https://github.com/Yaaaaang520/Shiguang/blob/v1.8.11/THIRD_PARTY_NOTICES.md) · [组件许可](https://github.com/Yaaaaang520/Shiguang/tree/v1.8.11/LICENSES) |
| [v1.8.10](https://github.com/Yaaaaang520/shiguang-releases/releases/tag/v1.8.10) | [对应源码](https://github.com/Yaaaaang520/Shiguang/tree/v1.8.10) · [源码 ZIP](https://github.com/Yaaaaang520/Shiguang/archive/refs/tags/v1.8.10.zip) · [构建方法](https://github.com/Yaaaaang520/Shiguang/blob/v1.8.10/BUILD.md) · [GPLv3 全文](https://github.com/Yaaaaang520/Shiguang/blob/v1.8.10/LICENSE) · [第三方声明](https://github.com/Yaaaaang520/Shiguang/blob/v1.8.10/THIRD_PARTY_NOTICES.md) · [组件许可](https://github.com/Yaaaaang520/Shiguang/tree/v1.8.10/LICENSES) |

## 核对下载

Windows 安装包未使用 Authenticode 签名。Android APK 通过 v2 和 v3 签名验证。客户端使用内置公钥验证更新清单，再核对安装包及界面包的 SHA-256。可在 PowerShell 执行 `Get-FileHash -Algorithm SHA256 文件名`，与对应版本的校验值对照。

## v2.0.0

- 在日志、待办或 AI 聊天添加附件时点「从墨笺选择」，可以从墨笺导出的笔记 ZIP 中勾选正文、图片和文档，也可以选择单独导出的文件。分享版在本机解析导出文件，不需要个人版账号。
- 手机支持拍照、相册、旋转与裁剪，电脑支持拖动分屏线和新窗口预览。
- 点左上角头像打开侧栏和设置。当天待办全部完成后，日历任务图标变灰。
- AI 聊天支持 Markdown、自动记忆、按需检索和可关闭的 DeepSeek 联网搜索。使用自己的 API Key，服务方可能按量收费。
- 自建云空间默认减少空闲检查。需要及时收到跨设备提醒时，可在「设置 → 账号与备份」开启空闲时仍每分钟同步。

### 安装与升级

请安装完整更新。原分享版用户可打开「设置 → 更新日志」检查更新。建议先备份，保留原应用进行覆盖安装。Windows x64 下载 Shiguang-Share-Windows-x64.exe，Android ARM64 下载 Shiguang-Share-Android.apk。Windows 未使用 Authenticode 签名，APK 沿用原发布证书，应用内更新使用签名清单。

[同版源码](https://github.com/Yaaaaang520/Shiguang/tree/v2.0.0) · [构建步骤](https://github.com/Yaaaaang520/Shiguang/blob/v2.0.0/BUILD.md) · [GPLv3](https://github.com/Yaaaaang520/Shiguang/blob/v2.0.0/LICENSE) · [第三方许可](https://github.com/Yaaaaang520/Shiguang/blob/v2.0.0/THIRD_PARTY_NOTICES.md)

### SHA-256

```text
6790b2b3c355ab197d47682cd43b77c4aab45e388abf7463784c2e7038c00891  CloudBase-Setup.txt
2a6440796985a7078fccb07ab40e46c34198c7c033a4ea24fc1ee54055b1bcf5  sg-2a6440796985a7078fccb07ab40e46c34198c7c033a4ea24fc1ee54055b1bcf5.bin
c2133a5544169e7926bba182b10f32c69124b602d427cf6288f0f5560a4ef878  sg-android-share.json
bba72de6b585da6ae525d04e6df3285a794a6f7318cd7667ea81608733bca8df  sg-bba72de6b585da6ae525d04e6df3285a794a6f7318cd7667ea81608733bca8df.bin
c5017b6962e0c36b077b1cc7a5d096730c3413c5e92547b6db3ce135ff896cc2  sg-win-share.json
cb4803e56eee4f2695125c6b6faaaf6310665102eca5d40ec3cf7580bd3e2de4  Shiguang-Share-Android.apk
5633b5e6ca52e859ae50f35efb60a1c6b814971b1298f5a96f546ddfe6c1cf4c  Shiguang-Share-Windows-x64.exe
```

## v1.9.8

- 在「待办」切换时间范围时，未完成的过往任务会一并显示。每条上方都有「已逾期」标记，置顶的待办也能看到。
- 在待办列表、当天日程或时间轴点右侧垃圾桶，确认后移入回收站。15 天内可以从「设置 → 回收站」恢复。
- 月历新增节气、农历和公历节日。2024–2027 年按中国大陆放假安排标注「休」和「班」。点日期可查看详情。
- 实心圆列表标记放大 50%。标签和学习助手对话历史侧栏平滑收起，快速重新打开时保留输入草稿。

已安装分享版的用户可在「设置 → 更新日志」检查更新。安卓安装包沿用 1.9.5 的发布证书。

[安装包 SHA-256](https://github.com/Yaaaaang520/Shiguang/blob/v1.9.8/README.md) · [构建及验收记录](https://github.com/Yaaaaang520/Shiguang/blob/v1.9.8/BUILD.md)

## v1.9.5

- 在日志和待办里粘贴图片，打开预览后可复制图片。内置 Codex Remote 支持拖入文件、粘贴截图，Android 还可通过支持图片的输入法添加图片。
- 在「设置 → 回收站」恢复过去 15 天内删除的日志和待办。选中日志文字可加粗、高亮、调整字号或创建待办。日志和待办都支持多级列表。
- 筛选日志时可展开子标签下的记录。长按或右键点击 AI 历史对话可改名、删除。DSH Remote 和 Codex Remote 收到任务完成消息后可发出提醒。
- 在「设置 → 账号与备份」查看按登录账号备份到本机的云端附件原件。已备份的文件可离线另存。

本次包含原生组件更新。请在「设置 → 更新日志」检查更新，按提示完成应用升级。使用同一云空间的设备请一起升级，旧版可能忽略回收站和文字样式。

Android 沿用 1.8.11 的发布证书。[安装包 SHA-256](https://github.com/Yaaaaang520/Shiguang/blob/v1.9.5/README.md) · [构建及验收记录](https://github.com/Yaaaaang520/Shiguang/blob/v1.9.5/BUILD.md)

## v1.8.11

进入、新建和切换 AI 对话时，点击输入框后再开始输入。两端安装包现已随附项目许可、集中声明和 23 份组件文件。APK 沿用原发布证书。[安装包 SHA-256](https://github.com/Yaaaaang520/Shiguang/blob/v1.8.11/README.md) · [构建及验收记录](https://github.com/Yaaaaang520/Shiguang/blob/v1.8.11/BUILD.md)

## v1.8.10

[安装包 SHA-256](https://github.com/Yaaaaang520/Shiguang/blob/v1.8.10/README.md) · [许可文件](https://github.com/Yaaaaang520/Shiguang/tree/v1.8.10/LICENSES)

此版安装包早于开源仓库发布，拾光项目许可和集中声明通过上表提供。公开源码提供分享版专用构建入口，增加了许可复制和自建签名目录，正式 APK 使用发布证书。Android 的 DSH Remote 0.9.3 在 `assets/public/vendor/` 内随附了两项界面组件。

- GSAP 3.15.0 为界面提供动画运行时。保留上游 NOTICE，适用 [GSAP 标准许可](https://gsap.com/standard-license/)。
- Morphicons 1.7.0 用于图标动画，保留 MIT 声明和 © 2026 Guillermo 署名。[上游项目](https://github.com/guillermolg00/morphicons)
- Android 的 ML Kit Barcode Scanning 17.3.0 负责扫码，图像和识别结果在设备处理，SDK 可向 Google 发送性能及使用指标。[条款与隐私](https://developers.google.com/ml-kit/terms)
