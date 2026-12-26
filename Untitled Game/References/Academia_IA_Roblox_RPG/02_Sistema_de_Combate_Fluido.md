# Módulo 02 · Sistema de Combate Fluido (M1, Parry, Hitboxes, Estados y Magia)

> **Objetivo para la IA:** Diseñar e implementar un combate ágil, táctico y responsivo estilo Action RPG / Battlegrounds (*Deepwoken*, *Arcane Odyssey*, *TSB*), con combos M1/M2, Parry con ventana precisa, Postura/Guard Break, Dash con i-frames, Input Buffering, hitboxes espaciales modernas y predicción cliente + validación servidor.

---

## Videos y Playlists Recomendados

### 1. No crees tu sistema de combate sin ver esto antes
- **Canal:** ArTheDev
- **Enlace:** https://www.youtube.com/watch?v=Aoc9HkGHu_8
- **Duración / Vistas:** 6:02 | ~42 k vistas
- **Qué debe aprender la IA:** Qué hace que un sistema de combate en Roblox se sienta realmente fluido vs. robótico, errores de arquitectura más comunes antes de escribir una sola línea de código y cómo pensar la latencia cliente–servidor.

### 2. Cómo crear correctamente hitboxes | Roblox Studio
- **Canal:** Ludius
- **Enlace:** https://www.youtube.com/watch?v=gmz904QpfxU
- **Duración / Vistas:** 6:16 | ~75 k vistas
- **Qué debe aprender la IA:** Por qué `.Touched` falla en combate rápido y cómo implementar hitboxes confiables usando consultas espaciales (`Workspace:GetPartBoundsInBox()`, `OverlapParams`, filtrado de aliados/terreno).

### 3. Tutorial del sistema de combate avanzado en Roblox - Parte 1
- **Canal:** Ampro
- **Enlace:** https://www.youtube.com/watch?v=CG_kfH4QJ7w
- **Duración / Vistas:** 21 min | ~279 k vistas
- **Qué debe aprender la IA:** Combos encadenados de 5 golpes (M1), ventanas de reseteo de combo, lanzamientos aéreos (*uptilt / air launcher*) y transiciones limpias entre golpes.

### 4. Combat System Tutorial (Roblox Studio)
- **Canal:** Senko
- **Enlace:** https://www.youtube.com/playlist?list=PL4CHT4GnImNgLJiE5Z7WREYQGlJTKISjU
- **Formato / Duración:** Playlist de 14 videos (ej. Part 1: 39:17)
- **Qué debe aprender la IA:** Construcción modular de un sistema de combate con `ModuleScripts`, servicios de Roblox, detección de impactos y extensibilidad para múltiples armas/habilidades.

### 5. Roblox How To Make A Combat System (REWORKED)
- **Canal:** SushiMaster
- **Enlace:** https://www.youtube.com/playlist?list=PLam4UCb4VtQD4S166Y8hRA8L7BDoXWStt
- **Formato / Duración:** Playlist de 9 videos (ej. Ep. 1: 25:47, Ep. 2 Blocking: 14:50)
- **Qué debe aprender la IA:** Arquitectura de **Blocking**, estados de combate (atacar vs. bloquear vs. aturdido) y prevención de bugs clásicos como atacar mientras estás en stun o bloqueando.

### 6. Combat System Tutorials (Serie Extensa de 44 Episodios)
- **Canal:** Liam 🌈
- **Enlace:** https://www.youtube.com/playlist?list=PL172DVXnGg6UkDeNSm65hphjnidt3zFe7
- **Formato / Duración:** Playlist de 44 videos (ej. Ep. 1 Equipping: 25:14, Ep. 9 Hitboxes: 15:56)
- **Qué debe aprender la IA:** Ciclo completo de combate con armas: equipar/desequipar (Weld/Motor6D), sincronización de animaciones con frames activos, Raycast hitboxes y escalado de mecánicas.

### 7. Cómo crear un sistema de combate en Roblox Studio [TUTORIAL PARA PRINCIPIANTES]
- **Canal:** VuukStudios
- **Enlace:** https://www.youtube.com/watch?v=Ht6ZfibXpDs
- **Duración / Vistas:** 32:50 | ~950 k vistas
- **Qué debe aprender la IA:** Flujo completo de punta a punta conectando input del jugador, animaciones, hitbox, knockback y disparo de VFX en un solo prototipo funcional.

---

## Reglas Clave que la IA debe consolidar de este módulo

- **Prohibido usar `.Touched` para combate cuerpo a cuerpo.** Usar `Workspace:GetPartBoundsInBox()`, `Workspace:Shapecast()` o `Raycast` escalonado en `Heartbeat` con `OverlapParams`.
- **Máquina de Estados Finita (FSM) obligatoria:** `Idle`, `Moving`, `Attacking`, `Casting`, `Blocking`, `Parrying`, `Dashing`, `Staggered`, `Dead`. Ninguna acción puede ejecutarse sin validar la transición de estado.
- **Modelo Híbrido (Cero Lag Percibido):** El cliente reproduce la animación de inicio, sonido y runas *al instante* al pulsar la tecla; el servidor valida estado, distancia, ángulo (`DotProduct`), cooldown, postura y mana, y transmite los VFX a clientes cercanos mediante `UnreliableRemoteEvent`.
- **Input Buffering + Anti-Stunlock:** Guardar inputs realizados hasta `~120 ms` antes de terminar una animación y aplicar *Diminishing Returns* / knockback final para evitar combos infinitos frustrantes.
