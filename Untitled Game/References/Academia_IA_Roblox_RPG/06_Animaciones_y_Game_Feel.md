# Módulo 06 · Animaciones y Game Feel (Blender, Moon Animator, Anticipación e Hitstop)

> **Objetivo para la IA:** Entender la diferencia entre una animación rígida de novato y una animación de combate con peso real: principios clásicos de animación de acción (**Anticipación → Golpe/Contacto → Follow-Through / Recuperación**), uso de **Blender con rigs de Roblox** y **Moon Animator**, más la ingeniería de **Game Feel ("Juice")**: **Hitstop**, *Animation Events/Markers*, *Camera Shake* y sincronización audiovisual.

---

## Videos y Playlists Recomendados

### 1. Roblox Animation in Blender: Full Beginner Guide [2026]
- **Canal:** Nisky
- **Enlace:** https://www.youtube.com/watch?v=eg6COxaPCyo
- **Duración / Vistas:** 7:46 | ~616 k vistas
- **Qué debe aprender la IA:** Pipeline actualizado para importar rigs de Roblox a Blender, usar add-ons de exportación/importación y aprovechar el Graph Editor y curvas de animación profesionales de Blender.

### 2. How to make an Attack Animation in 4 Minutes [Roblox Blender Tutorial]
- **Canal:** distovi
- **Enlace:** https://www.youtube.com/watch?v=bzS9B3-iVH0
- **Duración / Vistas:** 3:51 | ~160 k vistas
- **Qué debe aprender la IA:** Flujo directo de posing clave para ataques de combate en Blender: silueta clara, arcos de movimiento y poses extremas antes de interpolar.

### 3. How to make PUNCH animations in ROBLOX STUDIO! [Moon Animator Tutorial]
- **Canal:** MonkeyDev
- **Enlace:** https://www.youtube.com/watch?v=WZyvOpIiaYE
- **Duración / Vistas:** 8:53 | ~144 k vistas
- **Qué debe aprender la IA:** Creación de golpes rápidos y contundentes dentro de Roblox Studio con Moon Animator 2, usando estilos de easing (`Cubic`, `Quart`, `Back`) para dar latigazo y peso.

### 4. Expert Roblox Blender/Moon Punch Animation tutorial
- **Canal:** Nate.Animations
- **Enlace:** https://www.youtube.com/watch?v=xkHILCmgbig
- **Duración / Vistas:** 16 min | ~31 k vistas
- **Qué debe aprender la IA:** Nivel avanzado de animación de combate: rotación de cadera y torso (nunca mover solo el brazo), transferencia de peso, *overshoot* y ritmo asimétrico de keyframes.

### 5. Moon Animator Tutorials (Biblioteca Completa)
- **Canal:** DeadlineVolt
- **Enlace:** https://www.youtube.com/playlist?list=PLtNxMlkj3jueioWviIhqJ507294cPCkgQ
- **Formato / Duración:** Playlist de 77 videos (ej. Animate Effects: 5:48, Walking: 14:34)
- **Qué debe aprender la IA:** Referencia enciclopédica para ciclos de caminar/correr, animaciones de cámara, efectos animados y secuencias cinematográficas en Moon Animator.

### 6. Eight Hit Stop Techniques [Design Specifics]
- **Canal:** Masahiro Sakurai on Creating Games
- **Enlace:** https://www.youtube.com/watch?v=tycbMSjDDLg
- **Duración / Vistas:** 5:32 | ~108 k vistas
- **Qué debe aprender la IA:** Lección directa de Masahiro Sakurai (director de *Super Smash Bros.* y *Kirby*) sobre 8 técnicas exactas de **Hitstop** (congelar ambos personajes vs. solo el golpeado, vibración durante el freeze, ajuste según fuerza del golpe, timing en ataques múltiples).

### 7. A.B.I.torial: What Is Hitstop?
- **Canal:** SugarPunch
- **Enlace:** https://www.youtube.com/watch?v=s4HKw7Hqqd0
- **Duración / Vistas:** 7:07 | ~111 k vistas
- **Qué debe aprender la IA:** Cómo funciona la percepción humana del impacto mediante frames congelados, cuándo exagerar el hitstop (ej. Parry o Guard Break: `65 ms`) y cuándo mantenerlo sutil (ej. M1 ligero: `35 ms`) para no romper el ritmo.

---

## Reglas Clave que la IA debe consolidar de este módulo

- **Sincronización mediante `GetMarkerReachedSignal`:** Nunca adivinar timings de hitbox o VFX con `task.wait(0.32)` arbitrarios; colocar *Animation Events/Markers* (`HitboxStart`, `HitboxEnd`, `SwingSFX`, `CastRelease`) en la animación y conectarlos en Luau.
- **Implementación de Hitstop en Roblox:** Al confirmar un golpe, reducir temporalmente `AnimationTrack:AdjustSpeed(0.05)` (o `0`) durante `0.035s`–`0.065s` tanto en atacante como en objetivo, acompañado de micro-sacudida de cámara direccional y sonido de impacto en capas (corte/golpe + grave de sub-bajo + reacción metálica/cristalina).
- **Anatomía del movimiento:** Todo golpe nace desde las piernas y la rotación de la cadera/torso, nunca únicamente desde el hombro. Cada ataque debe tener **Startup** legible, **Active** explosivo y **Recovery** cancelable por Dash (*dash-cancel*) si aplica.
