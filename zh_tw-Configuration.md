# ⚙️ 零配置架構設計

| 參數 | 規範要求 |
| :--- | :--- |
| **設定檔** | `0` 個磁碟檔案 (`config/` 目錄完全保持原樣) |
| **設定 GUI** | 無需介面 (即插即用的床上原生切換按鈕) |
| **狀態持久化模型** | 記憶體級會話儲存 (`BedChatHiderClient.hideChat`) |
| **ModMenu 整合** | 在模組清單中展示元資料 (無需設定螢幕) |

---

## 📌 Zero-Configuration Architecture

Bed Chat Hider 建立在**零配置**設計哲學之上：
* 無需維護複雜的 TOML、JSON 或 YAML 設定檔。
* 遊戲前無需編輯任何檔案；只需啟動遊戲、躺在床上並點擊按鈕即可。
* 您的切換選擇將在整個遊戲會話期間保持有效。

---

*相關頁面*: [[首頁面板|zh_tw-Home]] | [[工作階段狀態與記憶體持久化|zh_tw-Session-State-Persistence]] | [[零依賴架構設計|zh_tw-Zero-Dependency-Design]]
