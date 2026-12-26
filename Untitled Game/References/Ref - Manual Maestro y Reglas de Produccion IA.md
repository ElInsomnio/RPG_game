# Ref — Manual Maestro y Reglas de Producción IA (`Academia_IA_Roblox_RPG`)

> Back to: [[References Index]] | [[00 Start Here]] | [[Game Idea]]
> Related Systems: [[Combat System]] | [[Race System]] | [[Class & Progression System]] | [[World & Exploration System]] | [[UI & HUD System]] | [[3D Assets & Animation Pipeline]] | [[VFX System]]
> Related Scripts: [[Scripts Index]]

- **Date Added:** 2026-12-25
- **Saved Source Files:** `References/Academia_IA_Roblox_RPG/` (`00_INDICE_Y_GUIA_DE_USO.md`, `PROMPT_ENTRENAMIENTO_IA.md`, `urls_directas_para_ia.txt`, `videos_dataset.json`, y módulos `01`–`07`)
- **Scope:** Biblioteca verificada de **49 videos y playlists de YouTube** divididos en **7 módulos especializados** + prompts maestros y dataset JSON.
- **Tags:** `#reference` `#master-manual` `#rules` `#anti-patterns` `#pipeline`

---

## 1. Qué contiene esta referencia

`Academia_IA_Roblox_RPG` es el plan de estudios técnico y artístico completo del juego. Su propósito es que la IA (y el equipo) **siempre consulte esta vault antes de programar, diseñar UI, modelar 3D, animar, crear VFX o construir mapas**, eliminando improvisaciones, código obsoleto y estética genérica.

### Mapa de consulta obligatoria (Antes de hacer X → Leer Y)

| Antes de trabajar en... | Leer obligatoriamente primero | Sistema relacionado |
| :--- | :--- | :--- |
| Scripts Luau, DataStore, Inventario, Clases, Remotes | [[Ref - Mod 01 Arquitectura RPG y Luau]] | [[Class & Progression System]], [[Scripts Index]] |
| Combos M1/M2, Magia, Parry, Bloqueo, Hitboxes, FSM | [[Ref - Mod 02 Sistema de Combate Fluido]], [[Ref - Lista Ampliada Combate y Animaciones (Deep-Dive)]] | [[Combat System]] |
| Armas 3D, Personajes, Razas, Rigging, Exportación Blender | [[Ref - Mod 03 Modelado 3D Blender para Roblox]] | [[3D Assets & Animation Pipeline]], [[Race System]] |
| HUD, Menús, Inventario, Grimorios, Botones, Figma/Photoshop | [[Ref - Mod 04 UI Unica y Artesanal]] | [[UI & HUD System]] |
| Hechizos, Partículas, Flipbooks, Beams, Trails, Mesh VFX | [[Ref - Mod 05 VFX y Efectos Visuales]] | [[VFX System]], [[Combat System]] |
| Animaciones de ataque/movimiento, Moon Animator, Hitstop, IK/Procedural | [[Ref - Mod 06 Animaciones y Game Feel]], [[Ref - Lista Ampliada Combate y Animaciones (Deep-Dive)]], [[Ref - Animaciones Bloque 2 (Especializacion, Procedural y Cinematica)]] | [[3D Assets & Animation Pipeline]], [[Combat System]] |
| Terreno, Pueblos, Mazmorras, Iluminación, Optimización FPS | [[Ref - Mod 07 Mundos Estilizados Iluminacion y Optimizacion]] | [[World & Exploration System]] |

---

## 2. Orden Maestro de Producción

```text
1. Arquitectura RPG & Luau (Bootstrap, Servicios, ProfileStore, Janitor/Signal)
        │
        ▼
2. Sistema de Combate Fluido (FSM, Hitboxes espaciales, Parry, Input Buffer, Magia vs Melee)
        │
        ├──► 3. Modelado 3D en Blender (Armas, Personajes/Razas, Rigging, Exportación)
        ├──► 6. Animaciones & Game Feel (Blender/Moon Animator + Markers + Hitstop)
        └──► 5. VFX & Efectos Visuales (ParticleEmitters, Flipbooks, Beams, Mesh Flipbooks)
        │
        ▼
4. UI Única y Artesanal (Figma/Photoshop -> 9-Slice -> TweenService)
        │
        ▼
7. Mundos Estilizados, Iluminación & Optimización (Greyboxing + Atmósfera + Rendimiento)
```

