# 🛠️ Настройка среды разработки и сборка

| Параметр | Технические детали |
| :--- | :--- |
| **Целевая версия Java** | `Java 25` (Hotspot JDK 25) |
| **Автоматизация сборки** | Gradle 9.3+ с Loom 1.15+ (`id 'net.fabricmc.fabric-loom'`) |
| **Minecraft Target** | `26.2` |
| **Fabric Loader** | `0.19.3` |
| **Fabric API (Build)** | `0.152.2+26.2` |
| **Build Flag** | `--no-daemon` |

---

## 🚀 Step-by-Step Environment Setup

### 1. Prerequisites
* Установите **JDK 25** (например, Eclipse Adoptium Temurin 25).
* Configure `gradle.properties`:
  ```properties
  org.gradle.java.home=C:/Program Files/Eclipse Adoptium/jdk-25.0.3.9-hotspot
  ```

### 2. Клонирование репозитория
```bash
git clone https://github.com/Rifaditya/Vanilla-Outsider-Bed-Chat-Hider.git
cd Vanilla-Outsider-Bed-Chat-Hider
```

### 3. Компиляция релизного JAR
```bash
./gradlew build --no-daemon
```
Скомпилированный выходной JAR-файл будет сгенерирован по пути `build/libs/vanilla-outsider-bed-chat-hider-1.0.4+26.2.jar`.

### 4. Запуск тестового клиента разработки
```bash
./gradlew runClient --no-daemon
```

---

## 📁 Структура каталогов исходного кода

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

*Связанные страницы*: [[Главная|ru_ru-Home]] | [[Архитектура и Mixin-инъекции|ru_ru-Architecture-and-Mixins]] | [[Совместимость версий|ru_ru-Version-Compatibility]]
