# 🛡️ チャット表示と入力ブロック

| パラメータ | 技術的仕様 |
| :--- | :--- |
| **Target Screen Class** | `net.minecraft.client.gui.screens.ChatScreen` |
| **Mixin Handler** | [`ChatScreenMixin.java`](https://github.com/Rifaditya/Vanilla-Outsider-Bed-Chat-Hider/blob/main/src/main/java/net/vanillaoutsider/bedchathider/mixin/ChatScreenMixin.java) |
| **In-Memory State** | `BedChatHiderClient.hideChat` (`boolean`) |
| **Interception Targets** | `extractRenderState`, `keyPressed`, `mouseClicked`, `mouseScrolled` |
| **Focus Gatekeeper** | `bedchathider$updateChatState()` |

---

## 🔄 ステートマシンのライフサイクル

```
                 [ User Clicks 'Hide Chat' ]
                              │
                              ▼
                BedChatHiderClient.hideChat = true
                              │
                              ▼
                   this.rebuildWidgets()
                              │
         ┌────────────────────┴────────────────────┐
         ▼                                         ▼
[ EditBox Input State ]                   [ Input Interception ]
• input.visible = false                   • extractRenderState -> cancel
• input.active  = false                   • keyPressed -> super.keyPressed
• input.setFocused(false)                 • mouseClicked -> super.mouseClicked
• screen.setFocused(null)                 • mouseScrolled -> super.mouseScrolled
```

---

## 🛡️ 4点入力インターセプト機構の詳細

チャットが非表示の場合、`ChatScreenMixin` は 4 つの重要な入力経路をインターセプトし、バックグラウンドでの誤入力やリンクの誤クリックを防止します：

| インターセプトメソッド | バニラの挙動 | 非表示時の動作 | 結果 |
| :--- | :--- | :--- | :--- |
| `extractRenderState` | チャット背景、履歴テキスト、コマンド候補を描画します。 | `super.extractRenderState` を呼び出し `ci.cancel()` を実行します。 | チャットテキストと背景ボックスが完全に不可視になります。 |
| `keyPressed` | `input` に文字を入力し、コマンド補全や履歴切替を行います。 | `cir.setReturnValue(super.keyPressed(event))` を返します。 | 入力と矢印キー操作が無効化されます。`Escape` は通常通り画面を閉じます。 |
| `mouseClicked` | チャットの URL、候補、ログ選択をクリックします。 | `cir.setReturnValue(super.mouseClicked(event, doubleClick))` を返します。 | チャット選択は無効化され、GUI ボタン（`ベッドから出る`、`チャット表示`）のみ正常動作します。 |
| `mouseScrolled` | チャットログの履歴を上下にスクロールします。 | `cir.setReturnValue(super.mouseScrolled(x, y, scrollX, scrollY))` を返します。 | ログのスクロールは無効化され、画面は静止したままになります。 |

---

## 💻 ソースコードの検証と確認

```java
// Sourced from ChatScreenMixin.java
@Inject(method = "extractRenderState", at = @At("HEAD"), cancellable = true)
private void onExtractRenderState(GuiGraphicsExtractor graphics, int mouseX, int mouseY, float a, CallbackInfo ci) {
    if ((Object) this instanceof InBedChatScreen && BedChatHiderClient.hideChat) {
        super.extractRenderState(graphics, mouseX, mouseY, a);
        ci.cancel();
    }
}

@Inject(method = "keyPressed", at = @At("HEAD"), cancellable = true)
private void onKeyPressed(KeyEvent event, CallbackInfoReturnable<Boolean> cir) {
    if ((Object) this instanceof InBedChatScreen && BedChatHiderClient.hideChat) {
        cir.setReturnValue(super.keyPressed(event));
    }
}
```

---

*関連ページ*: [[ホーム|ja_jp-Home]] | [[ベッド画面UIとレイアウト|ja_jp-Bed-Screen-UI-and-Layout]] | [[アーキテクチャとMixin詳細|ja_jp-Architecture-and-Mixins]]
