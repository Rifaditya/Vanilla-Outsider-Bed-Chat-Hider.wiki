# ⚡ 零依賴架構設計

| 參數 | 技術規格 |
| :--- | :--- |
| **Runtime Dependencies** | **Zero Runtime Dependencies** (`fabricloader: >=0.16.9`, `minecraft: >=26.2-`, `java: >=25`) |
| **運行期 Fabric API** | **不需要** (自 v1.0.2 起徹底移除) |
| **JAR 檔案大小** | 極簡體積 (~528 KB) |
| **整合包模組計數** | 獨立即插即用 |

---

## 🎯 零運行期依賴設計哲學

許多便利性模組往往不必要地依賴龐大的運行期庫套件。Bed Chat Hider 僅借助原版 Minecraft GUI 類別與標準 Fabric Loader 入口點，便實現了完整功能：
1. **零版本衝突**：絕不會因 Fabric API 子模組版本不符合而導致崩潰。
2. **瞬間載入**：客戶端初始化期間無需解析依賴關係圖，毫無延遲。
3. **通用整合包適配**：無論已安裝何種模組架構版本，皆可直接拖入任意客戶端使用。

---

*相關頁面*: [[首頁面板|zh_tw-Home]] | [[版本相容性與生命週期|zh_tw-Version-Compatibility]] | [[開發者環境與編譯建置|zh_tw-Developer-Setup-and-Building]]
