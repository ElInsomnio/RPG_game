# 00 Start Here — [Game Name]

> **Status:** Pre-production (Title TBD — currently in folder `Untitled Game`)
> **Platform:** Roblox
> **Quick Capture:** [[Inbox]]

---

## Project Navigation

- [[Game Idea]] — Core concept, gameplay loop, genre, style, and MVP scope
- [[Ref - Manual Maestro y Reglas de Produccion IA]] — **Manual Maestro**: mapa de consulta obligatoria (antes de hacer X → leer Y), orden de producción y lista negra de anti-patrones
- [[Systems Index]] — Game systems, mechanics, world map, economy, art style, and 50-weapon catalogs (`Systems/`)
  - [[World Map & Regions]] | [[Economy, Materials & Bestiary]] | [[Weapon & UI Art Style Guide]]
  - [[Weapons Catalog - Melee (25)]] | [[Weapons Catalog - Magic (25)]]
- [[Scripts Index]] — Luau scripts, modules, and Roblox service structure (`Scripts/`)
- [[References Index]] — Saved images, videos, links, breakdowns, and takeaways (`References/`)
- [[Bugs]] — Open bugs, investigation notes, and fixed issues
- [[Changelog]] — Session-by-session history of changes and progress
- [[Inbox]] — Top-level quick capture for unsorted ideas

---

## What the Game Is

- **Working Title:** `[Game Name]` *(not decided yet)*
- **Elevator Pitch:** RPG de fantasía y exploración en Roblox basado/inspirado en *Frieren: Beyond Journey's End*, enfocado en viajar por el mundo, subir una clase, elegir tu raza libremente (sin *spins* ni clanes) y dominar un combate fluido y balanceado entre armas cuerpo a cuerpo y magia donde todo depende del nivel y la habilidad. Ver [[Game Idea]].
- **Genre:** Action RPG / Open-World Fantasy Adventure
- **Core Loop:** Elegir raza y clase -> Viajar y explorar el mundo -> Combate fluido (melee/magia) -> Subir nivel y dominar tu clase -> Avanzar a nuevas regiones
- **Visual Style / Vibe:** Fantasía anime inspirada en *Frieren* *(por detallar con referencias de armas, UI, animaciones y VFX)*

---

## What's Done

