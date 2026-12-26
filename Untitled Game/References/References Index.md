# References Index — [Game Name]

> Back to: [[00 Start Here]] | Related: [[Game Idea]] | [[Systems Index]] | [[Scripts Index]]

Todas las referencias guardadas (imágenes, videos, cursos, links y desgloses técnicos para Roblox) viven dentro de `References/`.

---

## Biblioteca Principal: `Academia_IA_Roblox_RPG` (49 Videos / 7 Módulos)

Archivos fuente preservados en `References/Academia_IA_Roblox_RPG/`.

- **Manual Maestro y Reglas Globales:**
  - [[Ref - Manual Maestro y Reglas de Produccion IA]] — Mapa de consulta obligatoria, orden de producción, lista negra de anti-patrones y checklist de auditoría.
- **Desglose por Módulos:**
  1. [[Ref - Mod 01 Arquitectura RPG y Luau]] — Arquitectura modular Cliente–Servidor, `ProfileStore`, `Janitor`/`Signal`, `DotProduct`, `RunService` → [[Class & Progression System]], [[Scripts Index]]
  2. [[Ref - Mod 02 Sistema de Combate Fluido]] — FSM, M1/M2, Parry, Blocking, Postura, Input Buffer, hitboxes espaciales (cero `.Touched`) → [[Combat System]]
  3. [[Ref - Mod 03 Modelado 3D Blender para Roblox]] — Personajes low-poly estilizados, armas RPG, paletas UV/hand-painted, rigging y exportación FBX/GLB → [[3D Assets & Animation Pipeline]], [[Race System]]
  4. [[Ref - Mod 04 UI Unica y Artesanal]] — UX de HUD/inventarios, Figma/Photoshop, `9-Slice`, `TweenService` y **Manifiesto Anti-"UI de IA"** → [[UI & HUD System]]
  5. [[Ref - Mod 05 VFX y Efectos Visuales]] — `ParticleEmitter`, Flipbooks, Beams, Trails, Blender Mesh VFX y 3 fases en cliente vía `UnreliableRemoteEvent` → [[VFX System]], [[Combat System]]
  6. [[Ref - Mod 06 Animaciones y Game Feel]] — Blender/Moon Animator, Anticipación/Peso/Follow-Through, `GetMarkerReachedSignal` y técnicas de **Hitstop** → [[3D Assets & Animation Pipeline]], [[Combat System]]
  7. [[Ref - Mod 07 Mundos Estilizados Iluminacion y Optimizacion]] — Greyboxing, terreno estilizado, `Lighting`/`Atmosphere`, `StreamingEnabled`, `BulkMoveTo` y MicroProfiler → [[World & Exploration System]]

---

## Biblioteca Deep-Dive: `Academia_IA_Combate_y_Animaciones` (108 Videos / 18 Sub-módulos)

Archivos fuente archivados dentro de la vault en `References/Academia_IA_Combate_y_Animaciones/` (con listas directas de URLs y dataset JSON).

- [[Ref - Lista Ampliada Combate y Animaciones (Deep-Dive)]] — **Bloque 1 (64 recursos):** **Sistema de Combate** (37 recursos: FSM, Input Buffer, Parry/Postura/Guard Break, Dash/Ragdoll, Spatial Query/`Shapecast` + Lag Compensation, Magia/Proyectiles Raycast, `Motor6D`, combos aéreos e IA de Jefes/NPCs) y **Animaciones & Game Feel Base** (27 recursos: Blender IK/Graph Editor, espadas/puños/tools `Motor6D`, locomoción/idle/reacciones de víctima, *Smear Frames*, `GetMarkerReachedSignal`, Impact Frames e Hitstop) → [[Combat System]], [[3D Assets & Animation Pipeline]], [[VFX System]]
- [[Ref - Animaciones Bloque 2 (Especializacion, Procedural y Cinematica)]] — **Bloque 2 de Animaciones (44 recursos nuevos, cero duplicados):** Armas pesadas 2H (espadones/guadañas/lanzas), magia/báculos/orbes catalizadores, saltos/aterrizajes, rigs custom de monstruos/jefes (`AnimationController`), animación procedural e `IKControl` en Luau, cámaras/cutscenes y *finishers* de 2 rigs, arcos/Motion Paths/capas-cabello y scripting avanzado (`AnimationPriority`, *blending* y script `Animate`) → [[3D Assets & Animation Pipeline]], [[Combat System]], [[Scripts Index]]

---

## Referencias de Arte, Armas y Biomas (`ElInsomnio/Proyect_roblox` + `ConceptArt/`)

- **Estudio y Desglose del Repositorio GitHub:**
  - [[Ref - GitHub Proyect_roblox (Referencias de Armas y Arte Anime)]] — Análisis completo del estilo cel-shaded anime-fantasía, turnarounds 3-vistas para Blender, *Weapon Mana Imbuement* y adaptación con esencia *Frieren*.
- **Arte Conceptual del Proyecto (`References/ConceptArt/` — 57 Imágenes):**
  - **Mapa del Mundo:** `World_Map_Aethelis.svg` + **5 paisajes anime** (`ConceptArt/Areas/*.jpg`) → embebidos en [[World Map & Regions]]
  - **Concepto de UI Artesanal (Anti-"UI de IA"):** `UI_Style_Concept.svg` → embebido en [[Weapon & UI Art Style Guide]]
  - **50 Láminas Turnaround 3-Vistas de Armas (`ConceptArt/Weapons/*.jpg`):** 25 Melee (incl. 2 guadañas) + 25 Mágicas pintadas en estilo fantasía-anime listas para Blender → embebidas en [[Weapons Catalog - Melee (25)]] y [[Weapons Catalog - Magic (25)]].

---

## Otras Referencias Visuales / Clips (Próximas)

*Aquí se añadirán enlaces a notas individuales cuando envíes referencias específicas de armas, UI, animaciones, VFX o clips de inspiración.*

---

## Reference Note Template

```markdown
# Ref — [Short Descriptive Title]

> Back to: [[References Index]] | [[00 Start Here]]
> Related Systems: [[Systems Index]]

- **Date Added:** YYYY-MM-DD
- **Source / Link:** [URL or saved file `![[filename]]`]
- **Origin / Game:** *Identified game, creator, or source*
- **Tags:** `#reference` `#ui` `#mechanics` `#style`

## What's In It
*Objective description of the image, video, or link.*

## Study & Roblox Breakdown
- **Mechanics:** *How the gameplay or interaction works*
- **UI:** *HUD elements, menus, feedback, animations*
- **Layout:** *Level/screen composition, spacing, readability*
- **Style:** *Colors, lighting, materials, VFX, audio cues*
- **Scripting Ideas (Luau / Roblox):** *Services, client-server split, tweens, modules, physics, etc.*

## Research & Sources
*Findings on anything unfamiliar (source game, standard implementation techniques, DevForum / docs references).*
- [Source Title](https://example.com) — *Key finding*

## Takeaways for [Game Name]
- *Concrete things we should adopt, adapt, or avoid for our game*
```
