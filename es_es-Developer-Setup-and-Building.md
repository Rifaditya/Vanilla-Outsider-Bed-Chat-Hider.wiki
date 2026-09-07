# 🛠️ Entorno de Desarrollo y Compilación

| Parámetro | Detalles técnicos |
| :--- | :--- |
| **Versión de Java objetivo** | `Java 25` (Hotspot JDK 25) |
| **Automatización de compilación** | Gradle 9.3+ con Loom 1.15+ (`id 'net.fabricmc.fabric-loom'`) |
| **Minecraft Target** | `26.2` |
| **Fabric Loader** | `0.19.3` |
| **Fabric API (Build)** | `0.152.2+26.2` |
| **Build Flag** | `--no-daemon` |

---

## 🚀 Step-by-Step Environment Setup

### 1. Prerequisites
* Instala **JDK 25** (por ejemplo, Eclipse Adoptium Temurin 25).
* Configure `gradle.properties`:
  ```properties
  org.gradle.java.home=C:/Program Files/Eclipse Adoptium/jdk-25.0.3.9-hotspot
  ```

### 2. Clonar el repositorio
```bash
git clone https://github.com/Rifaditya/Vanilla-Outsider-Bed-Chat-Hider.git
cd Vanilla-Outsider-Bed-Chat-Hider
```

### 3. Compilar el JAR de lanzamiento
```bash
./gradlew build --no-daemon
```
El archivo JAR de salida compilado se generará en `build/libs/vanilla-outsider-bed-chat-hider-1.0.4+26.2.jar`.

### 4. Ejecutar el cliente de desarrollo
```bash
./gradlew runClient --no-daemon
```

---

## 📁 Estructura del directorio del código fuente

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

*Páginas relacionadas*: [[Inicio|es_es-Home]] | [[Arquitectura y Análisis de Mixins|es_es-Architecture-and-Mixins]] | [[Compatibilidad de Versiones|es_es-Version-Compatibility]]
