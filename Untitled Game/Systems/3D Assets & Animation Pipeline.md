# 3D Assets & Animation Pipeline

> Back to: [[Systems Index]] | [[00 Start Here]] | [[Game Idea]]
> Mandatory References: [[Ref - Mod 03 Modelado 3D Blender para Roblox]] | [[Ref - Mod 06 Animaciones y Game Feel]] | [[Ref - Lista Ampliada Combate y Animaciones (Deep-Dive)]] | [[Ref - Animaciones Bloque 2 (Especializacion, Procedural y Cinematica)]] | [[Ref - Manual Maestro y Reglas de Produccion IA]]
> Related Systems: [[Combat System]] | [[Race System]] | [[World & Exploration System]] | [[VFX System]]

## Purpose
Definir el pipeline estándar para modelar, texturizar, riggear, animar y exportar armas, personajes/razas, enemigos y props desde **Blender** / **Moon Animator** hacia **Roblox Studio** manteniendo estética estilizada tipo *Frieren* y 60 FPS.

## Normas Obligatorias (Antes de modelar o animar)
1. **Silueta primero y presupuesto poligonal:** Armas 500–2,500 tris; personajes/enemigos 2,000–5,000 tris; nunca superar el límite duro de 20,000 tris por `MeshPart`.
2. **Exportación limpia desde Blender:** Aplicar transformaciones (`Ctrl + A` → Scale/Rotation), recalcular normales hacia afuera y ubicar el **origen/pivote exactamente en el punto de agarre (empuñadura)** de cada arma.
3. **Texturizado con personalidad:** Usar texturas *hand-painted*, paletas UV estilizadas o `SurfaceAppearance` PBR (nunca plástico liso sin variación).
4. **Animación con peso real:** Toda acción nace de piernas, cadera y torso (nunca solo brazos), con fases claras de **Anticipación → Impacto → Follow-Through**.
5. **Markers y Hitstop obligatorios:** Todas las animaciones de combate llevan *Animation Markers* (`HitboxStart`, `HitboxEnd`, `SwingSFX`, `CastCharge`, `CastRelease`, `CancelWindow`) conectados vía `GetMarkerReachedSignal`, más Hitstop calibrado (`35 ms` M1 / `65 ms` M2 y Parry).
6. **Escala estricta de `AnimationPriority` (Cero bugs de Weighted Blending — Bloque 2):**
   - `Idle` (`Idle`) → `Walk/Run/Jump/Land` (`Movement`) → `Block/Dash` (`Action`) → `M1/M2/SpellCast` (`Action2`) → `Parry/HitReaction/GuardBreak` (`Action3`) → `Finisher/Ultimate/Death` (`Action4`).
7. **Capas Procedurales & Rigs No-Humanoides:** Usar `AnimationController` + `Animator` para monstruos/jefes custom, y capas ligeras en cliente (`IKControl`, inclinación de torso al correr, giro de cabeza/báculo hacia la cámara).

## Banco de Pruebas en Roblox Studio (`Workspace/DummyAnimaciones`)
- **Ubicación en Studio:** `Workspace/DummyAnimaciones/AnimSaves` (listo para abrir y editar directamente en el *Animation Clip Editor* / *Moon Animator*) + espejo en `ReplicatedStorage/Assets/Animations/R6_Showcase/`.
- **6 Animaciones R6 de Prueba implementadas** (interactivas con tecla **`E`** o ciclo automático):
  1. `Test_1_ComboFists_Fluid` (`Action2`) — Combo encadenado continuo de 4 golpes con *Overlapping Action*.
  2. `Test_2_Heavy2H_Greatsword_Cleave` (`Action2`) — Tajo pesado a dos manos con masa, carga lenta y arrastre.
  3. `Test_3_Magic_Cast_Frieren` (`Action2`) — Conjuro mágico estilo *Frieren* (`CastCharge` → `CastRelease` → `CastRecovery`).
  4. `Test_4_Victim_HitAndGuardBreak` (`Action3`) — Reacción de impacto (*Victim Animation*) + *Guard Break* (también conectado a `DummyCombate` al recibir puñetazos).
  5. `Test_5_Dash_Directional` (`Action`) — Dash anime bajo con inclinación frontal y frenado limpio.
  6. `Test_6_Jump_and_HeavyLanding` (`Movement`) — Salto completo de 4 fases con aterrizaje pesado con absorción de rodillas.

