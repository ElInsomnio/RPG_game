# Ref — Lista Ampliada Deep-Dive: Sistema de Combate y Animaciones (64 Recursos)

> Back to: [[References Index]] | [[Ref - Manual Maestro y Reglas de Produccion IA]] | [[00 Start Here]]
> Expands: [[Ref - Mod 02 Sistema de Combate Fluido]] | [[Ref - Mod 06 Animaciones y Game Feel]]
> Related Systems: [[Combat System]] | [[3D Assets & Animation Pipeline]] | [[VFX System]] | [[Scripts Index]]

- **Date Added:** 2026-12-25
- **Source Folder:** `C:\Users\Esteban\Documents\Game\Academia_IA_Combate_y_Animaciones\` (`00_INDICE_COMBATE_Y_ANIMACIONES.md`, `01_Sistema_de_Combate_Avanzado.md`, `02_Animaciones_y_Game_Feel_Avanzado.md`, `urls_combate_y_animaciones_para_ia.txt`, `combate_y_animaciones_dataset.json`)
- **Total Resources:** **64 videos y playlists verificados de YouTube** (37 de Combate + 27 de Animaciones & Game Feel, sin duplicados ni Shorts)
- **Tags:** `#reference` `#combat` `#animation` `#fsm` `#parry` `#hitboxes` `#shapecast` `#motor6d` `#blender` `#moon-animator` `#hitstop` `#impact-frames`

---

## What's In It

Biblioteca especializada de profundización que descompone el combate y la animación en **10 sub-módulos quirúrgicos** para entrenar a la IA y guiar la evolución del prototipo jugable en Roblox Studio:

### Parte A · Sistema de Combate Fluido (37 recursos / 6 sub-módulos)
1. **Arquitectura, FSM e Input Buffering (6):** Soyer Nova (`OIirdh4C7L4`), ArTheDev (`WImDkrf3sAo`, `Aoc9HkGHu_8`), qweekertom (`bFt5N1vpa6I`), Senko (`PL4CHT4GnImNgLJiE5Z7WREYQGlJTKISjU`), roundbeargames (`z2Q9fDylBtw`).
2. **Parry, Perfect Block, Postura y Guard Break (6):** VuukStudios (`2werIyt9D4s`), Verity (`H3YLqg_s5dU`), Liam (`6cVfx2cwUJY`, `keL679HlDwU`, `lCy-4tc7Z_M`), SushiMaster (`PLam4UCb4VtQD4S166Y8hRA8L7BDoXWStt`).
3. **Dash Direccional, i-Frames, Stun, Knockback y Ragdoll (5):** Ludius (`MAEXJh5SCRM`), SxS Scripting (`84233rrWZcw`), The Tomato (`5owm3Ok1zgc`), MajesticDev (`RnXKmpmEJ3s`), Albert_Dev (`C7wsyVQ-v4Q`).
4. **Hitboxes Modernas y Lag Compensation (6):** Ludius (`gmz904QpfxU`), Knineteen19 (`BsC8px_oXdM`), Crusherfire (`EIOwGMZYidw` — `Blockcast`/`Spherecast`/`Shapecast`), Roblox Studio in a Minute (`gCkMA6_VIjE`), endermag (`-oVHaPCOIf4`), NikkiDZN (`xjhJXqvzE-w`).
5. **Magia, Proyectiles Raycast, Habilidades `[Z]`/`[X]` y Cooldowns (6):** veraktt (`GtqFcyFgIXQ`), JustBeamu (`00LKLVLPZW8`), Fusionet (`eWwLylQNd1U`), script_ing (`YipkISTwGlc`), TankunCodingYT (`Mktaip_WuVY`), polarisprog (`PLH1di03gos6aX70lrhAVRittXJZaUA9dO`).
6. **Armas `Motor6D`, Combos Aéreos e IA de Jefes/Enemigos (8):** Ludius (`TB5maVsu5V0`), Ampro (`CG_kfH4QJ7w`), The Tomato (`6u1-VkpnSsw`), Liam (`PL172DVXnGg6UkDeNSm65hphjnidt3zFe7`), MrWonderHow (`ycqx8DUniW4` — Boss Fight con Parry/Dodge/Stun/Rage), SimTek (`4tGM1Ac5fcI`), Roblox Creators (`nlVpAZEkxgo`), pluggnsb (`TxdnHeH1iYc` — Behavior Trees).

### Parte B · Animaciones y Game Feel (27 recursos / 4 sub-módulos)
7. **Blender para Roblox: Rigs IK/FK y Graph Editor (6):** Nisky (`eg6COxaPCyo`, `KawVMkCLL44`), Krimzon (`KDLglHAi02A`), DameDev (`ws8ik6Ts6oA`), BrianKouhi (`vKgO3NsYORo`), ArtSyndrom3 (`4Mf2hgb1tP0`).
8. **Combate con Armas, Espadas, Puños, Combos M1 y `Motor6D` (8):** Thundey (`KneO6y3FebM`), distovi (`bzS9B3-iVH0`, `7cMjUAtkB8k`), CarmFX (`sZE-Ztn8opY`), Hazaze (`Frvjx-rQ5gQ` — armas desparentadas), MonkeyDev (`WZyvOpIiaYE`), Nate.Animations (`xkHILCmgbig`), DeadlineVolt (`PLtNxMlkj3jueioWviIhqJ507294cPCkgQ`).
9. **Locomoción, Idle y Reacciones de Impacto (*Victim Animations*) (5):** v-film-studio (`TMeQQYcB2Cg`), Chesburbger (`uMX291GehSc`), distovi (`a4rmu494v7c`), devvres (`H20S8SDGxBs`), ronz (`K9ki19XWZPw`).
10. **Principios de Combate, *Smears*, `GetMarkerReachedSignal`, Impact Frames e Hitstop (8):** New Frame Plus (`28s1Hv3Zqlo`), Doodley (`P9f3Dqj7bjE`), Develuper (`d5GGIJJyMpg`, `KdARoj-IWds`), Hazaze (`RKX4zPPAsAA`), Ludius (`HFzij1UTLhE`), Masahiro Sakurai (`tycbMSjDDLg`), SugarPunch (`s4HKw7Hqqd0`).

