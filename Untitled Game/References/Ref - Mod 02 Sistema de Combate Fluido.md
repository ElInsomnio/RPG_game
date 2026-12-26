# Ref — Mod 02: Sistema de Combate Fluido (M1, Parry, Hitboxes, Estados y Magia)

> Back to: [[References Index]] | [[Ref - Manual Maestro y Reglas de Produccion IA]] | [[00 Start Here]]
> Related Systems: [[Combat System]] | [[VFX System]] | [[3D Assets & Animation Pipeline]] | [[Class & Progression System]]
> Related Scripts: [[Scripts Index]]

- **Date Added:** 2026-12-25
- **Source File:** `References/Academia_IA_Roblox_RPG/02_Sistema_de_Combate_Fluido.md`
- **Total Resources:** 7 videos/playlists verificados de YouTube
- **Tags:** `#reference` `#combat` `#fsm` `#hitboxes` `#parry` `#melee` `#magic`

---

## 1. Qué contiene este módulo

Cubre el diseño e ingeniería de un sistema de combate Action RPG ágil, táctico y responsivo (nivel *Deepwoken*, *Arcane Odyssey*, *TSB*): combos M1/M2, lanzamientos aéreos, Blocking, Parry con ventana exacta, Postura/Guard Break, Dash con i-frames, Input Buffering, hitboxes espaciales modernas y modelo híbrido anti-lag.

### Catálogo de Videos y Playlists

