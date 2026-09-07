# ❓ 故障排除与常见问题

| 问题主题 | 快捷解决方案 |
| :--- | :--- |
| **ModVersionGuard 启动终止** | 确认运行于 Minecraft 26.2+ 及 Java 25 环境。 |
| **按钮重叠冲突** | 检查是否有其他模组深度重写了 `InBedChatScreen` 布局。 |
| **仍可输入文字** | 确保已点击“隐藏聊天”，此时按钮应显示“显示聊天”。 |

---

## ❓ 常见问题解答 (FAQ)

### Q1: Bed Chat Hider 可以在多人服务器上运行吗？
**答**：可以！Bed Chat Hider 是 100% 纯客户端模组。服务端无需安装，使用它绝不会被踢出或封禁。

### Q2: 这个模组需要安装 Fabric API 吗？
**答**：不需要。Bed Chat Hider 具有**零运行期依赖**，仅需原生 Fabric Loader 即可平稳运行。

### Q3: 为什么游戏弹出 ASCII 警告横幅并拒绝启动？
**答**：内置的 `ModVersionGuard` 旨在保护您的世界存档。如果您尝试在不支持的版本上运行（导致 `ChatScreen` 缺失或重构），防护守卫会安全停止游戏以防止存档损坏。请更新至 Minecraft 26.2+。

### Q4: 它可以与光影以及其他睡眠模组兼容搭配吗？
**答**：完全可以！Bed Chat Hider 与 Iris/Sodium 光影 100% 兼容，尤其推荐配合 **Vanilla Outsider: True Sleep** 体验电影级延时夜空！

---

*相关页面*: [[首页面板|zh_cn-Home]] | [[版本兼容性与生命周期|zh_cn-Version-Compatibility]] | [[与 True Sleep 的视觉协同|zh_cn-True-Sleep-Synergy]]
