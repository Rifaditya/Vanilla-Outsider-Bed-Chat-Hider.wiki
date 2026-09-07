# 🛠️ Pengaturan Pengembang & Kompilasi

| Parameter | Rincian Teknis |
| :--- | :--- |
| **Target Versi Java** | `Java 25` (Hotspot JDK 25) |
| **Otomasi Build** | Gradle 9.3+ dengan Loom 1.15+ (`id 'net.fabricmc.fabric-loom'`) |
| **Minecraft Target** | `26.2` |
| **Fabric Loader** | `0.19.3` |
| **Fabric API (Build)** | `0.152.2+26.2` |
| **Build Flag** | `--no-daemon` |

---

## 🚀 Step-by-Step Environment Setup

### 1. Prerequisites
* Pasang **JDK 25** (misalnya Eclipse Adoptium Temurin 25).
* Configure `gradle.properties`:
  ```properties
  org.gradle.java.home=C:/Program Files/Eclipse Adoptium/jdk-25.0.3.9-hotspot
  ```

### 2. Mengkloning Repositori
```bash
git clone https://github.com/Rifaditya/Vanilla-Outsider-Bed-Chat-Hider.git
cd Vanilla-Outsider-Bed-Chat-Hider
```

### 3. Mengompilasi JAR Rilis
```bash
./gradlew build --no-daemon
```
File JAR keluaran yang dikompilasi akan dihasilkan di `build/libs/vanilla-outsider-bed-chat-hider-1.0.4+26.2.jar`.

### 4. Menjalankan Klien Pengembangan
```bash
./gradlew runClient --no-daemon
```

---

## 📁 Struktur Direktori Kode Sumber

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

*Halaman Terkait*: [[Beranda|id_id-Home]] | [[Arsitektur & Analisis Mixin|id_id-Architecture-and-Mixins]] | [[Kompatibilitas Versi|id_id-Version-Compatibility]]
