# ⚡ Conception Sans Dépendance

| Paramètre | Détails techniques |
| :--- | :--- |
| **Runtime Dependencies** | **Zero Runtime Dependencies** (`fabricloader: >=0.16.9`, `minecraft: >=26.2-`, `java: >=25`) |
| **Fabric API à l'exécution** | **Non requis** (supprimé dans la v1.0.2) |
| **Taille du fichier JAR** | Empreinte minimale (~528 Ko) |
| **Nombre de mods dans le modpack** | Prêt à l'emploi et autonome |

---

## 🎯 La philosophie du zéro dépendance à l'exécution

De nombreux mods de confort dépendent inutilement de lourdes bibliothèques d'exécution. Bed Chat Hider offre toutes ses fonctionnalités en utilisant uniquement les classes GUI de Minecraft vanilla et les points d'entrée standards de Fabric Loader :
1. **Zéro conflit de version** : Aucun plantage causé par des versions incompatibles de sous-modules Fabric API.
2. **Chargement instantané** : Zéro délai de résolution du graphe de dépendances lors de l'initialisation du client.
3. **Adaptation universelle aux modpacks** : Peut être ajouté à n'importe quel client, quelles que soient les versions installées.

---

*Pages connexes*: [[Accueil|fr_fr-Home]] | [[Compatibilité des Versions|fr_fr-Version-Compatibility]] | [[Environnement Développeur et Compilation|fr_fr-Developer-Setup-and-Building]]
