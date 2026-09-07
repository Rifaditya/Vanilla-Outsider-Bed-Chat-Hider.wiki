# 🛠️ Configuração de Desenvolvedor e Compilação

| Parâmetro | Detalhes técnicos |
| :--- | :--- |
| **Versão Java de destino** | `Java 25` (Hotspot JDK 25) |
| **Automação de compilação** | Gradle 9.3+ com Loom 1.15+ (`id 'net.fabricmc.fabric-loom'`) |
| **Minecraft Target** | `26.2` |
| **Fabric Loader** | `0.19.3` |
| **Fabric API (Build)** | `0.152.2+26.2` |
| **Build Flag** | `--no-daemon` |

---

## 🚀 Step-by-Step Environment Setup

### 1. Prerequisites
* Instale o **JDK 25** (por exemplo, Eclipse Adoptium Temurin 25).
* Configure `gradle.properties`:
  ```properties
  org.gradle.java.home=C:/Program Files/Eclipse Adoptium/jdk-25.0.3.9-hotspot
  ```

### 2. Clonando o repositório
```bash
git clone https://github.com/Rifaditya/Vanilla-Outsider-Bed-Chat-Hider.git
cd Vanilla-Outsider-Bed-Chat-Hider
```

### 3. Compilando o JAR de lançamento
```bash
./gradlew build --no-daemon
```
O arquivo JAR de saída compilado será gerado em `build/libs/vanilla-outsider-bed-chat-hider-1.0.4+26.2.jar`.

### 4. Executando o cliente de desenvolvimento
```bash
./gradlew runClient --no-daemon
```

---

## 📁 Estrutura de diretórios do código-fonte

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

*Páginas relacionadas*: [[Início|pt_br-Home]] | [[Arquitetura e Análise de Mixins|pt_br-Architecture-and-Mixins]] | [[Compatibilidade de Versões|pt_br-Version-Compatibility]]