## Modelos 3D Producidos en Blender (Listos para Animar y Exportar a Roblox)

Creados en escala exacta R6 (`1 unidad Blender = 1 Roblox stud`, junto a `R6IK_1.blend`), con `0 ngons`, `0 non-manifold`, `0 vértices sin peso`, UVs desempaquetados (`Smart UV Project`), `Scale = (1, 1, 1)` y origen exacto en la empuñadura:

1. **`M13_Guadana_Media_Luna`** (*Guadaña de Guerra de la Media Luna* — [[Weapons Catalog - Melee (25)]]):
   - **Colección:** `M13_Guadana_Media_Luna` | **Malla:** `M13_Guadana_Media_Luna` (~2,238 tris) | **Rig:** `Rig_M13_Guadana` (7 huesos).
   - **Huesos animables:** `Root_Grip` (empuñadura) + cadenas secundarias articuladas `Chain_Front_1..3` y `Chain_Back_1..3`.
   - **Constraints pre-configurados en `Root_Grip`:** `Snap_ManoDerecha_Agarre2` (`Armature -> Agarre2`) y `Snap_ManoIzquierda_Agarre1` (`Armature -> Agarre1`) en `influence = 0.0` (subir a `1.0` en Pose Mode para engancharla directo a la mano o cambiar de mano al animar).
   - **Exportación Roblox Studio:** `Exports/M13_Guadana_Media_Luna.glb` → **Asset ID `98725639984341`** (Group `4289771`), insertada en `Models` (`Workspace/M13_Guadana_Media_Luna`, `6.80` studs, 6 `MeshPart`s coloreados + `Metal`/`Fabric`/`Neon` + `AnimationController` + 7 `Bone`s).
2. **`G20_Archibaculo_Anillos_Lunares`** (*Archibáculo de Anillos Lunares* — [[Weapons Catalog - Magic (25)]]):
   - **Colección:** `G20_Archibaculo_Anillos_Lunares` | **Malla:** `G20_Archibaculo_Anillos_Lunares` (~1,764 tris) | **Rig:** `Rig_G20_Archibaculo` (4 huesos).
   - **Huesos animables:** `Root_Grip` (empuñadura) + `Outer_Ring` (anillo giroscópico exterior) + `Inner_Ring` (anillo interior inclinable/giratorio) + `Crystal_Core` (cristal flotante bicolor rubí-zafiro).
   - **Constraints pre-configurados en `Root_Grip`:** `Snap_ManoDerecha_Agarre2` y `Snap_ManoIzquierda_Agarre1` en `influence = 0.0`.
   - **Exportación Roblox Studio:** `Exports/G20_Archibaculo_Anillos_Lunares.glb` → **Asset ID `70616769575710`** (Group `4289771`), insertado en `Models` (`Workspace/G20_Archibaculo_Anillos_Lunares`, `6.81` studs, 6 `MeshPart`s coloreados + `Wood`/`Fabric`/`Metal`/`Neon` + `AnimationController` + 4 `Bone`s).

## Open Questions / TODO
- [ ] Definir convención exacta de escala y orientación frontal para todas las armas (espadas, hachas, báculos, grimorios)
- [ ] Crear lista de animaciones MVP (locomoción + combo M1 melee + casteo mágico + bloqueo/parry + dash)
- [ ] Estandarizar accesorios 3D por raza para [[Race System]]
