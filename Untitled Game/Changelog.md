# Changelog — [Game Name]

> Back to: [[00 Start Here]] | Related: [[Bugs]] | [[Systems Index]] | [[Scripts Index]]

---

## 2026-12-26 — Published Obsidian Vault to GitHub (`ElInsomnio/RPG_game`)

### Added
- Created `.gitignore` in the vault root (`Game/.gitignore`) excluding transient Obsidian workspace state (`.obsidian/workspace.json`, `.trash/`) and OS files.
- Initialized Git repository on `main` and pushed the entire Obsidian vault (310 files, ~51.3 MB) to `https://github.com/ElInsomnio/RPG_game`.

### Changed
- Updated [[00 Start Here]] with the GitHub repository link.

---

## 2026-12-25 — Exported & Verified 3D Weapons in Roblox Studio (`M13` Scythe & `G20` Archstaff)

### Added
- Exported standalone rigged `.glb` files with all 6 materials & bone hierarchies preserved into `Exports/M13_Guadana_Media_Luna.glb` (`178.9 KB`) and `Exports/G20_Archibaculo_Anillos_Lunares.glb` (`134.7 KB`).
- Uploaded both models via Roblox Open Cloud Assets API to Group `4289771` (`Models`, placeId `96548076970236`) and inserted into `Workspace`:
  - **`M13_Guadana_Media_Luna`** — Asset ID **`98725639984341`** (`6.80` studs, 6 `MeshPart`s + `AnimationController` + 7 `Bone`s).
  - **`G20_Archibaculo_Anillos_Lunares`** — Asset ID **`70616769575710`** (`6.81` studs, 6 `MeshPart`s + `AnimationController` + 4 `Bone`s).

### Changed
- Converted Blender linear Principled BSDF colors to exact sRGB and assigned Roblox materials (`Metal`, `Wood`, `Fabric`, `Neon`) to all 12 `MeshPart`s, renamed each `MeshPart` cleanly, hid `RootPart`, anchored all parts, and placed both weapons upright and flush on the Baseplate beside `DummyCombate`.
- Updated [[3D Assets & Animation Pipeline]] and [[00 Start Here]].

### Fixed
- Restored exact colors & materials after GLB flat-color import dropped plain `baseColorFactor` to default Studio gray (`0.64, 0.64, 0.65`); verified visually via Studio `screen_capture`.

---

## 2026-12-25 — Animation Block 2 Deep-Dive: Specialization, Procedural IK, Cinematics & Luau Scripting (44 New Verified Resources)

### Added
- Created `C:\Users\Esteban\Documents\Game\Academia_IA_Combate_y_Animaciones\03_Animaciones_Bloque_2_Especializacion_y_Procedural.md` and `urls_animaciones_bloque_2_para_ia.txt` with **44 brand-new, zero-duplicate verified YouTube tutorials** across 8 specialized sub-modules:
  - Heavy 2H Weapons/Greatswords/Scythes/Spears (6), Magic Casting/Catalysts/Anime Moves (5), Jumps & Height-Aware Landings (3), Custom Non-Humanoid/Quadruped Monster Rigs & `AnimationController` (6), Procedural Animation & `IKControl` / Torso Tilt / Head Look-At (6), Camera Animations / Blender-to-Moon Cutscenes / 2-Rig Finishers (6), 12 Principles / Motion Paths / Arcs / Flowing Hair & Cloaks (6), and Advanced Luau Animation Scripting (`AnimationPriority`, Blending, Curve Editor, Custom `Animate`) (6).
- Created structured Obsidian breakdown [[Ref - Animaciones Bloque 2 (Especializacion, Procedural y Cinematica)]].

### Changed
- Expanded `00_INDICE_COMBATE_Y_ANIMACIONES.md`, `urls_combate_y_animaciones_para_ia.txt`, and `combate_y_animaciones_dataset.json` from 64 to **108 unique verified resources** (37 Combat + 71 Animations).
- Updated [[References Index]] and [[00 Start Here]].

### Fixed
- *None*

### References Studied
- `Academia_IA_Combate_y_Animaciones` Block 2 (44 new verified animation tutorials) → [[Ref - Animaciones Bloque 2 (Especializacion, Procedural y Cinematica)]]

---

## 2026-12-25 — Expanded Combat & Animations Deep-Dive Video Library (64 Verified Resources)

