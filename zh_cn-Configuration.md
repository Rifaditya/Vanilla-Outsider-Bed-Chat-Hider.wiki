# ⚙️ 零配置架构设计

| 参数 | 规范要求 |
| :--- | :--- |
| **配置文件** | `0` 个磁盘文件 (`config/` 目录完全保持原样) |
| **配置 GUI** | 无需界面 (即插即用的床上原生切换按钮) |
| **状态持久化模型** | 内存级会话存储 (`BedChatHiderClient.hideChat`) |
| **ModMenu 集成** | 在模组列表中展示元数据 (无需配置屏幕) |

---

## 📌 Zero-Configuration Architecture

Bed Chat Hider 建立在**零配置**设计哲学之上：
* 无需维护复杂的 TOML、JSON 或 YAML 配置文件。
* 游戏前无需编辑任何文件；只需启动游戏、躺在床上并点击按钮即可。
* 您的切换选择将在整个游戏会话期间保持有效。

---

*相关页面*: [[首页面板|zh_cn-Home]] | [[会话状态与内存持久化|zh_cn-Session-State-Persistence]] | [[零依赖架构设计|zh_cn-Zero-Dependency-Design]]
