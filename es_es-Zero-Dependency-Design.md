# ⚡ Diseño Sin Dependencias

| Parámetro | Detalles técnicos |
| :--- | :--- |
| **Runtime Dependencies** | **Zero Runtime Dependencies** (`fabricloader: >=0.16.9`, `minecraft: >=26.2-`, `java: >=25`) |
| **Fabric API en runtime** | **No requerido** (eliminado en v1.0.2) |
| **Tamaño del archivo JAR** | Huella mínima (~528 KB) |
| **Conteo de mods en modpack** | Independiente plug-and-play |

---

## 🎯 La filosofía de cero dependencias en tiempo de ejecución

Muchos mods de calidad de vida dependen innecesariamente de paquetes de bibliotecas pesados. Bed Chat Hider logra una funcionalidad completa utilizando únicamente las clases GUI vainilla de Minecraft y los puntos de entrada estándar de Fabric Loader:
1. **Cero conflictos de versión**: Sin fallos causados por versiones incompatibles de submódulos de Fabric API.
2. **Carga instantánea**: Cero retraso en la resolución del gráfico de dependencias durante la inicialización del cliente.
3. **Ajuste universal en modpacks**: Se puede colocar en cualquier instancia de cliente sin importar las versiones instaladas.

---

*Páginas relacionadas*: [[Inicio|es_es-Home]] | [[Compatibilidad de Versiones|es_es-Version-Compatibility]] | [[Entorno de Desarrollo y Compilación|es_es-Developer-Setup-and-Building]]