### Added
- Created `C:\Users\Esteban\Documents\Game\Academia_IA_Combate_y_Animaciones\` with **64 unique verified YouTube tutorials/playlists** (zero duplicates, zero Shorts) organized into 10 surgical sub-modules:
  - `00_INDICE_COMBATE_Y_ANIMACIONES.md` — Master index and recommended AI training order.
  - `01_Sistema_de_Combate_Avanzado.md` — **37 combat resources** covering FSM & Input Buffering, Parry/Blocking/Guard Break, Directional Dash/Stun/Knockback/Ragdoll, Spatial Query/`Shapecast` & Lag Compensation, Magic Projectiles/Raycasts/Abilities, and `Motor6D` Weapons/Aerial Combos/Boss & NPC AI.
  - `02_Animaciones_y_Game_Feel_Avanzado.md` — **27 animation & game feel resources** covering Blender Roblox IK Rigs & Graph Editor, Sword/Fist/Combo/`Motor6D` Tool Animations, Locomotion/Idle/Victim Hit Reactions, and Anticipation/Smear Frames/`GetMarkerReachedSignal`/Impact Frames/Hitstop.
  - `urls_combate_y_animaciones_para_ia.txt` & `combate_y_animaciones_dataset.json` — Direct URL export and structured JSON dataset for AI ingestion.
- Created structured Obsidian vault reference breakdown [[Ref - Lista Ampliada Combate y Animaciones (Deep-Dive)]].

### Changed
- Updated [[References Index]] and [[00 Start Here]] to link the new deep-dive combat and animation library.

### Fixed
- *None*

### References Studied
- `Academia_IA_Combate_y_Animaciones` (64 verified YouTube videos/playlists) → [[Ref - Lista Ampliada Combate y Animaciones (Deep-Dive)]]

---

## 2026-12-25 — 3D Modeling & Animatable Rigs in Blender (`M13` Scythe & `G20` Archstaff)

### Added
- Modeled and rigged two catalog weapons directly in the user's open Blender scene (`R6IK_1.blend`, exact 1:1 Roblox stud scale matching the 5-stud R6 IK rig, 0 ngons, 0 non-manifold edges, 0 unweighted vertices, Smart UV unwrapped, transforms applied, grip origin at `(0,0,0)`):
  - **`M13_Guadana_Media_Luna`** (`~2,238` tris, `Rig_M13_Guadana` with 7 bones: `Root_Grip` + 2 poseable 3-bone hanging chains `Chain_Front_1..3` & `Chain_Back_1..3`).
  - **`G20_Archibaculo_Anillos_Lunares`** (`~1,764` tris, `Rig_G20_Archibaculo` with 4 bones: `Root_Grip`, `Outer_Ring`, `Inner_Ring`, and floating split crimson-sapphire `Crystal_Core`).
- Pre-wired `Child Of` constraints (`Snap_ManoDerecha_Agarre2` & `Snap_ManoIzquierda_Agarre1`) at `influence = 0.0` on both weapons' `Root_Grip` bones so the user can snap/release/switch hands effortlessly while animating.

### Changed
- Updated [[3D Assets & Animation Pipeline]], [[Weapons Catalog - Melee (25)]], [[Weapons Catalog - Magic (25)]], and [[00 Start Here]].

### Fixed
- *None*

---

## 2026-12-25 — Deep-Dive Combat/Animation Library (108 Resources) & R6 Showcase Dummy (`DummyAnimaciones`)

### Added
- Archived `Academia_IA_Combate_y_Animaciones` (7 files, 108 unique verified YouTube resources across 18 sub-modules) inside `References/Academia_IA_Combate_y_Animaciones/`.
- Built R6 Animation Showcase Dummy (`Workspace/DummyAnimaciones`) with **6 handcrafted R6 test animations** saved directly in `DummyAnimaciones/AnimSaves` (ready for Animation Clip Editor / Moon Animator) and mirrored in `ReplicatedStorage/Assets/Animations/R6_Showcase/`:
  1. `Test_1_ComboFists_Fluid` (seamless 4-hit combo chaining)
  2. `Test_2_Heavy2H_Greatsword_Cleave` (2H heavy weight & drag)
  3. `Test_3_Magic_Cast_Frieren` (`CastCharge` → `CastRelease` → `CastRecovery`)
  4. `Test_4_Victim_HitAndGuardBreak` (synchronized victim flinch + Guard Break stagger)
  5. `Test_5_Dash_Directional` (low-gravity anime forward dash)
  6. `Test_6_Jump_and_HeavyLanding` (4-phase jump & knee-absorbing landing)
- Added `StarterPlayerScripts/Controllers/ShowcaseDummyController` driving live auto-cycle + manual **`[E]`** `ProximityPrompt` cycling with an artisanal overhead parchment label, plus live **Victim Hit Reactions** on `DummyCombate` when punched.

### Changed
- Consolidated all new rules (`AnimationPriority` scale `Idle → Movement → Action → Action2 → Action3 → Action4`, Victim Animations, `IKControl`, `AnimationController`, `ContentProvider:PreloadAsync`) into [[Ref - Manual Maestro y Reglas de Produccion IA]], [[3D Assets & Animation Pipeline]], [[References Index]], [[Scripts Index]], and [[00 Start Here]].

### Fixed
- Adjusted `DummyAnimaciones` RootPart height to `Y = 3.0` so feet sit flush on the Baseplate; verified 0 script errors in live Playtest.

### References Studied
- `Academia_IA_Combate_y_Animaciones` (108 resources) → [[Ref - Lista Ampliada Combate y Animaciones (Deep-Dive)]] & [[Ref - Animaciones Bloque 2 (Especializacion, Procedural y Cinematica)]]

---

## 2026-12-25 — Migration to R6 + Handcrafted R6 Animations + Movement Lock + Unarmed Idle & Block

### Added
- Created `ServerScriptService/Services/R6AvatarService` using `Player:LoadCharacterWithAvatarRulesAsync` (`Enum.GameAvatarType.R6`) so every player spawns as **R6** with their own avatar appearance, and rebuilt `Workspace/DummyCombate` as **R6**.
- Authored **8 handcrafted R6 `KeyframeSequence`s** in `ReplicatedStorage/Assets/Animations/R6/` with real `KeyframeMarker`s (`SwingSFX`, `HitboxStart`, `HitboxEnd`, `CancelWindow`):
  - `UnarmedIdle` (calm traveler idle when `Puños` is unequipped)
  - `FistIdle` (orthodox martial arts stance when `Puños` is equipped)
  - `FistPunch1_Jab`, `FistPunch2_Cross`, `FistPunch3_Hook`, `FistPunch4_Uppercut`
  - `FistBlock` (tight crossed high double-arm guard) & `FistParry` (outward forearm deflect)

### Changed
- Added authoritative server + instant client **movement lock** in `CombatFSMService` and `CombatController`: `WalkSpeed = 0` & `Jump = 0` while `Attacking` or `Staggered`; `WalkSpeed = 5` & `Jump = 0` while `Blocking` or `Parrying`; clean restore to `16` when `Idle`/`Moving`/`Dashing`.
- Updated `CombatController` to seamlessly switch between `UnarmedIdle`, `FistIdle`, locomotion, 4-hit R6 punches, `FistBlock`, and `FistParry` via `KeyframeSequenceProvider:RegisterKeyframeSequence` (with cloud `AssetId` override ready in `WeaponData`).

### Fixed
- Resolved all 5 R15/combat feedback issues (see [[Bugs]]) and verified live R6 Playtest with 0 errors and visual screenshot verification of `FistIdle` and `FistBlock`.

---

## 2026-12-25 — Roblox Studio Combat Foundation & Equippable Fists (`Puños`)

### Added
- Built complete Vault-First modular combat foundation in Roblox Studio (`Models`, placeId `96548076970236`):
  - **Shared (`ReplicatedStorage`):** `SharedUtils/Janitor`, `SharedUtils/Signal`, `Data/CombatConstants`, `Data/WeaponData`, `Inputs/CombatContext` (`InputContext` with `PrimaryAttack`, `BlockParry`, `Dash`), `Remotes/CombatAction`, `CombatStateSync`, and `CombatVFX` (`UnreliableRemoteEvent`).
  - **Server (`ServerScriptService`):** `Bootstrap`, `Services/CombatFSMService`, `Services/CombatService` (`GetPartBoundsInBox` spatial hitboxes, `DotProduct` frontal Parry/Block, knockback, VFX broadcast), `Services/TrainingDummyService`.
  - **Client (`StarterPlayerScripts`):** `Bootstrap`, `Controllers/CombatController` (equip/unequip detection, `GetMarkerReachedSignal`, ~140 ms input buffering, dash-cancel, zero-lag prediction), `Controllers/VFXController` (3-phase impact sparks/rings, floating damage numbers, calibrated Hitstop 35/65 ms, directional camera shake), `Controllers/HUDController` (Artisanal Anti-"UI de IA" HUD with HP lag bar, Stamina, Posture, combo badge).
  - **Equippable Item (`StarterPack`):** `Puños` (`Tool`, `RequiresHandle = false`, zero scripts inside the Tool).
  - **5 Published R15 Animations** (`ReplicatedStorage/Assets/Animations/Fists/` + marker-annotated `KeyframeSequence` copies): `FistIdle` (`109481183158171`), `FistPunch1_Jab` (`130738675027268`), `FistPunch2_Cross` (`128265028374956`), `FistPunch3_Hook` (`74089084685160`), `FistPunch4_Uppercut` (`98216692436982`).
  - **Playtest Target:** R15 `DummyCombate` near `SpawnLocation` (tagged `TrainingDummy`, auto-heals after 4 s).

### Changed
- Updated [[Scripts Index]], [[Combat System]], [[00 Start Here]], and [[Bugs]] to document all live Studio scripts and animation assets.

### Fixed
- Fixed `HUDController` `hpLagFill` tuple cast bug and tightened Hit 3 → Hit 4 `MinInterval` in `WeaponData` (see [[Bugs]]); verified live Playtest with zero script errors.

---

## 2026-12-25 — Stylized Anime Redesign of `G16` & `G22`

### Changed
- Redesigned **G16 — Orbe del Corazón Glacial** (`glacial_heart_orb_anime.jpg`) and **G22 — Archibáculo Aguja de la Tempestad** (`tempest_spire_archstaff_anime.jpg`) into crisp 2D cel-shaded anime-fantasy 3-view turnaround sheets (removing photorealistic glass/metal rendering so they match the rest of the stylized *Frieren*-inspired weapon roster and low-poly Blender pipeline).
- Refined **G16 (`glacial_heart_orb_anime.jpg`)** to remove the top hanging ring/loop across all 3 views, finishing the top ring symmetrically with a matching diamond stud so it reads purely as a floating arcane orb.
- Updated embeds and visual descriptions in [[Weapons Catalog - Magic (25)]].

### Fixed
- *None*

---

## 2026-12-25 — Weapon Art Redesign (Anime-Fantasy 3-View Turnarounds from `ElInsomnio/Proyect_roblox`)

### Added
- Saved and archived reference repository `https://github.com/ElInsomnio/Proyect_roblox` inside `References/GitHub_Proyect_roblox/` and organized all **50 painted anime-fantasy 3-view weapon turnarounds** + **5 painted area moodboards** inside `References/ConceptArt/Weapons/` and `References/ConceptArt/Areas/`.
- Created structured breakdown note [[Ref - GitHub Proyect_roblox (Referencias de Armas y Arte Anime)]] analyzing the cel-shaded anime-fantasy style, 3-view Blender turnaround layout, *Weapon Mana Imbuement*, horizontal smithing longevity, and *Frieren* essence adaptations.

