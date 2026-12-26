# Systems Index — [Game Name]

> Back to: [[00 Start Here]] | Related: [[Game Idea]] | [[Scripts Index]] | [[References Index]] | [[Ref - Manual Maestro y Reglas de Produccion IA]]

> [!IMPORTANT]
> **Regla Vault-First:** Antes de programar, modelar, animar o diseñar cualquier sistema de esta lista, revisa primero su nota en `Systems/` y los manuales obligatorios en `References/`.

---

## Systems & Pipelines Map

| Sistema / Pipeline | Descripción | Referencias Obligatorias |
| :--- | :--- | :--- |
| [[Combat System]] | Combate fluido y balanceado melee vs. magia (FSM, hitboxes espaciales, Parry, Postura, Input Buffer) | [[Ref - Mod 02 Sistema de Combate Fluido]], [[Ref - Mod 06 Animaciones y Game Feel]], [[Ref - Mod 05 VFX y Efectos Visuales]] |
| [[Class & Progression System]] | Personaje, niveles, clases, habilidades, inventario y persistencia (`ProfileStore` + `Janitor`/`Signal`) | [[Ref - Mod 01 Arquitectura RPG y Luau]], [[Ref - Mod 04 UI Unica y Artesanal]] |
| [[Race System]] | Selección libre de raza sin spins, apellidos ni clanes gacha | [[Ref - Mod 01 Arquitectura RPG y Luau]], [[Ref - Mod 03 Modelado 3D Blender para Roblox]], [[Ref - Mod 04 UI Unica y Artesanal]] |
| [[UI & HUD System]] | HUD limpio, grimorio/menús artesanales (Anti-"UI de IA"), `9-Slice` y `TweenService` | [[Ref - Mod 04 UI Unica y Artesanal]], [[Ref - Mod 01 Arquitectura RPG y Luau]] |
| [[VFX System]] | Partículas, Flipbooks, Beams, Trails y Mesh VFX en cliente vía `UnreliableRemoteEvent` | [[Ref - Mod 05 VFX y Efectos Visuales]] |
| [[3D Assets & Animation Pipeline]] | Modelado Blender, rigging, exportación, animaciones, Markers e Hitstop | [[Ref - Mod 03 Modelado 3D Blender para Roblox]], [[Ref - Mod 06 Animaciones y Game Feel]] |
| [[World & Exploration System]] | Viaje por el mundo estilo *Frieren*, greyboxing, terreno estilizado, `Lighting` y optimización | [[Ref - Mod 07 Mundos Estilizados Iluminacion y Optimizacion]] |

### Documentos de Diseño de Mundo, Economía y Catálogo de 50 Armas
- [[World Map & Regions]] — Mapa ilustrado de **Aethelis** con **2 regiones separadas** (*Valenora* Nv. 1–30 y *Drakenvael* Nv. 30–65), 4 ciudades, 6 aldeas, mazmorras y jefes
- [[Economy, Materials & Bestiary]] — 6 rarezas (cero spins), 8 minerales, 12 materiales, 12 enemigos/jefes y directorio de tiendas/forjas en ambas regiones
- [[Weapon & UI Art Style Guide]] — Dirección de arte de armas + UI artesanal Anti-"UI de IA" (paleta, tipografía, HUD + Grimorio)
- [[Weapons Catalog - Melee (25)]] — 25 armas cuerpo a cuerpo (incl. **2 guadañas icónicas**: `M13` y `M25`) con láminas turnaround 3-vistas estilo anime-fantasía, rareza, obtención y 2 habilidades únicas (`[Z]`/`[X]`)
- [[Weapons Catalog - Magic (25)]] — 25 armas mágicas (báculos, archibáculos, varitas, grimorios, talismanes, orbes y astrolabios) con láminas turnaround 3-vistas estilo anime-fantasía, rareza, obtención y 2 habilidades únicas (`[Z]`/`[X]`)

---

## System Note Template

```markdown
# [System Name]

> Back to: [[Systems Index]] | [[00 Start Here]]
> Mandatory References: [[Ref - ...]]
> Related Scripts: [[Scripts Index]]

## Purpose
*What does this system do and why does it exist?*

## Player Experience & Mechanics
- *Rules, states, edge cases, feel*

## Roblox Architecture
- **Server (`ServerScriptService`):** *Authoritative logic, validation, state*
- **Client (`StarterPlayerScripts` / `StarterGui`):** *Input, visuals, prediction, UI*
- **Shared (`ReplicatedStorage`):** *RemoteEvents, RemoteFunctions, Modules, Configs*

## Data & Persistence
- *Does this save to ProfileStore? What schema?*

## Open Questions / TODO
- [ ] 
```
