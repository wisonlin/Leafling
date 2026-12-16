---
layout: seo
permalink: /zh-hans/
lang: zh-Hans
og_locale: zh_CN
is_localized_home: true
title: "Leafling — 在 iPhone 上通过聊天打造你的个人 App"
seo_title: "Leafling — iPhone 免代码 AI 聊天做个人 App，连接原生相册与提醒"
h1: "在 iPhone 上用聊天做自己的个人 App，授权后直连手机原生能力"
eyebrow: "简体中文 · iPhone 与 iPad"
description: "无需编程经验，在 iPhone 和 iPad 上通过自然语言聊天创建、运行并持续改进个人小工具。授权后经由原生 Bridge 调用相册、语音、提醒事项、OCR 与面容 ID。"
schema_type: Article
date_published: 2026-12-16
date_modified: 2026-12-16
faq_items:
  - q: "不会写代码也能在 iPhone 上用 Leafling 做 App 吗？"
    a: "可以。直接用中文或英文在聊天里描述你想要的小工具，Leafling 会生成可立即预览和保存的个人 App，之后还能随时在聊天里让它加按钮、换布局或调整规则。"
  - q: "Leafling 生成的 App 和普通 AI 网页有什么区别？"
    a: "生成的个人 App 运行在 Leafling 宿主环境内，可在你明确点击并授权后，经由 iOS 原生 SDK → JSON Bridge 调用照片库、相机、语音识别、Apple 提醒事项、日历、本机 Vision OCR、步数与面容 ID，而不局限于 Safari 普通网页能力。"
  - q: "Leafling 如何收费？需要订阅吗？"
    a: "免费下载，未登录即可试玩内置示例，免费同时保存最多 3 个自建或导入的 App（普通聊天、草稿和修改同一个 App 不占额外名额）。可选 Leafling Pro（$1.99 一次性买断，支持 Apple 账号恢复）解锁更多保存空间，无月费订阅。AI 生成和修改需连接你自己的 ChatGPT 账号或 OpenAI API Key。"
  - q: "Leafling 生成的 App 可以直接上架 App Store 吗？"
    a: "不可以。生成的个人 App 保存在你的本机并在 Leafling 内运行，支持通过 .leafling 文件一对一分享给朋友（导入默认先以 Private Preview 样例数据打开，保障安全）。"
---

想做一个完全贴合自己习惯的 iPhone 小工具——比如按条件整理的专属照片墙、说完话确认后写入系统提醒的语音清单、不上传云端的小票 OCR 记账本，或带面容 ID 锁的私密备忘录——以前要么忍受现成软件的冗余与订阅费，要么得在电脑上写代码。

**Leafling** 让你直接在手机上用对话创建、运行并持续迭代属于自己的个人 App，并在你授权后真正用上 iPhone 原生能力。

## 为什么大家用 Leafling 做日常个人工具

- **先体验，再登录**：打开「探索（Discover）」即可免费试玩 Photo Wall、Voice Note、Leave Reminder、Step Coach 及 Native API Demos，无需先绑定 AI 账号。
- **真正连接手机原生能力（1.5.8 含 56 个原生命名空间 / 130 个公开方法）**：在用户明确点击与系统授权后，调用 iOS 相册（PhotoKit）、相机与文档扫描、本机 Vision OCR、语音转文字与朗读、Apple 提醒事项与日历（写入前逐条原生确认）、定位、步数计步器及 Face ID / Touch ID。
- **边用边改，不丢可用版本**：觉得界面不够顺手，回到原聊天或新开关联聊天继续提需求；每次保存都留有历史版本，改坏或中途停止也不会覆盖旧版。
- **本机保存 + 安全分享**：聊天记录与个人 App 保存在本机；导出 `.leafling` 文件一对一发给朋友时，对方默认以 Private Preview（样例数据）安全打开，直到主动开启真实设备权限。
- **iPad 与宽屏双栏工作台**：左侧浏览聊天或 App 列表，右侧直接运行与修改，随时收起侧栏专注全屏体验。

## 一句话就能尝试的真实灵感

1. **近期照片精选墙**（`photos.listAssets`）：授权读取最近照片，三栏网格浏览、本地点爱心收藏并一键筛选「只看收藏」。
2. **语音转系统提醒**（`speech.recognize` + `reminder.add`）：口述待办并自动整理时间，经原生弹窗确认后直接写入 Apple 提醒事项。
3. **本机小票 OCR 记账**（`camera.pickPhoto` + `ocr.recognize`）：拍照识别小票文字，手动核对金额与分类后保存在本机并汇总月度开销。
4. **面容 ID 私密笔记本**（`biometrics.authenticate` + `storage`）：每次打开需通过 Face ID 解锁，笔记仅留在自己手机里。

浏览全部 12 个可直接复制的提示词，前往 [App 灵感与提示词库]({{ '/ideas/' | relative_url }})，或查看完整的 [iOS 原生能力说明]({{ '/native-capabilities/' | relative_url }})。

## 诚实的边界说明

- 生成的个人 App 运行在 Leafling 内，不是可独立上架 App Store 的 Swift / IPA 安装包。
- AI 对话、生成与修改需要网络连接，并使用你在设置中接入的 ChatGPT 账号或 OpenAI API Key（AI 模型不在离线状态运行；Leafling Pro 不包含模型额度）。
- App Store 上架地区遵循 Apple 商店实际可用范围（详情以 [App Store 页面](https://apps.apple.com/us/app/leafling/id6762119069) 为准）。
