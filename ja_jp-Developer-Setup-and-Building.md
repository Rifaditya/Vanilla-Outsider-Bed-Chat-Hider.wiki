# 🛠️ 開発環境のセットアップとビルド

| パラメータ | 技術的仕様 |
| :--- | :--- |
| **ターゲット Java バージョン** | `Java 25` (Hotspot JDK 25) |
| **ビルド自動化** | Gradle 9.3+ および Loom 1.15+ (`id 'net.fabricmc.fabric-loom'`) |
| **Minecraft Target** | `26.2` |
| **Fabric Loader** | `0.19.3` |
| **Fabric API (Build)** | `0.152.2+26.2` |
| **Build Flag** | `--no-daemon` |

---

## 🚀 Step-by-Step Environment Setup

### 1. Prerequisites
* **JDK 25** (例: Eclipse Adoptium Temurin 25) をインストールしてください。
* Configure `gradle.properties`:
  ```properties
  org.gradle.java.home=C:/Program Files/Eclipse Adoptium/jdk-25.0.3.9-hotspot
  ```

### 2. リポジトリのクローン
```bash
git clone https://github.com/Rifaditya/Vanilla-Outsider-Bed-Chat-Hider.git
cd Vanilla-Outsider-Bed-Chat-Hider
```

### 3. リリース JAR のコンパイル
```bash
./gradlew build --no-daemon
```
コンパイルされた出力 JAR は `build/libs/vanilla-outsider-bed-chat-hider-1.0.4+26.2.jar` に生成されます。

### 4. 開発テストクライアントの実行
```bash
./gradlew runClient --no-daemon
```

---

## 📁 ソースコードのディレクトリ構造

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

*関連ページ*: [[ホーム|ja_jp-Home]] | [[アーキテクチャとMixin詳細|ja_jp-Architecture-and-Mixins]] | [[バージョン互換性|ja_jp-Version-Compatibility]]
