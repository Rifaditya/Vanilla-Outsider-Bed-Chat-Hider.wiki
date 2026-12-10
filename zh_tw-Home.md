# 🛌 Vanilla Outsider: 睡眠聊天框隱藏

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

<div align="center">

<p align="center">
  <img src="https://img.shields.io/badge/Zero_Dependencies-Standalone-red?style=for-the-badge" alt="Zero Dependencies">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&logo=openjdk" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL%20v1.0-blue?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.2+-brightgreen?style=for-the-badge&logo=minecraft" alt="Minecraft 26.2+">
</p>

</div>

---

> 📌 **倉庫原始碼聲明**：本 Wiki 中的技術文件反映了**代碼倉庫的當前原始碼狀態**，可能包含先於 CurseForge 與 Modrinth 公開發布版本的最新未發布提交或開發中功能。

---

## 🧭 首頁面板

歡迎查閱官方技術文檔。本專案遵循 **Vanilla Outsider (VO)** 原版外延設計哲學，為 Minecraft 提供純客戶端的睡眠聊天框隱藏與顯示切換功能。

---

## 🌟 首頁面板 - Feature Matrix

| 核心特性 | 功能描述 | 文檔連結 |
| :--- | :--- | :--- |
| **🎛️ 睡眠界面佈局與座標計算** | 介面數學座標 ($W/2 - 100$, $98\text{px}$, $4\text{px}$ 間距) | [[睡眠界面佈局與座標計算\|zh_tw-Bed-Screen-UI-and-Layout]] |
| **🛡️ 聊天可見性與輸入攔截** | 四點輸入攔截與門控機制 | [[聊天可見性與輸入攔截\|zh_tw-Chat-Visibility-and-Input-Blocking]] |
| **🌌 與 True Sleep 的視覺協同** | 電影級沉浸睡眠與天體視野 | [[與 True Sleep 的視覺協同\|zh_tw-True-Sleep-Synergy]] |
| **🧠 工作階段狀態與記憶體持久化** | 記憶體級會話開關狀態持久化 | [[工作階段狀態與記憶體持久化\|zh_tw-Session-State-Persistence]] |
| **⚡ 零依賴架構設計** | 獨立運行 (無需 Fabric API) | [[零依賴架構設計\|zh_tw-Zero-Dependency-Design]] |
| **🛡️ 版本相容性與生命週期** | ModVersionGuard 與 Knot 類別載入安全 | [[版本相容性與生命週期\|zh_tw-Version-Compatibility]] |
| **🚀 效能開銷與渲染最佳化** | 零 Tick 開銷與 GPU 渲染節省 | [[效能開銷與渲染最佳化\|zh_tw-Performance-and-Rendering]] |

---

## 🎥 演示影片
* [YouTube 演示影片](https://youtu.be/jk0l7DBCTGM)

---

## 📚 目錄導覽

* [[版本相容性與生命週期|zh_tw-Version-Compatibility]]
* [[睡眠界面佈局與座標計算|zh_tw-Bed-Screen-UI-and-Layout]]
* [[聊天可見性與輸入攔截|zh_tw-Chat-Visibility-and-Input-Blocking]]
* [[與 True Sleep 的視覺協同|zh_tw-True-Sleep-Synergy]]
* [[工作階段狀態與記憶體持久化|zh_tw-Session-State-Persistence]]
* [[遊戲規則與範圍政策|zh_tw-GameRules]]
* [[指令與範圍政策|zh_tw-Commands]]
* [[進度系統與原版關聯|zh_tw-Advancements]]
* [[零配置架構設計|zh_tw-Configuration]]
* [[開發者環境與編譯建置|zh_tw-Developer-Setup-and-Building]]
* [[程式碼架構與 Mixin 注入剖析|zh_tw-Architecture-and-Mixins]]
* [[零依賴架構設計|zh_tw-Zero-Dependency-Design]]
* [[效能開銷與渲染最佳化|zh_tw-Performance-and-Rendering]]
* [[疑難排解與常見問題|zh_tw-Troubleshooting-and-FAQ]]

---

## 📜 Credits
* **Author**: **Dasik (Rifaditya)**
* **License**: [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html)
