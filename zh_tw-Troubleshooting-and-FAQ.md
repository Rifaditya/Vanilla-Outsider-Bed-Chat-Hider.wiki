# ❓ 疑難排解與常見問題

| 問題主題 | 快捷解決方案 |
| :--- | :--- |
| **ModVersionGuard 啟動終止** | 確認運行於 Minecraft 26.2+ 及 Java 25 環境。 |
| **按鈕重疊衝突** | 檢查是否有其他模組深度重寫了 `InBedChatScreen` 佈局。 |
| **仍可輸入文字** | 確保已點擊「隱藏聊天」，此時按鈕應顯示「顯示聊天」。 |

---

## ❓ 常見問題解答 (FAQ)

### Q1: Bed Chat Hider 可以在多人伺服器上運行嗎？
**答**：可以！Bed Chat Hider 是 100% 純客戶端模組。伺服端無需安裝，使用它絕不會被踢出或封禁。

### Q2: 這個模組需要安裝 Fabric API 嗎？
**答**：不需要。Bed Chat Hider 具有**零運行期依賴**，僅需原生 Fabric Loader 即可平穩運行。

### Q3: 為什麼遊戲彈出 ASCII 警告橫幅並拒絕啟動？
**答**：內建的 `ModVersionGuard` 旨在保護您的世界存檔。如果您嘗試在不支援的版本上運行（導致 `ChatScreen` 缺失或重構），防護守衛會安全停止遊戲以防止存檔損壞。請更新至 Minecraft 26.2+。

### Q4: 它可以與光影以及其他睡眠模組相容搭配嗎？
**答**：完全可以！Bed Chat Hider 與 Iris/Sodium 光影 100% 相容，尤其推薦配合 **Vanilla Outsider: True Sleep** 體驗電影級縮時夜空！

---

*相關頁面*: [[首頁面板|zh_tw-Home]] | [[版本相容性與生命週期|zh_tw-Version-Compatibility]] | [[與 True Sleep 的視覺協同|zh_tw-True-Sleep-Synergy]]