- [x] Set up Obsidian vault structure (`00 Start Here`, `Game Idea`, `Bugs`, `Changelog`, `Inbox`, `Systems/`, `Scripts/`, `References/`)
- [x] Established AI assistant workflow rules and session maintenance checklist
- [x] Documented initial core game concept in [[Game Idea]] (Frieren-inspired RPG, fluid melee/magic combat, free race choice, no spins/clans, skill + level progression)
- [x] Created all 7 core system & pipeline notes in `Systems/`: [[Combat System]], [[Race System]], [[Class & Progression System]], [[World & Exploration System]], [[UI & HUD System]], [[3D Assets & Animation Pipeline]], [[VFX System]]
- [x] Archived `Academia_IA_Roblox_RPG` (49 verified YouTube videos/playlists + prompts + dataset) inside `References/Academia_IA_Roblox_RPG/` and created full structured Obsidian breakdown manuals ([[Ref - Manual Maestro y Reglas de Produccion IA]] + Modules 01–07) with verified Roblox/library research sources and checklists
- [x] Reinforced the **Mandatory Vault-First Rule** in [[00 Start Here]] and workspace `AGENTS.md`
- [x] Designed complete 2-region RPG World Map (**Valenora** & **Drakenvael**, 4 cities, 6 villages, dungeons, bosses) in [[World Map & Regions]] + illustrated map (`World_Map_Aethelis.svg`)
- [x] Designed progression ecosystem (6 rarities with zero spins, 8 minerals, 12 materials, 12 enemies/bosses, 14 shops/forges) in [[Economy, Materials & Bestiary]]
- [x] Defined Weapon & Artisanal UI Art Style Guide (Anti-"UI de IA") in [[Weapon & UI Art Style Guide]] + UI concept mockup (`UI_Style_Concept.svg`)
- [x] Created complete 50-weapon catalog (**25 Melee** incl. **2 Scythes** `M13`/`M25` + **25 Magic**) redesigned with **50 painted cel-shaded anime-fantasy 3-view turnaround `.jpg` sheets** from [[Ref - GitHub Proyect_roblox (Referencias de Armas y Arte Anime)]], each with Frieren anime essence specs, rarities, acquisition paths, and 2 unique `[Z]`/`[X]` skills
- [x] Added 5 painted Frieren-style biome moodboard images to [[World Map & Regions]]
- [x] Redesigned `G16` (*Orbe del Corazón Glacial*) and `G22` (*Archibáculo Aguja de la Tempestad*) into stylized cel-shaded anime-fantasy 3-view turnarounds (zero photorealism)
- [x] Built playable **R6 Combat Foundation in Roblox Studio (`Models`, placeId `96548076970236`)**: `R6AvatarService` (`Enum.GameAvatarType.R6`), Single-Script Bootstrap, `Janitor`, `Signal`, authoritative FSM with movement lock during attacks/blocking (`CombatFSMService`), spatial `GetPartBoundsInBox` hitboxes + `DotProduct` Parry/Block + Dash i-frames (`CombatService`), modern `InputContext`/`InputAction`, equippable/unequippable `Puños` Tool (zero scripts inside Tool), **8 handcrafted R6 animations** (`UnarmedIdle`, `FistIdle`, 4-hit Combo, `FistBlock`, `FistParry` with real `KeyframeMarker`s), client-side `UnreliableRemoteEvent` VFX + calibrated Hitstop (35/65 ms), Artisanal Combat HUD, and R6 `DummyCombate` — verified in live Playtest with 0 errors
- [x] Archived `Academia_IA_Combate_y_Animaciones` (**108 verified YouTube resources / 18 sub-modules**) inside `References/Academia_IA_Combate_y_Animaciones/`, consolidated all new animation & combat rules (`AnimationPriority` hierarchy, Victim Animations, `IKControl`, `AnimationController`) into [[Ref - Manual Maestro y Reglas de Produccion IA]] & [[3D Assets & Animation Pipeline]], and built R6 showcase **`Workspace/DummyAnimaciones`** with **6 test R6 animations** inside `AnimSaves` + interactive **`[E]`** live playback (`ShowcaseDummyController`) + Victim flinch reactions on `DummyCombate`
- [x] Modeled and rigged first 2 catalog weapons in Blender (`R6IK_1.blend`, 1:1 stud scale, < 2,500 tris, 0 ngons, 100% weighted, UV unwrapped, with `Child Of` snap constraints to `Agarre2`/`Agarre1` ready for manual animation): **`M13_Guadana_Media_Luna`** (`Rig_M13_Guadana` w/ poseable chains) and **`G20_Archibaculo_Anillos_Lunares`** (`Rig_G20_Archibaculo` w/ spinning gyroscopic rings & floating crystal)
- [x] Exported, uploaded to Roblox Open Cloud (Group `4289771`), inserted into `Models` (`Workspace`), and visually verified both rigged 3D weapons with full sRGB colors and PBR/Neon materials: **`M13_Guadana_Media_Luna`** (`assetId: 98725639984341`, 6.80 studs, 7 bones) & **`G20_Archibaculo_Anillos_Lunares`** (`assetId: 70616769575710`, 6.81 studs, 4 bones)
- [x] Published full Obsidian vault to GitHub: `https://github.com/ElInsomnio/RPG_game` (branch `main`, `.gitignore` configured for Obsidian workspace state)
- [x] Created expanded **Combat & Animations Deep-Dive Library** (`Academia_IA_Combate_y_Animaciones/` — **108 unique verified YouTube tutorials/playlists** across 18 sub-modules: 37 Combat + 27 Animations Block 1 + 44 Animations Block 2 covering 2H heavy weapons, magic catalysts, custom monster rigs/`AnimationController`, `IKControl`/procedural motion, camera cutscenes/2-rig finishers, secondary cloak/hair physics, and Luau `AnimationPriority`/blending) and integrated breakdowns in [[Ref - Lista Ampliada Combate y Animaciones (Deep-Dive)]] and [[Ref - Animaciones Bloque 2 (Especializacion, Procedural y Cinematica)]]

---

## What's Next

- [ ] Decide on the game name and rename the `Untitled Game` folder
- [ ] Add Audio API (`AudioPlayer`/`AudioEmitter`) combat SFX (swing, punch impact, heavy finisher, Parry) and optional Block animation
- [ ] Define playable races ([[Race System]]) and starter classes ([[Class & Progression System]])
- [ ] Extend `WeaponData` with first melee weapon (`M01`) and first magic staff (`G01`) including `[Z]`/`[X]` skills and hexagonal magic barrier

---

## Assistant Rules (Follow in Every Future Chat)

1. **Always read [[00 Start Here]] before doing anything else.**
2. **Mandatory Vault-First Rule (Never improvise without checking the vault):**
   - Before writing Luau code, designing UI, modeling 3D assets, animating, creating VFX, or building world/lighting, ALWAYS read [[Ref - Manual Maestro y Reglas de Produccion IA]], the relevant `Systems/` note, and the corresponding `References/Ref - Mod 0X` manual first.
   - Follow every checklist and strictly obey the Anti-Patterns Blacklist (no `.Touched` for melee/projectiles, no deprecated `wait()`/`spawn()`, no client-trusted damage/data, no arbitrary `task.wait` instead of `GetMarkerReachedSignal`, no generic SaaS/neon "AI UI", no spins/clans, no unapplied Blender transforms, no `CanQuery = true` on decorative foliage).
3. **References workflow:** Whenever the user sends a reference image, video, or link:
   - Save the file (or link) into the `References/` folder and create a dedicated note for it in `References/`.
   - In that note, describe what is in the reference, study it, and break down how it would work in Roblox (**mechanics**, **UI**, **layout**, **style**, and **scripting ideas**).
   - Research anything you don't recognize (such as the game it is from or how a feature is usually built) and add what you find with **sources**.
   - Add a short **"Takeaways for [Game Name]"** section.
   - Link the reference note to [[References Index]] and any related notes in `Systems/`.
4. **End-of-session updates:** After every session, update:
   - [[00 Start Here]] (What's Done / What's Next)
   - [[Changelog]] (what changed this session)
   - [[Bugs]] (any newly discovered or resolved bugs)
