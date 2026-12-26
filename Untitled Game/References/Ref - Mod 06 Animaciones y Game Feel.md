# Ref — Mod 06: Animaciones y Game Feel (Blender, Moon Animator, Anticipación e Hitstop)

> Back to: [[References Index]] | [[Ref - Manual Maestro y Reglas de Produccion IA]] | [[00 Start Here]]
> Related Systems: [[3D Assets & Animation Pipeline]] | [[Combat System]] | [[VFX System]]
> Related Scripts: [[Scripts Index]]

- **Date Added:** 2026-12-25
- **Source File:** `References/Academia_IA_Roblox_RPG/06_Animaciones_y_Game_Feel.md`
- **Total Resources:** 7 videos/playlists verificados de YouTube
- **Tags:** `#reference` `#animation` `#blender` `#moon-animator` `#hitstop` `#game-feel` `#markers`

---

## 1. Qué contiene este módulo

Enfocado en lograr animaciones de combate con peso real y sensación táctil (*Game Feel* / "Juice"): pipeline de animación de rigs de Roblox en **Blender** y **Moon Animator 2**, principios de acción (Anticipación → Impacto → Follow-Through), rotación corporal completa, sincronización por *Animation Markers* y técnicas profesionales de **Hitstop** (Masahiro Sakurai).

### Catálogo de Videos y Playlists

