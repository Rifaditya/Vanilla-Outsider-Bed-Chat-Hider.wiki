# 🛌 Vanilla Outsider: 睡眠聊天框隐藏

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

> 📌 **仓库源码声明**：本 Wiki 中的技术文档反映了**代码仓库的当前源码状态**，可能包含先于 CurseForge 与 Modrinth 公开发布版本的最新未发布提交或开发中功能。

---

## 🧭 首页面板

欢迎查阅官方技术文档。本项目遵循 **Vanilla Outsider (VO)** 原版外延设计哲学，为 Minecraft 提供纯客户端的睡眠聊天框隐藏与显示切换功能。

---

## 🌟 首页面板 - Feature Matrix

| 核心特性 | 功能描述 | 文档链接 |
| :--- | :--- | :--- |
| **🎛️ 睡眠界面布局与坐标计算** | 界面数学坐标 ($W/2 - 100$, $98\text{px}$, $4\text{px}$ 间隙) | [[睡眠界面布局与坐标计算\|zh_cn-Bed-Screen-UI-and-Layout]] |
| **🛡️ 聊天可见性与输入拦截** | 四点输入拦截与门控机制 | [[聊天可见性与输入拦截\|zh_cn-Chat-Visibility-and-Input-Blocking]] |
| **🌌 与 True Sleep 的视觉协同** | 电影级沉浸睡眠与天体视野 | [[与 True Sleep 的视觉协同\|zh_cn-True-Sleep-Synergy]] |
| **🧠 会话状态与内存持久化** | 内存级会话开关状态持久化 | [[会话状态与内存持久化\|zh_cn-Session-State-Persistence]] |
| **⚡ 零依赖架构设计** | 独立运行 (无需 Fabric API) | [[零依赖架构设计\|zh_cn-Zero-Dependency-Design]] |
| **🛡️ 版本兼容性与生命周期** | ModVersionGuard 与 Knot 类加载安全 | [[版本兼容性与生命周期\|zh_cn-Version-Compatibility]] |
| **🚀 性能开销与渲染优化** | 零 Tick 开销与 GPU 渲染节约 | [[性能开销与渲染优化\|zh_cn-Performance-and-Rendering]] |

---

## 🎥 演示视频
* [YouTube 演示视频](https://youtu.be/jk0l7DBCTGM)

---

## 📚 目录导航

* [[版本兼容性与生命周期|zh_cn-Version-Compatibility]]
* [[睡眠界面布局与坐标计算|zh_cn-Bed-Screen-UI-and-Layout]]
* [[聊天可见性与输入拦截|zh_cn-Chat-Visibility-and-Input-Blocking]]
* [[与 True Sleep 的视觉协同|zh_cn-True-Sleep-Synergy]]
* [[会话状态与内存持久化|zh_cn-Session-State-Persistence]]
* [[游戏规则与范围政策|zh_cn-GameRules]]
* [[指令与范围政策|zh_cn-Commands]]
* [[进度系统与原版关联|zh_cn-Advancements]]
* [[零配置架构设计|zh_cn-Configuration]]
* [[开发者环境与编译构建|zh_cn-Developer-Setup-and-Building]]
* [[代码架构与 Mixin 注入剖析|zh_cn-Architecture-and-Mixins]]
* [[零依赖架构设计|zh_cn-Zero-Dependency-Design]]
* [[性能开销与渲染优化|zh_cn-Performance-and-Rendering]]
* [[故障排除与常见问题|zh_cn-Troubleshooting-and-FAQ]]

---

## 📜 Credits
* **Author**: **Dasik (Rifaditya)**
* **License**: [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html)
