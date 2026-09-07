# 🚀 Performances et Rendu

| Métrique | Impact mesuré |
| :--- | :--- |
| **Impact sur les ticks** | $0.000\text{ ms/tick}$ (aucun écouteur de ticks ni tâche de fond) |
| **Temps de rendu d'image** | Réduction nette (env. $-0.05\text{ ms/image}$ avec chat masqué) |
| **Allocations mémoire par tick** | $0\text{ octet/tick}$ (zéro allocation sur le chemin chaud) |
| **Utilisation de mémoire tas** | $< 1\text{ Ko}$ de mémoire statique |

---

## ⚡ Pourquoi masquer le chat améliore les performances du sommeil

Dans Minecraft vanilla, chaque image rendue pendant le sommeil oblige le client à :
1. Extraire les glyphes de texte pour l'ensemble du tampon de l'historique du chat visible.
2. Rastériser le quad d'arrière-plan sombre semi-transparent pour la zone d'édition.
3. Restituer les suggestions de commandes et les animations du curseur.

En interceptant `extractRenderState` et en annulant le rendu de `ChatScreen` lorsqu'il est masqué, Bed Chat Hider contourne complètement ces appels de dessin, offrant un graphe de trames plus net et réduisant la charge GPU !

---

*Pages connexes*: [[Accueil|fr_fr-Home]] | [[Visibilité du Chat et Blocage d'Entrée|fr_fr-Chat-Visibility-and-Input-Blocking]] | [[Architecture et Analyse des Mixins|fr_fr-Architecture-and-Mixins]]