| # | Título | Canal | Formato | Enlace | Qué aporta |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | Roblox Animation in Blender: Full Beginner Guide [2026] | Nisky | Video (7:46) | [YouTube](https://www.youtube.com/watch?v=eg6COxaPCyo) | Pipeline actualizado Blender ↔ Roblox, add-ons de rigs y uso del Graph Editor |
| 2 | How to make an Attack Animation in 4 Minutes | distovi | Video (3:51) | [YouTube](https://www.youtube.com/watch?v=bzS9B3-iVH0) | Posing clave de ataque en Blender: silueta clara, arcos de movimiento y poses extremas |
| 3 | How to make PUNCH animations in ROBLOX STUDIO! | MonkeyDev | Video (8:53) | [YouTube](https://www.youtube.com/watch?v=WZyvOpIiaYE) | Golpes contundentes en Moon Animator 2 usando easings (`Cubic`, `Quart`, `Back`) |
| 4 | Expert Roblox Blender/Moon Punch Animation tutorial | Nate.Animations | Video (16:00) | [YouTube](https://www.youtube.com/watch?v=xkHILCmgbig) | Rotación de cadera y torso (nunca solo el brazo), transferencia de peso, *overshoot* y ritmo asimétrico |
| 5 | Moon Animator Tutorials (Biblioteca Completa) | DeadlineVolt | Playlist (77 videos) | [YouTube](https://www.youtube.com/playlist?list=PLtNxMlkj3jueioWviIhqJ507294cPCkgQ) | Referencia enciclopédica: ciclos de caminar/correr, cámara, efectos animados y cinemáticas |
| 6 | Eight Hit Stop Techniques [Design Specifics] | Masahiro Sakurai | Video (5:32) | [YouTube](https://www.youtube.com/watch?v=tycbMSjDDLg) | 8 técnicas exactas de **Hitstop**: congelar ambos vs. objetivo, micro-vibración, escalado por potencia y multi-hits |
| 7 | A.B.I.torial: What Is Hitstop? | SugarPunch | Video (7:07) | [YouTube](https://www.youtube.com/watch?v=s4HKw7Hqqd0) | Psicología del impacto con frames congelados y calibración de duración sin romper el ritmo |

---

## 2. Estudio y Desglose para Roblox

### Principios de Animación de Combate (Estilo & Peso)
- **Anatomía del movimiento:** Todo golpe (tanto un espadazo como lanzar un hechizo poderoso) nace desde las piernas y la **rotación de cadera y torso**; jamás mover únicamente el brazo.
- **Curva en 3 fases clara:**
  1. **Startup (Anticipación):** Lectura visual clara del ataque para dar oportunidad de reacción/Parry.
  2. **Active (Contacto/Impacto):** Aceleración explosiva con arcos limpios y *overshoot* sutil.
  3. **Recovery (Follow-Through):** Regreso con peso real, cancelable mediante *Dash* o el siguiente golpe del combo en la ventana designada.
- **Blender vs. Moon Animator:** Usar **Blender** (Graph Editor + IK) para combos complejos, armas pesadas y locomoción fluida; **Moon Animator** resulta ágil para prototipado rápido, animaciones de cámara y secuencias en Studio.

### Mecánicas & Ingeniería de Game Feel (Scripting Luau)
- **Sincronización con `AnimationTrack:GetMarkerReachedSignal` (PROHIBIDO `task.wait` a ciegas):**
  - Insertar *Animation Events/Markers* estandarizados en todas las animaciones de combate:
    - `SwingSFX` — sonido del corte o carga mágica
    - `HitboxStart` / `HitboxEnd` — ventana exacta de activación de hitbox espacial
    - `CastRelease` — instante exacto en que sale el proyectil o barrera mágica
    - `CancelWindow` — punto donde se habilita el siguiente combo o *dash-cancel*
  - **Cuidado técnico:** Conectar `GetMarkerReachedSignal` una sola vez al cargar el `AnimationTrack` (o limpiarlo con `Janitor`), para no apilar conexiones duplicadas en golpes repetidos.
- **Calibración de Hitstop en Roblox:**
  - Al confirmar impacto, reducir temporalmente `AnimationTrack:AdjustSpeed(0.05)` (o `0`) tanto en atacante como en objetivo:
    - **M1 ligero / proyectil rápido:** `~35 ms` (`0.035s`)
    - **M2 pesado / Parry exitoso / Guard Break / hechizo fuerte:** `~65 ms` (`0.065s`)
  - Acompañar con micro-vibración sutil en el objetivo golpeado, **camera shake direccional** y sonido de impacto en capas (corte/golpe + sub-grave + resonancia metálica o cristalina).

---

## 3. Investigación y Fuentes

- **`AnimationTrack:GetMarkerReachedSignal(markerName)`:** Dispara un evento en el frame exacto definido en el Animation Editor de Roblox. Es la práctica estándar recomendada por Roblox para sincronizar pasos, VFX y hitboxes sin desincronización por FPS o latencia.
  - Fuente: [Roblox Creator Docs — Animation Events (`GetMarkerReachedSignal`)](https://create.roblox.com/docs/animation/events)
- **Teoría de Hitstop:** Masahiro Sakurai (*Super Smash Bros.*, *Kirby*) detalla que el hitstop debe escalar según la fuerza del golpe, ser mínimo o asimétrico en ataques rápidos multi-hit, y combinarse con vibración visual para transmitir peso físico.
  - Fuente: [Masahiro Sakurai on Creating Games — Eight Hit Stop Techniques](https://www.youtube.com/watch?v=tycbMSjDDLg)

---

## 4. Checklist de Validación (Antes de aprobar cualquier animación)

- [ ] ¿Involucra piernas, cadera y torso (no solo brazos rígidos)?
- [ ] ¿Tiene fases claras de Anticipación, Impacto y Follow-Through?
- [ ] ¿Incluye los *Animation Markers* estandarizados (`HitboxStart`, `HitboxEnd`, `SwingSFX`, `CastRelease`, `CancelWindow`)?
- [ ] ¿Las conexiones a `GetMarkerReachedSignal` evitan apilarse al reproducir múltiples veces?
- [ ] ¿El Hitstop está calibrado (`35 ms` ligero / `65 ms` pesado o Parry) junto con camera shake y SFX en capas?

---

## 5. Takeaways for [Game Name]

- **Combate fluido = Animación + Markers + Hitstop:** Esto es exactamente lo que diferencia un combate "robótico" de uno memorable. Tanto una espada pesada como un báculo mágico tendrán animaciones con peso real (un mago plantando el báculo o girando el torso al conjurar, un guerrero cargando con el hombro).
- **Lenguaje compartido entre Melee y Magia:** Usar los mismos marcadores (`HitboxStart`, `CastRelease`, `CancelWindow`) permite que un solo controlador de combate en [[Combat System]] maneje armas melee y mágicas de forma unificada y balanceada.
