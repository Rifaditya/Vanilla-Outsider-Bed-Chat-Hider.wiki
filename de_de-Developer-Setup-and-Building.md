# 🛠️ Entwickler-Setup & Build-Anleitung

| Parameter | Technische Details |
| :--- | :--- |
| **Java-Zielversion** | `Java 25` (Hotspot JDK 25) |
| **Build-Automatisierung** | Gradle 9.3+ mit Loom 1.15+ (`id 'net.fabricmc.fabric-loom'`) |
| **Minecraft Target** | `26.2` |
| **Fabric Loader** | `0.19.3` |
| **Fabric API (Build)** | `0.152.2+26.2` |
| **Build Flag** | `--no-daemon` |

---

## 🚀 Step-by-Step Environment Setup

### 1. Prerequisites
* Installieren Sie **JDK 25** (z. B. Eclipse Adoptium Temurin 25).
* Configure `gradle.properties`:
  ```properties
  org.gradle.java.home=C:/Program Files/Eclipse Adoptium/jdk-25.0.3.9-hotspot
  ```

### 2. Klonen des Repositorys
```bash
git clone https://github.com/Rifaditya/Vanilla-Outsider-Bed-Chat-Hider.git
cd Vanilla-Outsider-Bed-Chat-Hider
```

### 3. Kompilieren der Release-JAR
```bash
./gradlew build --no-daemon
```
Die kompilierte Ausgabe-JAR wird unter `build/libs/vanilla-outsider-bed-chat-hider-1.0.4+26.2.jar` generiert.

### 4. Ausführen des Entwicklungsclients
```bash
./gradlew runClient --no-daemon
```

---

## 📁 Verzeichnisstruktur des Quellcodes

```
Vanilla-Outsider-Bed-Chat-Hider/
├── gradle/
├── src/
│   └── main/
│       ├── java/
│       │   └── net/vanillaoutsider/bedchathider/
│       │       ├── BedChatHiderClient.java
│       │       ├── mixin/
│       │       │   ├── ChatScreenMixin.java
│       │       │   └── InBedChatScreenMixin.java
│       │       └── util/
│       │           └── ModVersionGuard.java
│       └── resources/
│           ├── assets/vanilla-outsider-bed-chat-hider/
│           │   ├── icon.png
│           │   └── lang/en_us.json
│           ├── fabric.mod.json
│           └── vanilla-outsider-bed-chat-hider.mixins.json
├── build.gradle
└── gradle.properties
```

---

*Verwandte Seiten*: [[Startseite|de_de-Home]] | [[Architektur & Mixin-Analyse|de_de-Architecture-and-Mixins]] | [[Versionskompatibilität|de_de-Version-Compatibility]]
