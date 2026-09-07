# ⚡ ゼロ依存アーキテクチャ

| パラメータ | 技術的仕様 |
| :--- | :--- |
| **Runtime Dependencies** | **Zero Runtime Dependencies** (`fabricloader: >=0.16.9`, `minecraft: >=26.2-`, `java: >=25`) |
| **実行時 Fabric API** | **不要** (v1.0.2 で削除済み) |
| **JAR ファイルサイズ** | 最小限のフットプリント (~528 KB) |
| **Mod パック内 Mod 数** | 単体プラグアンドプレイ |

---

## 🎯 実行時依存関係ゼロの設計哲学

多くの QoL Mod は重いランタイムライブラリに過度に依存しがちです。Bed Chat Hider はバニラ Minecraft の GUI クラスと標準の Fabric Loader エントリポイントのみを使用して完全な機能を実現しています：
1. **バージョン競合ゼロ**：Fabric API サブモジュールのバージョンの不一致によるクラッシュが一切発生しません。
2. **インスタントロード**：クライアント初期化時に依存関係グラフの解決遅延がゼロです。
3. **あらゆる Mod パックに適合**：導入されている Mod フレームワークのバージョンに関係なく、任意のクライアントに導入できます。

---

*関連ページ*: [[ホーム|ja_jp-Home]] | [[バージョン互換性|ja_jp-Version-Compatibility]] | [[開発環境のセットアップとビルド|ja_jp-Developer-Setup-and-Building]]