### Changed
- Replaced the previous basic SVG weapon cards with **50 unique painted 3-view turnaround `.jpg` references** across [[Weapons Catalog - Melee (25)]] (including 2 iconic Scythes: `M13` and `M25`, plus chain gauntlets, whip-blade, shield-maces, twin kris, sun lance, starfall claymore) and [[Weapons Catalog - Magic (25)]], adding a dedicated **Esencia Anime (*Toque Frieren*)** guide to every single weapon.
- Updated [[Weapon & UI Art Style Guide]], [[World Map & Regions]] (added 5 biome moodboards), [[Economy, Materials & Bestiary]], [[Systems Index]], [[References Index]], and [[00 Start Here]].

### Fixed
- *None*

### References Studied
- [ElInsomnio/Proyect_roblox](https://github.com/ElInsomnio/Proyect_roblox) → [[Ref - GitHub Proyect_roblox (Referencias de Armas y Arte Anime)]]

---

## 2026-12-25 — World Map (2 Regions), Economy, UI/Weapon Style & 50-Weapon Catalog

### Added
- Created [[World Map & Regions]] defining **El Continente de Aethelis** with **2 separate regions** (**Valenora** Lv. 1–30 and **Drakenvael** Lv. 30–65), 4 cities, 6 villages, biomes/lighting, dungeons, boss arenas, Mermaid travel graph, and illustrated map (`World_Map_Aethelis.svg`).
- Created [[Economy, Materials & Bestiary]] defining 6 rarity tiers (zero spins/gacha), 8 ores/minerals, 12 materials/drops, 12 enemy/boss archetypes, and 14 regional shops/forges.
- Created [[Weapon & UI Art Style Guide]] defining Melee vs. Magic visual direction and the artisanal Anti-"UI de IA" HUD/Grimoire system (`UI_Style_Concept.svg`).
- Created [[Weapons Catalog - Melee (25)]] (including **3 Scythes**: `M13`, `M19`, `M25`) and [[Weapons Catalog - Magic (25)]] — **50 original Frieren-inspired weapons**, each with rarity, visual description, exact acquisition source, 2 unique `[Z]`/`[X]` Blox Fruits-style skills, and an embedded reference image.
- Generated and verified **52 reference images** inside `References/ConceptArt/` (3 painted Nano Banana `.jpg` renders for `M03`/`M04`/`M05` + 49 bespoke illustrated `.svg` concept sheets for the World Map, UI Concept, and remaining 47 weapons after the AI image generator hit its HTTP 429 quota limit).

### Changed
- Updated [[Systems Index]], [[References Index]], and [[00 Start Here]] with direct links to all new design documents and concept art.

### Fixed
- *None*

---

## 2026-12-25 — Full Breakdown of `Academia_IA_Roblox_RPG` (49 Resources / 7 Modules)

### Added
- Copied full `Academia_IA_Roblox_RPG/` reference folder into `References/Academia_IA_Roblox_RPG/` so the Obsidian vault is self-contained.
- Created 8 structured Obsidian breakdown manuals in `References/` with Roblox technical breakdowns, checklists, verified documentation sources (`ProfileStore`, `Janitor`, `GoodSignal`, `WorldRoot` Spatial Queries, `UnreliableRemoteEvent`, `FlipbookLayout`, `GetMarkerReachedSignal`, `9-Slice`, `StreamingEnabled`, `BulkMoveTo`, `SurfaceAppearance`), and Takeaways for `[Game Name]`:
  - [[Ref - Manual Maestro y Reglas de Produccion IA]]
  - [[Ref - Mod 01 Arquitectura RPG y Luau]]
  - [[Ref - Mod 02 Sistema de Combate Fluido]]
  - [[Ref - Mod 03 Modelado 3D Blender para Roblox]]
  - [[Ref - Mod 04 UI Unica y Artesanal]]
  - [[Ref - Mod 05 VFX y Efectos Visuales]]
  - [[Ref - Mod 06 Animaciones y Game Feel]]
  - [[Ref - Mod 07 Mundos Estilizados Iluminacion y Optimizacion]]
- Added [[3D Assets & Animation Pipeline]] and [[VFX System]] to `Systems/` so all 7 modules map 1:1 to vault systems.

### Changed
- Updated [[References Index]], [[Systems Index]], [[Scripts Index]], and all 5 prior `Systems/` notes with mandatory `[[links]]` to their corresponding `References/` manuals and non-negotiable standards.
- Reinforced the **Mandatory Vault-First Rule** in [[00 Start Here]] and workspace `AGENTS.md` so no code, UI, 3D asset, animation, VFX, or map is created without consulting the vault first.

### Fixed
- *None*

### References Studied
- `Academia_IA_Roblox_RPG` (all 7 modules, 49 verified YouTube videos/playlists, `PROMPT_ENTRENAMIENTO_IA.md`, `urls_directas_para_ia.txt`, `videos_dataset.json`)

---

## 2026-12-25 — Initial Game Concept & Core Systems

### Added
- Documented the core game idea in [[Game Idea]]: a Roblox Action RPG inspired by *Frieren: Beyond Journey's End* featuring world travel, class leveling, fluid and balanced melee + magic combat, free race selection, and zero spin/clan RNG (pure level and skill progression).
- Created 5 starter system notes linked from [[Systems Index]]:
  - [[Combat System]]
  - [[Race System]]
  - [[Class & Progression System]]
  - [[World & Exploration System]]
  - [[UI & HUD System]]

### Changed
- Updated [[00 Start Here]] with the game summary, completed tasks, and next steps (ready to ingest upcoming weapon, UI, animation, 3D modeling, VFX, and Roblox Studio references).

### Fixed
- *None*

---

## 2026-12-25 — Vault Setup

### Added
- Created project folder `Untitled Game` inside the existing Obsidian vault.
- Created core notes: [[00 Start Here]], [[Game Idea]], [[Bugs]], [[Changelog]], and top-level [[Inbox]].
- Created subfolders and index/templates: [[Systems Index]] (`Systems/`), [[Scripts Index]] (`Scripts/`), and [[References Index]] (`References/`).
- Added permanent assistant workflow rules to [[00 Start Here]].

### Changed
- *None*

### Fixed
- *None*

---

## Session Entry Template

```markdown
## YYYY-MM-DD — [Short Session Summary]

### Added
- 

### Changed
- 

### Fixed
- (Reference any resolved entries in [[Bugs]])

### References Studied
- (Link any new notes in [[References Index]])
```
