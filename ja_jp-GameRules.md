# 📜 ゲームルール (GameRules)

| パラメータ | 適用方針と範囲 |
| :--- | :--- |
| **Mod Category** | **Pure Client-Side Quality-of-Life Mod** |
| **登録カスタム GameRules** | `0` (サーバーサイドのルールなし) |
| **サーバーとのやり取り** | なし (クライアントローカルの UI 変更のみ) |
| **マルチプレイ互換性** | 100% バニラおよび Mod サーバーと完全互換 |

---

## 📌 非実装方針と設計スコープ

Bed Chat Hider は意図的に**カスタム GameRules を一切登録しません**：
* 本 Mod はクライアントの画面レンダラー内（`InBedChatScreen` および `ChatScreen`）でのみ動作します。
* 睡眠に関するサーバーのゲームルール（`playersSleepingPercentage` や `doDaylightCycle` など）は 100% 変更されず、正常に機能します。
* プレイヤーはクライアントに Bed Chat Hider を導入した状態で、サーバー側のサポートや権限を必要とせず、任意のバニラまたは Mod サーバーに接続できます。

---

*関連ページ*: [[ホーム|ja_jp-Home]] | [[コマンドと設計方針|ja_jp-Commands]] | [[設定とゼロ構成設計|ja_jp-Configuration]]
