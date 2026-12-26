# Scripts Index — [Game Name]

> Back to: [[00 Start Here]] | Mandatory Reference: [[Ref - Mod 01 Arquitectura RPG y Luau]] | [[Ref - Manual Maestro y Reglas de Produccion IA]]
> Related Systems: [[Systems Index]] | [[Bugs]] | [[Changelog]]

Track Luau scripts, ModuleScripts, Roblox service placement, and architecture notes inside `Scripts/`.

> [!IMPORTANT]
> **Estándar Obligatorio de Ingeniería Luau:**
> - Usar `--!strict` (cuando aplique) y **solo** `task.wait`, `task.spawn`, `task.delay` (prohibido `wait()`/`spawn()`).
> - **Single-Script / Bootstrap Architecture:** Cero scripts sueltos dentro de `Tools` o `Workspace`.
> - Limpieza obligatoria con `Janitor` y eventos internos con `Signal` (`GoodSignal`).
> - Persistencia exclusiva en servidor mediante `ProfileStore` (*Session Locking*).
> - Hitboxes con `GetPartBoundsInBox` / `BlockCast` / `SphereCast` + `OverlapParams` (prohibido `.Touched`).
> - Sincronizar ataques y hechizos con `AnimationTrack:GetMarkerReachedSignal(...)` (prohibido `task.wait` arbitrario).

---

## Script Map (By Roblox Service)

### `ServerScriptService`
- **[Implementado]** `Bootstrap` (`Script`) — Punto único de arranque del servidor (inicia `R6AvatarService`, `CombatFSMService`, `CombatService`, `TrainingDummyService`).
- **[Implementado]** `Services/R6AvatarService` (`ModuleScript`) — Fuerza el spawn de todos los jugadores en rig **R6** (`LoadCharacterWithAvatarRulesAsync` con `Enum.GameAvatarType.R6`), preservando su avatar y gestionando respawn automático.
- **[Implementado]** `Services/CombatFSMService` (`ModuleScript`) — FSM autoritativa (`Idle`, `Moving`, `Attacking`, `Casting`, `Blocking`, `Parrying`, `Dashing`, `Staggered`, `Dead`), detección autoritativa de `Tool` equipado (`WeaponId`), **bloqueo de movimiento por estado** (`WalkSpeed = 0` / `Jump = 0` al atacar o estar aturdido; `WalkSpeed = 5` al bloquear/parry), Stamina, Postura, Anti-Stunlock y `Janitor`.
- **[Implementado]** `Services/CombatService` (`ModuleScript`) — Combate autoritativo con `workspace:GetPartBoundsInBox` + `OverlapParams` (cero `.Touched`), validación frontal de Parry/Bloqueo con `DotProduct`, knockback con `LinearVelocity`, y emisión de VFX a clientes cercanos vía `UnreliableRemoteEvent`.
- **[Implementado]** `Services/TrainingDummyService` (`ModuleScript`) — Registra modelos etiquetados `TrainingDummy` (`DummyCombate` **R6** en `Workspace`) y restaura su vida tras 4 s fuera de combate.
- *(Planificado)* `Services/DataService` — Integración `ProfileStore` (Race, Class, Level, XP, Inventory, Equipment — sin spins/clanes).

