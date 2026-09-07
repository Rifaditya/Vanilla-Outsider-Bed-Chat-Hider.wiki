# ⚡ Null-Abhängigkeiten-Design

| Parameter | Technische Details |
| :--- | :--- |
| **Runtime Dependencies** | **Zero Runtime Dependencies** (`fabricloader: >=0.16.9`, `minecraft: >=26.2-`, `java: >=25`) |
| **Fabric-API zur Laufzeit** | **Nicht erforderlich** (entfernt in v1.0.2) |
| **JAR-Dateigröße** | Minimaler Platzbedarf (~528 KB) |
| **Modpack-Mod-Anzahl** | Eigenständiges Plug-and-Play |

---

## 🎯 Die Philosophie der Null-Laufzeitabhängigkeiten

Viele Quality-of-Life-Mods hängen unnötigerweise von schweren Bibliotheksbündeln ab. Bed Chat Hider erreicht die volle Funktionalität ausschließlich mit Vanilla-Minecraft-GUI-Klassen und Standard-Fabric-Loader-Einstiegspunkten:
1. **Keine Versionskonflikte**: Keine Abstürze durch nicht übereinstimmende Fabric-API-Untermodulversionen.
2. **Sofortiges Laden**: Keine Verzögerung bei der Auflösung des Abhängigkeitsgraphen während der Client-Initialisierung.
3. **Universelle Modpack-Passform**: Kann in jede Client-Instanz eingefügt werden, unabhängig von Mod-Framework-Versionen.

---

*Verwandte Seiten*: [[Startseite|de_de-Home]] | [[Versionskompatibilität|de_de-Version-Compatibility]] | [[Entwickler-Setup & Build-Anleitung|de_de-Developer-Setup-and-Building]]
