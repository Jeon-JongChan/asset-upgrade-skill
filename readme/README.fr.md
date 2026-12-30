# Asset Up

![Asset Up](../assets/banner.png)

[English](../README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · **Français** · [Português (Brasil)](README.pt-BR.md)

Asset Up est une compétence en Markdown destinée aux agents de programmation de jeux vidéo. Décrivez avec vos mots ce qui vous gêne, par exemple une forêt sans relief ou des coups qui manquent d’impact. L’agent identifie les ressources utilisées dans la scène, prépare les modifications et vérifie le résultat en jeu.

[23 parcours](../skills/asset-up/references/pipelines.md) · [470 entrées de glossaire](../skills/asset-up/references/terms.md) · [Recherche par symptôme](../skills/asset-up/references/symptoms.md) · [Guide d’exécution](../skills/asset-up/references/run.md)

## Exemple de demande

> Utilise asset-up pour donner du relief à la forêt de mon jeu de plateforme 2D. Garde les collisions et la palette du pixel art. Laisse-moi choisir la direction artistique avant toute modification.

Le [parcours des décors 2D](../skills/asset-up/references/pipelines/tile.md) aborde le contraste et la profondeur (`tile-4`), la parallaxe (`tile-5`) et les obstacles visuels au premier plan (`tile-6`). Une fois la direction artistique choisie, l’agent peut vérifier que les ennemis et les zones d’atterrissage restent visibles lorsque la caméra bouge.

## Installation dans un projet

Copiez le dossier [`skills/asset-up/`](../skills/asset-up/) entier dans le répertoire des compétences de votre agent. Le dossier indiqué dans le tableau doit contenir directement `SKILL.md` et `references/`. Le chargement ne nécessite aucun script ni paquet supplémentaire.

| Agent | Dossier du projet | Lancement |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/asset-up/` | `$asset-up` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/asset-up/` | `/asset-up` |
| [Cursor](https://cursor.com/docs/context/skills) | `.agents/skills/asset-up/` | Tapez `/` et choisissez `asset-up` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/asset-up/` | Demandez à Gemini d’utiliser `asset-up` |
| [Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/asset-up/` | `/asset-up` |

Codex, la fenêtre des agents de Cursor, Gemini CLI et Antigravity peuvent partager une même copie. Claude Code utilise un autre répertoire. Pour les autres agents ayant accès aux fichiers, indiquez le chemin de [SKILL.md](../skills/asset-up/SKILL.md) et la tâche à réaliser.

### Vérifier l’installation

> Consulte l’étape `prop-4` avec asset-up. Indique les techniques et le critère de validation sans modifier de fichiers.

La réponse doit mentionner **Bevel**, **Weighted Normals** et la stabilité des reflets lors de la rotation de l’objet. Si l’agent ne trouve pas [cette étape](../skills/asset-up/references/pipelines/prop.md), vérifiez que le chemin ne contient pas deux fois le même dossier, comme dans `asset-up/asset-up/`.

## Choisir le mode de travail

- **Parcours complet** — « Utilise asset-up pour améliorer l’épée. Vérifie sa silhouette, ses biseaux et ses matériaux quand le personnage la tient. »
- **Plan uniquement** — « Prépare un plan pour éclairer le marché de nuit. Liste les changements et les vérifications sans modifier de fichiers. »
- **Choix préalable** — « Propose deux effets de sort et compare leur rendu et leur coût en calcul. Attends mon choix. »

## Résultats

L’agent consulte les pages utiles, conserve les identifiants des étapes et ajoute des étapes au besoin. Le rapport distingue les modifications vérifiées, les éléments conservés ou exclus et les vérifications en attente. L’exécution de la scène et la mesure du temps de rendu par image nécessitent l’accès aux outils du jeu.
