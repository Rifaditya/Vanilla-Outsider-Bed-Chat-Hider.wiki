# ❓ トラブルシューティングとFAQ

| トピック | 解決策 |
| :--- | :--- |
| **ModVersionGuard 起動停止** | Java 25 環境の Minecraft 26.2+ で実行しているか確認してください。 |
| **ボタンの重複** | 他の Mod が `InBedChatScreen` のレイアウトを大幅に変更していないか確認してください。 |
| **チャット入力が続く場合** | 「チャット非表示」をクリックして、ボタンが「チャット表示」になっていることを確認してください。 |

---

## ❓ よくある質問 (FAQ)

### Q1: Bed Chat Hider はマルチプレイサーバーでも動作しますか？
**回答**：はい！Bed Chat Hider は 100% クライアント専用です。サーバー側に導入する必要はありません。

### Q2: この Mod には Fabric API が必要ですか？
**回答**：いいえ。Bed Chat Hider は**実行時依存関係ゼロ**であり、素の Fabric Loader だけで動作します。

### Q3: ASCII 警告バナーが表示されてゲームが起動しないのはなぜですか？
**回答**：内蔵の `ModVersionGuard` がワールドセーブを保護します。非対応バージョンで実行しようとすると、セーブ破損を防ぐため安全に起動を停止します。Minecraft 26.2+ に更新してください。

### Q4: シェーダーや他の睡眠 Mod と併用できますか？
**回答**：はい！Bed Chat Hider は Iris/Sodium シェーダーと完全互換であり、特に **Vanilla Outsider: True Sleep** との併用が強く推奨されます。

---

*関連ページ*: [[ホーム|ja_jp-Home]] | [[バージョン互換性|ja_jp-Version-Compatibility]] | [[True Sleepとの相乗効果|ja_jp-True-Sleep-Synergy]]
