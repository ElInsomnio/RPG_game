# Ref — Animaciones Bloque 2: Especialización, Procedural, Cinemática y Luau Avanzado (44 Recursos)

> Back to: [[References Index]] | [[Ref - Manual Maestro y Reglas de Produccion IA]] | [[00 Start Here]]
> Expands: [[Ref - Mod 06 Animaciones y Game Feel]] | [[Ref - Lista Ampliada Combate y Animaciones (Deep-Dive)]]
> Related Systems: [[3D Assets & Animation Pipeline]] | [[Combat System]] | [[VFX System]] | [[Scripts Index]]

- **Date Added:** 2026-12-25
- **Source Files:** `C:\Users\Esteban\Documents\Game\Academia_IA_Combate_y_Animaciones\03_Animaciones_Bloque_2_Especializacion_y_Procedural.md` & `urls_animaciones_bloque_2_para_ia.txt`
- **Total Resources:** **44 videos nuevos y únicos verificados de YouTube** (cero duplicados con el Bloque 1 ni con Combate; suma total del eje de Animaciones: **71 recursos**)
- **Tags:** `#reference` `#animation` `#heavy-weapons` `#magic-casting` `#custom-rigs` `#ikcontrol` `#procedural` `#camera` `#cutscenes` `#overlapping-action` `#animation-priority`

---

## What's In It

Segundo bloque de especialización en animación diseñado para escalar desde puños básicos hasta un Action RPG completo con **armas pesadas 2H, báculos/orbes mágicos, monstruos/jefes custom, IK procedural en Luau, cámaras cinematográficas y scripting avanzado de tracks**:

1. **Armas Pesadas, Espadones, Guadañas, Lanzas y Dos Manos (6):** Cascadeur (`LNAEFV_X4aU`), Kridaran Art (`PnM_owhbhb0`), Sir Wade Neistadt (`ZYKAMCZq2UI`), Gogan (`sBNDzqO8ZT8`, 1h17m), Draco (`0wD04pZtedk`), cherrier (`fEx7pJunN84`).
2. **Magia, Báculos, Orbes Catalizadores y Movimientos Anime (5):** Plebarae (`2J5n4xqUf3s`), BlenderBuilder (`3_TB6R_FeDE`), Maplestorm (`pS6UkQJYvKI`), Infinity PBR (`5hp9H0t1gP4`), Christopher Hsing (`-OXt8Cmt0Jc`).
3. **Saltos, Aterrizajes y Transiciones de Movilidad (3):** KatanaBladeHD (`5K-Md7m3kQw`), Royal Skies (`UEU7EPmpoJA`), BrianKouhi (`VvTEovuTCgA`).
4. **Rigs Personalizados, Monstruos, Cuadrúpedos y Jefes (`AnimationController`) (6):** complexequilibria (`PxJVmfZXWj8`), Sirius Kawana (`pvzAeZ7sess`), Suphi Kaner (`ZPviBfpPloE`), PrizeCP Roblox (`Wcd2xUdTvNg`), What Make Art (`x7mb93MN_bg`), Kuzillon (`fzaSRNTbJX8`).
5. **Animación Procedural e `IKControl` Dinámico en Luau (6):** Paul1Rb (`iWRlgOw8fW4`), Suphi Kaner (`8fV-XOOj6O4`, 59m), Rustysillyband (`LeMQfVy-YC8`), Roox4 (`DPpAsjUr278`), devdump (`aP_VzBxrPOA`), okeanskiy (`mdXRnNb0S6o`).
6. **Cámaras Animadas, Cutscenes de Jefes y *Finishers* de 2 Rigs (6):** Plutonium (`0s6QCAIEY8A`, `BrqFa_6diJc`), R1N (`Iw9kzUc6R0M`), Lian (`3DMoT3AARqE`), Jayyy (`APfRtdLkcYc`), Chicken Nugget Man Official (`HhJxk4Fzneg`).
7. **Principios de Animación: Peso, Arcos, Motion Paths y Capas/Cabello (6):** AlanBeckerTutorials (`uDqjIdI4bF4`), Pierrick Picaut (`QqBxR1QuemQ`, `5QAdQwCRbBM`), Aaron Blaise (`GHf8ie4Nq9Y`), Dsource (`vVg9fM0I2bA`), Animate with Dermot (`dDJNzCtp3bg`).
8. **Scripting Avanzado de Animaciones en Luau (6):** BrawlDev (`zSK7bOoxuig`), GnomeCode (`0295ALTs538`), script_ing (`sr34MYv35XU`), Snale (`Rm0rGajT5e4`), Dragon DEV (`43NfSyx7Fcw`), deveLOL (`fAQXqkmXt_Y`).

