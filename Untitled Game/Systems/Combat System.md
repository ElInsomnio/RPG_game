# Combat System

> Back to: [[Systems Index]] | [[00 Start Here]] | [[Game Idea]]
> Mandatory References: [[Ref - Mod 02 Sistema de Combate Fluido]] | [[Ref - Mod 06 Animaciones y Game Feel]] | [[Ref - Mod 05 VFX y Efectos Visuales]] | [[Ref - Manual Maestro y Reglas de Produccion IA]]
> Related Scripts: [[Scripts Index]]
> Related Systems: [[3D Assets & Animation Pipeline]] | [[VFX System]] | [[UI & HUD System]]
> Design Docs: [[Weapon & UI Art Style Guide]] | [[Weapons Catalog - Melee (25)]] | [[Weapons Catalog - Magic (25)]] | [[Economy, Materials & Bestiary]]

## Purpose
Ofrecer un sistema de combate **fluido, responsivo y balanceado** donde tanto las **armas cuerpo a cuerpo (melee)** como las **armas mágicas / hechizos** sean igual de viables, divertidas y dependientes de la habilidad del jugador.

## Player Experience & Mechanics
- **Pilares del combate:**
  - Fluidez en movimiento, combos, cancelaciones/esquives y transiciones de animación.
  - Balance real entre melee (alcance corto, presión, movilidad/defensa) y magia (alcance medio/largo, control de zona, tiempos de casteo/maná, defensas mágicas como barreras).
  - Cero ventaja por RNG de clanes: gana quien mejor posiciona, mide tiempos y domina su kit.
- **Elementos a definir con referencias:**
  - Armas cuerpo a cuerpo (espadas, hachas, lanzas, etc.)
  - Armas mágicas (báculos, varitas, grimorios, magia ofensiva y defensiva)
  - Animaciones de combate, esquive/parry/bloqueo y VFX de impacto/hechizos

## Roblox Architecture
- **FSM Obligatoria:** `Idle`, `Moving`, `Attacking`, `Casting`, `Blocking`, `Parrying`, `Dashing`, `Staggered`, `Dead`. Prohibido ejecutar acciones sin validar transición.
- **Hitboxes Espaciales (PROHIBIDO `.Touched`):** `Workspace:GetPartBoundsInBox()` / `BlockCast()` / `SphereCast()` con `OverlapParams` y `DotProduct` para Parry/Block frontal.
- **Server (`ServerScriptService`):** Validación autoritativa de FSM, daño, hitboxes, ángulo (`DotProduct`), cooldowns, postura y maná; replicación de VFX mediante `UnreliableRemoteEvent` (< 1 KB).
- **Client (`StarterPlayerScripts` / `StarterGui`):** Predicción inmediata (animación, SFX, runas locales), *Input Buffering* (~120 ms), sincronización por `AnimationTrack:GetMarkerReachedSignal(...)` (prohibido `task.wait` a ciegas), Hitstop (`35 ms` M1 / `65 ms` M2 y Parry), camera shake y limpieza con `Janitor`.
- **Shared (`ReplicatedStorage`):** `WeaponData`, `SpellData`, `RemoteEvents` / `UnreliableRemoteEvent`, armas equipadas vía `Motor6D`.

## Data & Persistence
- Armas equipadas, habilidades desbloqueadas y ranuras de acceso rápido (DataStore).

## Open Questions / TODO
- [x] Implementar base de combate **R6** en Roblox Studio (`R6AvatarService`, `Bootstrap`, `Janitor`, `Signal`, FSM autoritativa con bloqueo de movimiento al atacar/bloquear, hitboxes `GetPartBoundsInBox`, `DotProduct` Parry/Bloqueo, Dash con i-frames, Input Action System, Hitstop 35/65 ms y VFX cliente vía `UnreliableRemoteEvent`)
- [x] Crear objeto equipable/desequipable `Puños` (`StarterPack/Puños`, cero scripts dentro del Tool) + **8 animaciones R6 artesanales** (`UnarmedIdle`, `FistIdle`, `FistPunch1–4`, `FistBlock`, `FistParry` con `KeyframeMarker`s reales) + `DummyCombate` **R6** en `Workspace`
- [ ] Añadir sonidos (Audio API `AudioPlayer`/`AudioEmitter`) de golpes, swing y Parry metálico/seco
- [ ] Implementar primera arma melee con malla 3D (`M01`) y primer báculo mágico (`G01`) con habilidades `[Z]`/`[X]` y barrera hexagonal