---

## 3. Lista Negra Global de Anti-Patrones (PROHIBIDO en este proyecto)

### Ingeniería y Luau
- ❌ Usar `.Touched` para combate melee o proyectiles rápidos.
- ❌ Usar APIs obsoletas (`wait()`, `spawn()`, `delay()`). Usar siempre `task.wait`, `task.spawn`, `task.delay`.
- ❌ Confiar en el cliente para daño, oro, XP, nivel, inventario o desbloqueo de habilidades.
- ❌ Esparcir scripts sueltos dentro de cada `Tool` o en `Workspace`.
- ❌ Adivinar timings de hitboxes/VFX con `task.wait(0.32)` en lugar de `AnimationTrack:GetMarkerReachedSignal(...)`.
- ❌ Dejar conexiones/instancias sin limpiar (obligatorio `Janitor`/`Maid` + `Signal`).
- ❌ Guardar datos sin *Session Locking* (obligatorio `ProfileStore`).

### Diseño de UI (Anti-"UI de IA")
- ❌ Tarjetas oscuras `#0F172A` con bordes neón cian/morado y glassmorphism estilo dashboard SaaS.
- ❌ Rectángulos planos idénticos con `UICorner = 12px` y fuentes por defecto sin jerarquía (`FredokaOne`/`Gotham` genérica).
- ❌ Usar emojis como íconos de habilidades o ítems.
- ❌ Menús estáticos que solo alternan `Visible = true/false` sin `TweenService` ni feedback sonoro/táctil.

### 3D, Animación, VFX y Mundo
- ❌ Exportar mallas desde Blender sin `Apply Transforms` (`Ctrl + A`) o con el pivote fuera de la empuñadura.
- ❌ Animar golpes moviendo solo el brazo sin rotación de cadera/torso ni anticipación.
- ❌ Mezclar animaciones de combate en la misma `AnimationPriority` (respetar siempre la escala: `Idle` → `Movement` → `Action` [Block/Dash] → `Action2` [M1/M2/Cast] → `Action3` [Parry/HitReaction/GuardBreak] → `Action4` [Finisher/Ultimate]).
- ❌ Olvidar precargar animaciones (`ContentProvider:PreloadAsync`) o dejar enemigos sin reacciones de impacto (*Victim Animations*).
- ❌ Ejecutar VFX pesados desde el servidor o saturar la pantalla con `Bloom` cegador.
- ❌ Decorar un mapa antes de hacer *greyboxing* o dejar `CanCollide`/`CanTouch`/`CanQuery`/`CastShadow = true` en follaje y adornos.

---

## 4. Plantilla de Auditoría antes de cerrar cualquier tarea

1. ¿Revisé primero la nota correspondiente en `Systems/` y `References/`?
2. ¿El código usa Luau moderno (`--!strict` donde aplique, `task.*`, `Janitor`, `Signal`)?
3. ¿La validación de daño/progreso vive 100% en el servidor y la respuesta visual en el cliente?
4. ¿Respeta la filosofía del juego (cero *spins*/clanes, progreso por nivel y habilidad, balance real melee vs. magia)?
5. ¿Los assets/UI/VFX cumplen el presupuesto de rendimiento y la dirección de arte artesanal estilo *Frieren*?

---

## 5. Takeaways for [Game Name]

- Esta biblioteca nos da un **sistema de reglas verificable** de punta a punta para que el juego se sienta como un Action RPG artesanal y no como un juego genérico de Roblox.
- Todo lo relacionado con el progreso (clases, niveles, inventario, razas sin spins) debe construirse sobre la arquitectura modular del **Módulo 01** y el combate fluido del **Módulo 02**.
- Antes de crear cualquier feature nuevo, este archivo y los 7 manuales de módulo actúan como nuestra fuente única de verdad junto con [[Game Idea]] y [[00 Start Here]].
