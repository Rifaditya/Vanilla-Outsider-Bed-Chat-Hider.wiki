# 📜 Regras de Jogo (GameRules)

| Parâmetro | Política e escopo |
| :--- | :--- |
| **Mod Category** | **Pure Client-Side Quality-of-Life Mod** |
| **GameRules personalizadas registradas** | `0` (zero regras do lado do servidor) |
| **Interação com o servidor** | Nenhuma (apenas modificação da interface local do cliente) |
| **Compatibilidade multijogador** | Totalmente compatível com servidores 100% vanilla e com mods |

---

## 📌 Política de ausência e escopo de design

O Bed Chat Hider intencionalmente **não registra GameRules personalizadas**:
* O mod opera puramente dentro do renderizador de tela do cliente (`InBedChatScreen` e `ChatScreen`).
* As regras de jogo do servidor relacionadas ao sono (como `playersSleepingPercentage` ou `doDaylightCycle`) permanecem 100% intactas e funcionam normalmente.
* Os jogadores podem se conectar a qualquer servidor dedicado vanilla ou com mods com o Bed Chat Hider instalado em seu cliente sem precisar de suporte ou permissões do servidor.

---

*Páginas relacionadas*: [[Início|pt_br-Home]] | [[Comandos e Política de Ausência|pt_br-Commands]] | [[Configuração e Ajustes|pt_br-Configuration]]
