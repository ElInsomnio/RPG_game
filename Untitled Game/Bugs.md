# Bugs — [Game Name]

> Back to: [[00 Start Here]] | Related: [[Changelog]] | [[Scripts Index]] | [[Systems Index]]

---

## Open Bugs

### Critical / Blocker
*None logged yet.*

### Major
*None logged yet.*

### Minor / Polish
*None logged yet.*

---

## Investigating
*None currently under investigation.*

---

## Fixed Bugs
*Move resolved bugs here and note the date/session in [[Changelog]].*

- **HUDController `hpLagFill` nil en `TweenService:Create`** — `Severity: Major` *(Fixed 2026-12-25)*
  - **System / Script:** [[UI & HUD System]] / `StarterPlayerScripts/Controllers/HUDController`
  - **Cause:** Casting `makeBar(...) :: any` descartaba el segundo valor de retorno (`lag`), dejando `hpLagFill = nil`.
  - **Fix:** Capturar ambos valores de retorno en variables locales antes de asignar `hpFill` y `hpLagFill`. Verificado sin errores en Playtest.
- **Intervalo mínimo de Golpe 4 (`M1_4`) ligeramente alto respecto al *CancelWindow* del Golpe 3** — `Severity: Minor` *(Fixed 2026-12-25)*
  - **System / Script:** [[Combat System]] / `ReplicatedStorage/Data/WeaponData`
  - **Fix:** Reducido `MinInterval` de Hit 4 de `0.48s` a `0.32s` y `TotalDuration` de Hit 3 a `0.44s` para encadenamiento fluido del combo completo de 4 golpes.
- **Rig R15 / Animaciones R15 imprecisas, movimiento libre al atacar, falta de `UnarmedIdle` y falta de animación de bloqueo** — `Severity: Major` *(Fixed 2026-12-25)*
  - **System / Script:** [[Combat System]] / `R6AvatarService`, `CombatFSMService`, `CombatController`, `Assets/Animations/R6`
  - **Fix:** Convertido el juego y `DummyCombate` a **R6** (`R6AvatarService` con `Enum.GameAvatarType.R6`), creadas 8 animaciones R6 hechas a medida (`UnarmedIdle`, `FistIdle`, `FistPunch1–4`, `FistBlock`, `FistParry`) con rotación `YXZ` verificada visualmente, y añadido bloqueo estricto de movimiento (`WalkSpeed = 0` / `Jump = 0` al atacar o estar en Stagger; `WalkSpeed = 5` al bloquear).

---

## Bug Entry Template

```markdown
- **[Short Title]** — `Severity: Critical | Major | Minor`
  - **System / Script:** [[Related System]] / [[Related Script]]
  - **Repro Steps:** 1. ... 2. ...
  - **Expected:** ...
  - **Actual:** ...
  - **Notes / Fix:** ...
```
