# ⚡ 零依赖架构设计

| 参数 | 技术规格 |
| :--- | :--- |
| **Runtime Dependencies** | **Zero Runtime Dependencies** (`fabricloader: >=0.16.9`, `minecraft: >=26.2-`, `java: >=25`) |
| **运行期 Fabric API** | **不需要** (自 v1.0.2 起彻底移除) |
| **JAR 文件大小** | 极简体积 (~528 KB) |
| **整合包模组计数** | 独立即插即用 |

---

## 🎯 零运行期依赖设计哲学

许多便利性模组往往不必要地依赖庞大的运行期库套件。Bed Chat Hider 仅借助原版 Minecraft GUI 类与标准 Fabric Loader 入口点，便实现了完整功能：
1. **零版本冲突**：绝不会因 Fabric API 子模块版本不匹配而导致崩溃。
2. **瞬间加载**：客户端初始化期间无需解析依赖关系图，毫无延迟。
3. **通用整合包适配**：无论已安装何种模组框架版本，皆可直接拖入任意客户端使用。

---

*相关页面*: [[首页面板|zh_cn-Home]] | [[版本兼容性与生命周期|zh_cn-Version-Compatibility]] | [[开发者环境与编译构建|zh_cn-Developer-Setup-and-Building]]
