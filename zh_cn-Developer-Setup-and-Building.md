# 🛠️ 开发者环境与编译构建

| 参数 | 技术规格 |
| :--- | :--- |
| **目标 Java 版本** | `Java 25` (Hotspot JDK 25) |
| **构建自动化** | Gradle 9.3+ 配合 Loom 1.15+ (`id 'net.fabricmc.fabric-loom'`) |
| **Minecraft Target** | `26.2` |
| **Fabric Loader** | `0.19.3` |
| **Fabric API (Build)** | `0.152.2+26.2` |
| **Build Flag** | `--no-daemon` |

---

## 🚀 Step-by-Step Environment Setup

### 1. Prerequisites
* 安装 **JDK 25** (例如 Eclipse Adoptium Temurin 25)。
* Configure `gradle.properties`:
  ```properties
  org.gradle.java.home=C:/Program Files/Eclipse Adoptium/jdk-25.0.3.9-hotspot
  ```

### 2. 克隆代码仓库
```bash
git clone https://github.com/Rifaditya/Vanilla-Outsider-Bed-Chat-Hider.git
cd Vanilla-Outsider-Bed-Chat-Hider
```

### 3. 编译正式发布 JAR
```bash
./gradlew build --no-daemon
```
编译输出的 JAR 文件将生成于 `build/libs/vanilla-outsider-bed-chat-hider-1.0.4+26.2.jar`。

### 4. 运行开发测试客户端
```bash
./gradlew runClient --no-daemon
```

---

## 📁 源代码目录组织结构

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

*相关页面*: [[首页面板|zh_cn-Home]] | [[代码架构与 Mixin 注入剖析|zh_cn-Architecture-and-Mixins]] | [[版本兼容性与生命周期|zh_cn-Version-Compatibility]]
