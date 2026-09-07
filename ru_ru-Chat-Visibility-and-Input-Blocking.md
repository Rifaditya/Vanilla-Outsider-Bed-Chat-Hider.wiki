# 🛡️ Видимость чата и блокировка ввода

| Параметр | Технические детали |
| :--- | :--- |
| **Target Screen Class** | `net.minecraft.client.gui.screens.ChatScreen` |
| **Mixin Handler** | [`ChatScreenMixin.java`](https://github.com/Rifaditya/Vanilla-Outsider-Bed-Chat-Hider/blob/main/src/main/java/net/vanillaoutsider/bedchathider/mixin/ChatScreenMixin.java) |
| **In-Memory State** | `BedChatHiderClient.hideChat` (`boolean`) |
| **Interception Targets** | `extractRenderState`, `keyPressed`, `mouseClicked`, `mouseScrolled` |
| **Focus Gatekeeper** | `bedchathider$updateChatState()` |

---

## 🔄 Жизненный цикл машины состояний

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

## 🛡️ Разбор 4-точечного перехвата ввода

Когда чат скрыт, `ChatScreenMixin` перехватывает 4 критических пути ввода, предотвращая фоновый ввод или случайные клики по ссылкам:

| Перехваченный метод | Ванильное поведение | Действие мода при скрытии | Результат |
| :--- | :--- | :--- | :--- |
| `extractRenderState` | Рендерит фон чата, текст истории и подсказки команд. | Вызывает `super.extractRenderState` и выполняет `ci.cancel()`. | Текст чата и поле фона полностью невидимы. |
| `keyPressed` | Вводит символы в `input`, автодополняет команды, листает историю. | Возвращает `cir.setReturnValue(super.keyPressed(event))`. | Ввод текста и стрелки отключены; `Escape` закрывает экран как обычно. |
| `mouseClicked` | Кликает по ссылкам URL, подсказкам или выделению в чате. | Возвращает `cir.setReturnValue(super.mouseClicked(event, doubleClick))`. | Выделение отключено; кнопки интерфейса (`Встать с постели`, `Показать чат`) работают штатно. |
| `mouseScrolled` | Прокручивает историю журнала чата вверх и вниз. | Возвращает `cir.setReturnValue(super.mouseScrolled(x, y, scrollX, scrollY))`. | Прокрутка отключена; экран остается статичным. |

---

## 💻 Проверка и аудит исходного кода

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

*Связанные страницы*: [[Главная|ru_ru-Home]] | [[Интерфейс экрана сна|ru_ru-Bed-Screen-UI-and-Layout]] | [[Архитектура и Mixin-инъекции|ru_ru-Architecture-and-Mixins]]
