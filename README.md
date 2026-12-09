# Let's Go PC — Pokémon Let's Go Pikachu / Évoli sur PC

**Français** | [English](#english)

Port PC natif de **Pokémon : Let's Go, Pikachu !** et **Let's Go, Évoli !** (Nintendo Switch) par **recompilation statique** : le code du jeu est traduit en C puis compilé pour votre PC, sans émulateur. Le système de la Switch est réimplémenté (HLE) et le rendu passe par Vulkan.

Ce dépôt ne contient que les versions prêtes à l'emploi (onglet [Releases](../../releases)), pas le code source.

> **Aucun fichier du jeu n'est fourni.** Ni ROM, ni code du jeu, ni données du jeu. Il vous faut votre propre copie, obtenue légalement, de Let's Go Pikachu ou Let's Go Évoli, extraite (dossiers `exefs` et `romfs`). Les fichiers emballés (.xci, .nsp, .nsz, .nca) doivent d'abord être extraits.

### Configuration requise

- Windows 10 ou 11, 64 bits
- Carte graphique dont le pilote gère **Vulkan 1.3**
- Processeur avec SSE4.2 (AVX2 recommandé)
- Environ 6 Go d'espace disque libre, 8 Go de RAM ou plus conseillés

### Installation

1. Téléchargez `LetsGoRecomp-…-windows.zip` dans les [Releases](../../releases) et décompressez-le dans un dossier où vous pouvez écrire (pas dans Program Files).
2. Lancez `LetsGoRecomp.exe` (non signé : « Informations complémentaires » puis « Exécuter quand même » si Windows le demande).
3. Cliquez sur « Select game folder... » et choisissez le dossier de votre jeu extrait (celui qui contient `exefs` et `romfs`).
4. Première installation : les fichiers du jeu sont copiés et le code du jeu est **recompilé sur votre PC** (une seule fois, **20 minutes ou plus** selon le processeur).
5. Cliquez sur « Play ».

Tout reste dans le dossier du jeu : réglages, sauvegardes, fichiers du jeu copiés, mods et journal.

### Crédits

- [LAS Recomp](https://github.com/peiikai/LASRecomp) par **Peiikai** — la base de recompilation statique
- [letsgo-recomp](https://github.com/raulzrrs/letsgo-recomp) par **raulzrrs** — le port Let's Go
- Licences : voir `LICENSE` et `LICENSE-LASRecomp` (et les licences des bibliothèques incluses dans le zip)

Projet de fans, **non affilié à Nintendo, The Pokémon Company, Game Freak ni Creatures**. Pokémon est une marque de ses propriétaires respectifs.

---

## English

Native PC port of **Pokémon: Let's Go, Pikachu!** and **Let's Go, Eevee!** (Nintendo Switch) by **static recompilation**: the game's code is translated to C and compiled for your PC, with no emulator. The Switch system is reimplemented (HLE) and rendering goes through Vulkan.

This repository only holds ready-to-use builds (see [Releases](../../releases)), not the source code.

> **No game files are included.** No ROM, no game code, no game data. You need your own legally obtained copy of Let's Go Pikachu or Let's Go Eevee, extracted (the `exefs` and `romfs` folders). Packed files (.xci, .nsp, .nsz, .nca) must be extracted first.

### Requirements

- Windows 10 or 11, 64-bit
- A GPU whose driver supports **Vulkan 1.3**
- A CPU with SSE4.2 (AVX2 recommended)
- About 6 GB of free disk space, 8 GB of RAM or more recommended

### Installation

1. Download `LetsGoRecomp-…-windows.zip` from [Releases](../../releases) and unzip it into a folder you can write to (not Program Files).
2. Run `LetsGoRecomp.exe` (unsigned: "More info" then "Run anyway" if Windows asks).
3. Click "Select game folder..." and pick your extracted game folder (the one holding `exefs` and `romfs`).
4. First setup: the game files are copied and the game code is **recompiled on your PC** (once only, **20+ minutes** depending on the CPU).
5. Click "Play".

Everything stays in the game folder: settings, saves, copied game files, mods and the log.

### Credits

- [LAS Recomp](https://github.com/peiikai/LASRecomp) by **Peiikai** — the static recompilation base
- [letsgo-recomp](https://github.com/raulzrrs/letsgo-recomp) by **raulzrrs** — the Let's Go port
- Licenses: see `LICENSE` and `LICENSE-LASRecomp` (and the licenses of the bundled libraries inside the zip)

Fan project, **not affiliated with Nintendo, The Pokémon Company, Game Freak or Creatures**. Pokémon is a trademark of its respective owners.