---

## Study & Roblox Breakdown

- **Mechanics:**
  - **Armas 2H y Guadañas (`M13`/`M25`):** Rig de doble agarre en Blender (`PnM_owhbhb0`) + *drag* de la punta del arma para transmitir masa pesada y diferenciar visualmente armas ágiles de armas pesadas.
  - **Magia / Catalizadores (`G01`–`G25`):** Coreografiar la carga y liberación de báculos y orbes (`-OXt8Cmt0Jc`, `2J5n4xqUf3s`) usando marcadores estandarizados (`CastCharge`, `CastRelease`, `CastRecovery`).
  - **Aterrizajes por altura (`5K-Md7m3kQw`):** Diferenciar caída corta vs. aterrizaje pesado tras combos aéreos o exploración vertical en las montañas de Drakenvael.
- **UI:**
  - En cutscenes de presentación de jefes (`APfRtdLkcYc`), ocultar el HUD de combate suavemente con `TweenService` y mostrar un rótulo tipográfico artesanal con nombre/título del jefe (sin cajas negras genéricas).
- **Layout:**
  - Encuadre de cámaras de Ultimate `[X]` y Ripostes (`0s6QCAIEY8A`, `Iw9kzUc6R0M`, `3DMoT3AARqE`) con cambios de `FieldOfView` controlados para nunca atravesar paredes o perder visibilidad del terreno.
- **Style:**
  - Usar **Motion Paths** en Blender (`5QAdQwCRbBM`) para verificar arcos curvos limpios en cortes de espada y ondas en C/S (`dDJNzCtp3bg`) para capas, túnicas y cabello estilo *Frieren*.
  - Añadir micro-capas procedurales: inclinación de torso al correr (`aP_VzBxrPOA`), giro de cabeza/torso al apuntar hechizos (`mdXRnNb0S6o`) y plantado de pies con `IKControl` (`iWRlgOw8fW4`, `8fV-XOOj6O4`).
- **Scripting Ideas (Luau / Roblox):**
  - **Jerarquía obligatoria de `AnimationPriority`** para evitar el bug de *Weighted Animation Blending* (`43NfSyx7Fcw`, `zSK7bOoxuig`):
    - `Idle` (`Idle`) → `Walk/Run/Jump/Land` (`Movement`) → `Block/Dash` (`Action`) → `M1/M2/SpellCast` (`Action2`) → `Parry/HitReaction/GuardBreak` (`Action3`) → `Finisher/Ultimate/Death` (`Action4`).
  - **Monstruos y Jefes no-humanoides:** Impulsarlos con `AnimationController` + `Animator` (`ZPviBfpPloE`, `Wcd2xUdTvNg`) y *Skinned Meshes* (`Bone`) en lugar de `Humanoid` para ahorrar CPU en el servidor.
  - **Personalización de locomoción por arma:** Bifurcar el script `Animate` (`sr34MYv35XU`) o controlar los tracks de locomoción desde `CombatController` al equipar espada, guadaña o báculo.

---

## Research & Sources

- [Roblox Creator Docs — `IKControl`](https://create.roblox.com/docs/reference/engine/classes/IKControl) — Cinemática inversa nativa en tiempo real (`ChainRoot`, `EndEffector`, `Target`, `Pole`).
- [Roblox Creator Docs — `AnimationPriority` & Blending](https://create.roblox.com/docs/reference/engine/enums/AnimationPriority) — Prioridades `Action` a `Action4` para evitar mezcla involuntaria entre animaciones de combate.
- [Roblox Creator Docs — `AnimationController`](https://create.roblox.com/docs/reference/engine/classes/AnimationController) — Reproducción de animaciones en rigs no-humanoides (monstruos, Mimics, jefes custom).

---

## Takeaways for [Game Name]

- **Adiós a bugs de blending en `CombatController`:** Aplicar de inmediato la escala `Idle` → `Movement` → `Action` → `Action2` → `Action3` → `Action4` al agregar Block, Parry, Hit Reactions y habilidades `[Z]`/`[X]`.
- **Diferenciación real entre las 50 armas:** Cada familia de armas (puños, espadas 1H, espadones/guadañas 2H, báculos, orbes catalizadores) puede combinar su postura base (`Animate` por arma) con capas procedurales de inclinación de torso y apuntado de cabeza/báculo.
- **Jefes memorables en Valenora y Drakenvael:** Combinar rigs no-humanoides con `AnimationController`, cutscenes de cámara con FOV desde Blender/Moon Animator y Ripostes de 2 rigs tras Guard Break.
