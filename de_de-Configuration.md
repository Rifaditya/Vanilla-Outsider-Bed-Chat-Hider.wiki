# ⚙️ Konfiguration & Einstellungen

| Parameter | Spezifikation |
| :--- | :--- |
| **Konfigurationsdateien** | `0` Festplattendateien (`config/`-Ordner unberührt) |
| **Konfigurations-GUI** | Nicht erforderlich (Plug-and-Play-Schaltfläche im Bett) |
| **Zustands-Persistenzmodell** | Sitzungsspeicher im RAM (`BedChatHiderClient.hideChat`) |
| **ModMenu-Integration** | Wird in der Mod-Liste mit Metadaten angezeigt (kein Konfigurationsbildschirm erforderlich) |

---

## 📌 Zero-Configuration Architecture

Bed Chat Hider basiert auf einer **Null-Konfigurations**-Philosophie:
* Keine komplexen TOML-, JSON- oder YAML-Konfigurationsdateien zu verwalten.
* Keine Dateibearbeitung vor dem Spielen erforderlich; einfach das Spiel starten, ins Bett legen und Schaltfläche anklicken.
* Ihre Umschalt-Auswahl bleibt während der gesamten Spielsitzung aktiv.

---

*Verwandte Seiten*: [[Startseite|de_de-Home]] | [[Sitzungszustand-Persistenz|de_de-Session-State-Persistence]] | [[Null-Abhängigkeiten-Design|de_de-Zero-Dependency-Design]]