### `ReplicatedStorage`
- **[Implementado]** `SharedUtils/Janitor` (`ModuleScript`) — Gestor `--!strict` de ciclo de vida y limpieza de conexiones/instancias.
- **[Implementado]** `SharedUtils/Signal` (`ModuleScript`) — Señales puras en Luau con `task.spawn` (patrón `GoodSignal`).
- **[Implementado]** `Data/CombatConstants` (`ModuleScript`) — Estados FSM, tabla de transiciones válidas, constantes de Parry/Dash/Hitstop (`35 ms` / `65 ms`) y Anti-Stunlock.
- **[Implementado]** `Data/WeaponData` (`ModuleScript`) — Tabla extensible de armas **R6** (inicia con `Fists` / `Puños`: `UnarmedIdle`, `FistIdle`, `FistBlock`, `FistParry` y combo M1 de 4 golpes con soporte para `KeyframeSequence` local y `AssetId` publicado).
- **[Implementado]** `Inputs/CombatContext` (`InputContext`) — Moderno Input Action System de Roblox (`PrimaryAttack` Click Izq/R2, `BlockParry` F/L1, `Dash` Q/B), activado automáticamente al equipar un arma.
- **[Implementado]** `Remotes/` — `CombatAction` (`RemoteEvent`), `CombatStateSync` (`RemoteEvent`), `CombatVFX` (`UnreliableRemoteEvent`).
- **[Implementado]** `Assets/Animations/R6/` — **8 `KeyframeSequence` R6 hechas a medida** (con `KeyframeMarker`s reales `SwingSFX`, `HitboxStart`, `HitboxEnd`, `CancelWindow`):
  - `UnarmedIdle` (loop 2.2 s, idle relajado sin puños equipados)
  - `FistIdle` (loop 1.2 s, guardia ortodoxa con puños equipados)
  - `FistPunch1_Jab` (0.38 s), `FistPunch2_Cross` (0.40 s), `FistPunch3_Hook` (0.42 s), `FistPunch4_Uppercut` (0.60 s)
  - `FistBlock` (loop 0.90 s, guardia doble cruzada frente a rostro/pecho)
  - `FistParry` (0.26 s, desvío rápido al lograr Parry)

- **[Implementado]** `Assets/Animations/R6_Showcase/` y `Workspace/DummyAnimaciones/AnimSaves/` — 6 animaciones R6 de prueba (`Test_1_ComboFists_Fluid`, `Test_2_Heavy2H_Greatsword_Cleave`, `Test_3_Magic_Cast_Frieren`, `Test_4_Victim_HitAndGuardBreak`, `Test_5_Dash_Directional`, `Test_6_Jump_and_HeavyLanding`).

### `StarterPack`
- **[Implementado]** `Puños` (`Tool`, `RequiresHandle = false`, `ManualActivationOnly = true`, atributos `WeaponId = "Fists"`, `WeaponCategory = "Melee"`) — Objeto equipable/desequipable separado con **cero scripts dentro del Tool**.

### `StarterPlayerScripts` / `StarterCharacterScripts`
- **[Implementado]** `Bootstrap` (`LocalScript`) — Punto único de arranque del cliente.
- **[Implementado]** `Controllers/CombatController` (`ModuleScript`) — Equip/Unequip de `Puños`, reproducción de `FistIdle` + combo M1 de 4 golpes con predicción instantánea, `GetMarkerReachedSignal`, *Input Buffering* (`~140 ms`), *Dash-Cancel* y limpieza con `Janitor`.
- **[Implementado]** `Controllers/VFXController` (`ModuleScript`) — Renderizado 100% cliente de impactos, chispas, anillos expansivos, números de daño flotantes, **Hitstop** (`AdjustSpeed(0.05)` 35 ms / 65 ms) y *camera shake* direccional.
- **[Implementado]** `Controllers/HUDController` (`ModuleScript`) — HUD artesanal Anti-"UI de IA" (pizarra `#23272E`, latón `#C4A259`, pergamino `#EFE5D1`, barra de vida con *lag bar*, Stamina, Postura y contador de combo).
- **[Implementado]** `Controllers/ShowcaseDummyController` (`ModuleScript`) — Reproduce en vivo las 6 animaciones de prueba en `Workspace/DummyAnimaciones` (ciclo automático + tecla **`E`** por `ProximityPrompt`) y dispara *Victim Hit Reactions* en `DummyCombate` al recibir golpes.

---

## Script Note Template

```markdown
# [Script Name]

> Back to: [[Scripts Index]] | [[00 Start Here]]
> System: [[Related System]]
> Mandatory Reference: [[Ref - Mod 01 Arquitectura RPG y Luau]]

- **Type:** `Script` | `LocalScript` | `ModuleScript`
- **Location in Explorer:** `e.g., ReplicatedStorage/Data/...`
- **Dependencies:** *Janitor, GoodSignal, ProfileStore, etc.*

## Responsibilities
- 

## Public API / Events
- 

## Notes / Edge Cases
- 
```
