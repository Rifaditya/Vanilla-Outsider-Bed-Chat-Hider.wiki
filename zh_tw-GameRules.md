# 📜 遊戲規則與範圍政策

| 參數 | 策略與生效範圍 |
| :--- | :--- |
| **Mod Category** | **Pure Client-Side Quality-of-Life Mod** |
| **註冊自訂 GameRules** | `0` (零伺服端規則) |
| **伺服端互動** | 無 (僅限客戶端本地 UI 修改) |
| **多人連線相容性** | 100% 完美相容原版及各類模組伺服器 |

---

## 📌 缺省策略與設計範圍

Bed Chat Hider 遵循精簡設計，**未註冊任何自訂 GameRules**：
* 該模組完全運行於客戶端的介面渲染器中（`InBedChatScreen` 和 `ChatScreen`）。
* 伺服端關於睡眠的遊戲規則（如 `playersSleepingPercentage` 或 `doDaylightCycle`）保持 100% 原樣，一切正常生效。
* 玩家在客戶端安裝 Bed Chat Hider 即可連線至任何原版或模組專用伺服器，無需任何伺服端支援或特殊權限。

---

*相關頁面*: [[首頁面板|zh_tw-Home]] | [[指令與範圍政策|zh_tw-Commands]] | [[零配置架構設計|zh_tw-Configuration]]