| # | Título | Canal | Formato | Enlace | Qué aporta |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | No crees tu sistema de combate sin ver esto antes | ArTheDev | Video (6:02) | [YouTube](https://www.youtube.com/watch?v=Aoc9HkGHu_8) | Qué hace un combate fluido vs. robótico, errores de arquitectura y manejo de latencia |
| 2 | Cómo crear correctamente hitboxes | Ludius | Video (6:16) | [YouTube](https://www.youtube.com/watch?v=gmz904QpfxU) | Por qué falla `.Touched` y cómo usar `GetPartBoundsInBox` + `OverlapParams` |
| 3 | Tutorial del sistema de combate avanzado - Parte 1 | Ampro | Video (21:00) | [YouTube](https://www.youtube.com/watch?v=CG_kfH4QJ7w) | Combos de 5 golpes (M1), reseteo de combo, *uptilt / air launcher* y transiciones |
| 4 | Combat System Tutorial (Roblox Studio) | Senko | Playlist (14 videos) | [YouTube](https://www.youtube.com/playlist?list=PL4CHT4GnImNgLJiE5Z7WREYQGlJTKISjU) | Combate modular con `ModuleScripts`, separación de servicios y extensibilidad de armas |
| 5 | Roblox How To Make A Combat System (REWORKED) | SushiMaster | Playlist (9 videos) | [YouTube](https://www.youtube.com/playlist?list=PLam4UCb4VtQD4S166Y8hRA8L7BDoXWStt) | Blocking, estados de combate (atacar vs. bloquear vs. stun) y prevención de bugs de estado |
| 6 | Combat System Tutorials (44 Episodios) | Liam 🌈 | Playlist (44 videos) | [YouTube](https://www.youtube.com/playlist?list=PL172DVXnGg6UkDeNSm65hphjnidt3zFe7) | Equipar/desequipar con `Motor6D`, sincronización animación-hitbox, Raycast hitboxes |
| 7 | Cómo crear un sistema de combate [Principiantes] | VuukStudios | Video (32:50) | [YouTube](https://www.youtube.com/watch?v=Ht6ZfibXpDs) | Flujo completo de punta a punta: input → animación → hitbox → knockback → VFX |

---

## 2. Estudio y Desglose para Roblox

### Mecánicas & Máquina de Estados (FSM Obligatoria)
Ninguna acción se ejecuta sin validar la transición en la FSM del personaje:
- **Estados base:** `Idle`, `Moving`, `Attacking`, `Casting`, `Blocking`, `Parrying`, `Dashing`, `Staggered`, `Dead`.
- **Reglas de transición clave:**
  - No se puede atacar ni castear estando en `Staggered`, `Blocking` o `Dead`.
  - `Dashing` otorga *i-frames* breves y puede usarse como *dash-cancel* en ventanas definidas de recuperación.
  - **Input Buffering (~120 ms):** Si el jugador pulsa el siguiente M1, hechizo o Dodge justo antes de terminar la animación actual, se encola y dispara en el primer frame válido.
  - **Anti-Stunlock:** *Diminishing Returns* en aturdimiento + knockback al finalizar un combo para impedir combos infinitos.

### Hitboxes Espaciales (Sin `.Touched`)
- **Melee en área / cortes:** `workspace:GetPartBoundsInBox(cframe, size, overlapParams)` o `GetPartBoundsInRadius(...)` filtrado con `OverlapParams` (`FilterType = Enum.RaycastFilterType.Exclude`, ignorando atacante, aliados y decorado con `CanQuery = false`).
- **Barridos de arma / proyectiles mágicos rápidos:** `workspace:BlockCast(cframe, size, direction, raycastParams)` o `workspace:SphereCast(pos, radius, direction, raycastParams)` ejecutados por pasos en `Heartbeat` para evitar que un hechizo atraviese enemigos (*tunneling*).

### UI, Layout y Feedback Visual en Combate
- Indicadores claros de **Postura / Guardia**, **Maná**, **Stamina**, **Cooldowns** y flash/sonido metálico o cristalino al lograr un **Parry** o **Guard Break** (ver [[Ref - Mod 04 UI Unica y Artesanal]] y [[Ref - Mod 05 VFX y Efectos Visuales]]).

### Scripting Ideas & Arquitectura Anti-Lag (Modelo Híbrido)
1. **Cliente (0 ms de lag percibido):** Al pulsar la tecla, valida el estado local, dispara inmediatamente la animación de inicio, sonido de swing/carga y runas locales, y envía solicitud al servidor.
2. **Servidor (Autoridad total):** Valida FSM real, cooldown, Stamina/Maná, distancia (`Magnitude`) y ángulo (`DotProduct` para Parry/Block frontal). Calcula daño, postura y knockback.
3. **Replicación eficiente:** El servidor emite los efectos visuales/sonoros a clientes cercanos usando `UnreliableRemoteEvent` (payload pequeño < 1 KB) mientras que los cambios críticos de estado/HP viajan por `RemoteEvent` confiable.
4. **Armas con `Motor6D`:** Equipar espadas, hachas o báculos usando `Motor6D` (no solo `Weld` estático) para poder animar el arma de forma independiente a la mano en Blender/Moon Animator.

---

## 3. Investigación y Fuentes

- **Spatial Query API (`GetPartBoundsInBox`, `BlockCast`, `SphereCast`, `OverlapParams`):**
  - `GetPartBoundsInBox` evalúa cajas delimitadoras (bounding boxes) súper rápido y devuelve todas las `BasePart` superpuestas.
  - `BlockCast` y `SphereCast` proyectan un volumen en movimiento y devuelven un `RaycastResult` exacto (posición, normal, parte golpeada), ideal para proyectiles mágicos y barridos melee.
  - `OverlapParams` puede mutarse y reutilizarse sin instanciar uno nuevo en cada frame.
  - Fuente: [Roblox Creator Docs — Spatial Query / WorldRoot](https://create.roblox.com/docs/reference/engine/classes/WorldRoot)
- **`UnreliableRemoteEvent`:** Comunicación tipo UDP sin bloqueo (*head-of-line blocking*); si se pierde un paquete cosmético, se descarta sin congelar el resto del tráfico. Límite de payload ~900–1,000 bytes y ~500 req/s por cliente.
  - Fuente: [Roblox Creator Docs — UnreliableRemoteEvent](https://create.roblox.com/docs/reference/engine/classes/UnreliableRemoteEvent)

---

## 4. Checklist de Validación (Sistema de Combate)

- [ ] ¿Cero usos de `.Touched` en ataques melee o proyectiles?
- [ ] ¿Existe una FSM estricta que impide atacar en `Staggered`, `Blocking` o `Dead`?
- [ ] ¿Usa `Motor6D` para equipar armas animables?
- [ ] ¿Valida ángulos con `DotProduct` para Parry/Blocking frontal?
- [ ] ¿Cuenta con *Input Buffering* (~120 ms) y *Anti-Stunlock* / knockback final?
- [ ] ¿Usa predicción cliente + validación servidor + `UnreliableRemoteEvent` para VFX?

---

## 5. Takeaways for [Game Name]

- **Equilibrio real Melee vs. Magia (pilar central de [[Game Idea]]):**
  - **Melee (Guerreros/Vanguardia):** Combos M1 fluidos, *dash-cancel*, presión de postura, Parry preciso y movilidad para cerrar distancia contra magos.
  - **Magia (Magos estilo *Frieren*):** Proyectiles con `SphereCast` (ej. rayos de energía tipo *Zoltraak*), **barreras defensivas** que consumen Maná/Postura con ventana de Parry mágico, y tiempos de *Casting* legibles que el melee puede castigar si el mago falla su posicionamiento.
- **Cero RNG, 100% Skill:** Un jugador de menor nivel con mejor timing de Parry, manejo de Postura y espaciado puede superar errores tácticos de rivales más altos — exactamente lo que busca el juego.