---

## Study & Roblox Breakdown

- **Mechanics:**
  - Sustituir por completo booleanos sueltos por FSM autoritativa (`CombatFSMService`), añadiendo precarga de animaciones (`ContentProvider:PreloadAsync`), *Input Buffer* (~120–140 ms), *Guard Break* por Postura, Dash 4-direccional relativo a la cámara y Ragdoll seguro con `BallSocketConstraint` en remates.
  - Diferenciar geometría de hitboxes: `GetPartBoundsInBox` para melee de corto alcance, `Blockcast`/`Spherecast` para barridos de espadones/guadañas y simulación Raycast paso a paso en `Heartbeat` para proyectiles mágicos sin *tunneling*.
  - Estructurar Jefes y Enemigos con FSM tipada o Behavior Trees (ataques telegrafiados para Parry/Dodge, fases de furia y comportamiento táctico para enemigos magos vs. cuerpo a cuerpo).
- **UI:**
  - Feedback inmediato de combate coherente con [[Weapon & UI Art Style Guide]]: barra de Postura con alerta al borde de Guard Break, barra de vida con retraso (*lag bar*), cooldowns `[Z]`/`[X]` discretos y destellos de Parry sin ruido neón.
- **Layout:**
  - Encadenar combos M1 diseñando la pose de recuperación de cada golpe como pose de anticipación del siguiente (*seamless combo flow*), manteniendo líneas de visión despejadas durante combos aéreos (*Uptilt* → *Downslam*).
- **Style:**
  - Animación de cuerpo completo (cadera, torso, transferencia de peso y curvas en Graph Editor), *smear frames* breves en cortes rápidos, **reacciones sincronizadas de la víctima** (*victim animations*) e **Impact Frames** de 1–3 frames reservados exclusivamente para Guard Breaks, Parries críticos y habilidades definitivas `[X]`.
- **Scripting Ideas (Luau / Roblox):**
  - Equipar armas (`M01`–`M25` y `G01`–`G25`) con **`Motor6D`** gestionado desde `CombatService` (cero scripts dentro del `Tool`), permitiendo animar báculos/guadañas desparentados en Blender (`CarmFX`, `Hazaze`).
  - Mantener el estándar de marcadores (`SwingSFX`, `HitboxStart`, `HitboxEnd`, `CastRelease`, `CancelWindow`) conectados vía `GetMarkerReachedSignal` y limpiados con `Janitor`.
  - Ejecutar proyectiles visuales en cliente vía `UnreliableRemoteEvent` mientras el servidor avanza la hitbox matemática por `dt` y valida con `RaycastParams`.

---

## Research & Sources

- [Roblox Creator Docs — WorldRoot Shapecasts (`Blockcast` / `Spherecast`)](https://create.roblox.com/docs/reference/engine/classes/WorldRoot) — Barridos volumétricos modernos para armas y hechizos.
- [Roblox Creator Docs — Animation Events (`GetMarkerReachedSignal`)](https://create.roblox.com/docs/animation/events) — Sincronización exacta de hitboxes, VFX y SFX sin esperas ciegas.
- [Roblox Creator Docs — ContentProvider (`PreloadAsync`)](https://create.roblox.com/docs/reference/engine/classes/ContentProvider) — Precarga de animaciones de combate para eliminar el delay en el primer ataque/bloqueo.
- [Roblox Creators (YouTube Oficial) — How to make guard NPCs using a state machine](https://www.youtube.com/watch?v=nlVpAZEkxgo) — Patrón oficial de FSM tipada en Luau para IA enemiga.

---

## Takeaways for [Game Name]

- **Siguiente salto del prototipo `Puños` → `M01` / `G01`:** Usar los tutoriales de `Motor6D` (`TB5maVsu5V0`, `sZE-Ztn8opY`, `Frvjx-rQ5gQ`) para equipar y animar la primera espada melee y el primer báculo mágico con la misma arquitectura sin scripts dentro de `Tool`.
- **Proyectiles mágicos estilo *Frieren*:** Aplicar el patrón de simulación paso a paso (`GtqFcyFgIXQ`, `eWwLylQNd1U`, `EIOwGMZYidw`) para que los rayos arcanos sean instantáneos visualmente en cliente y 100% precisos en servidor, con impacto orientado a la normal de la superficie.
- **Sensación de golpe AAA:** Sumar *victim animations* (`K9ki19XWZPw`), precarga de animaciones (`keL679HlDwU`), SFX en capas (`KdARoj-IWds`) e *Impact Frames* selectivos (`HFzij1UTLhE`) al sistema de Hitstop (`35/65 ms`) ya activo en `VFXController`.
- **Jefes con combate táctico real:** Adoptar la estructura de fases + ataques telegrafiados (`ycqx8DUniW4`, `nlVpAZEkxgo`, `TxdnHeH1iYc`) para los jefes de Valenora y Drakenvael, recompensando Parry, Dodge y posicionamiento en lugar de daño pasivo.
