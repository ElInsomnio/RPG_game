# 01 · Sistema de Combate Fluido Avanzado (37 Videos y Playlists Verificados)

> **Objetivo para la IA:** Dominar cada subsistema de un combate Action RPG de alta respuesta en Roblox Studio (Luau): arquitectura con Máquina de Estados (FSM), *Input Buffering*, Parry/Postura/Guard Break, Dash direccional con i-frames, Stun/Knockback/Ragdoll, Hitboxes modernas sin `.Touched` + compensación de lag, Magia/Proyectiles continuos con Raycast, armas con `Motor6D`, combos aéreos e IA de enemigos y jefes.

---

## Sub-módulo 1.1 · Arquitectura de Combate, Máquinas de Estado (FSM) e Input Buffering (6)

1. **Roblox State Machines Explained (Clean Movement & Ability Systems)** — *Soyer Nova*
   - **Enlace:** https://www.youtube.com/watch?v=OIirdh4C7L4
   - **Duración / Vistas:** 34:00 | ~8.7K vistas
   - **Qué aprende la IA:** Diseño completo de una FSM modular en Luau con `ModuleScripts`, eventos de transición, lógica por estado e integración limpia con movimiento y habilidades.

2. **You NEED a State Manager in Your Roblox Game (Here's Why)** — *ArTheDev*
   - **Enlace:** https://www.youtube.com/watch?v=WImDkrf3sAo
   - **Duración / Vistas:** 23:00 | ~103K vistas
   - **Qué aprende la IA:** Por qué los combates con `if isAttacking and not isStunned` colapsan al escalar y cómo construir un `StateManager` centralizado robusto para combate.

3. **No crees tu sistema de combate sin ver esto antes** — *ArTheDev*
   - **Enlace:** https://www.youtube.com/watch?v=Aoc9HkGHu_8
   - **Duración / Vistas:** 6:02 | ~42K vistas
   - **Qué aprende la IA:** Errores críticos de diseño antes de programar un combate: sensación de lag, responsividad y decisiones arquitectónicas cliente–servidor.

4. **State Machines Can Make Your Roblox Game Better!** — *qweekertom*
   - **Enlace:** https://www.youtube.com/watch?v=bFt5N1vpa6I
   - **Duración / Vistas:** 12:07 | ~24K vistas
   - **Qué aprende la IA:** Implementación orientada a objetos (OOP) de una clase FSM en Luau, depuración de transiciones y aplicación directa a un sistema de armas.

5. **Combat System Tutorial (Roblox Studio)** — *Senko*
   - **Enlace:** https://www.youtube.com/playlist?list=PL4CHT4GnImNgLJiE5Z7WREYQGlJTKISjU
   - **Formato:** Playlist de 14 videos (ej. Ep. 1: 39:17; Ep. 1.5: 21:17)
   - **Qué aprende la IA:** Framework modular multi-arma usando `StateService`, `WeaponData`, `CollisionHandler` y separación estricta de responsabilidades.

6. **Writing the Input Buffer - Indie GameDev** — *roundbeargames*
   - **Enlace:** https://www.youtube.com/watch?v=z2Q9fDylBtw
   - **Duración / Vistas:** 3:55 | ~6.2K vistas
   - **Qué aprende la IA:** Teoría e implementación de una cola de **Input Buffer** (estilo juegos de pelea) para que pulsar M1 o Dash durante los últimos ~120–140 ms de recuperación ejecute la acción en el primer frame válido (adaptable directo a Luau).

---

## Sub-módulo 1.2 · Parry, Perfect Block, Postura / Guard Break y Bloqueo (6)

7. **How To Make A Blocking Combat System In Roblox Studio [FULL TUTORIAL]** — *VuukStudios*
   - **Enlace:** https://www.youtube.com/watch?v=2werIyt9D4s
   - **Duración / Vistas:** 26:00 | ~27K vistas
   - **Qué aprende la IA:** Flujo completo de bloqueo: entrada del cliente, combos, cálculo de daño reducido/bloqueado, animaciones de reacción (*flinch*) y manejo de estados defensivos.

8. **How to Make a Parry System in Under 10 MINUTES - ROBLOX Studio** — *Verity*
   - **Enlace:** https://www.youtube.com/watch?v=H3YLqg_s5dU
   - **Duración / Vistas:** 9:35 | ~8.1K vistas
   - **Qué aprende la IA:** Ventanas de timing de Parry entre cliente y servidor, intercepción del ataque entrante y disparo de feedback audiovisual.

9. **Deepwoken Combat Tutorial #5 - Parrying / Roblox Studio [TUTORIAL]** — *Liam 🌈*
   - **Enlace:** https://www.youtube.com/watch?v=6cVfx2cwUJY
   - **Duración / Vistas:** 18:00 | ~6.5K vistas
   - **Qué aprende la IA:** Parry táctico estilo *Deepwoken*: validación autoritativa en servidor, contra-stun al atacante y gestión limpia de la ventana activa.

10. **Combat Tutorial V2 #17 - Blocking 1 and Anims Preloader | Roblox Studio** — *Liam 🌈*
    - **Enlace:** https://www.youtube.com/watch?v=keL679HlDwU
    - **Duración / Vistas:** 20:00 | ~5.5K vistas
    - **Qué aprende la IA:** Precarga de animaciones (`ContentProvider:PreloadAsync`) para eliminar retrasos en el primer bloqueo/parry y estados de guardia autoritativos.

11. **Combat Tutorial V2 #21 - Guard Breaking | Roblox Studio** — *Liam 🌈*
    - **Enlace:** https://www.youtube.com/watch?v=lCy-4tc7Z_M
    - **Duración / Vistas:** 15:00 | ~3.8K vistas
    - **Qué aprende la IA:** Ruptura de guardia (**Guard Break** / barra de postura llena o golpe pesado M2 contra bloqueo), stun prolongado y ventana de castigo crítico.

12. **Roblox How To Make A Combat System (REWORKED)** — *SushiMaster*
    - **Enlace:** https://www.youtube.com/playlist?list=PLam4UCb4VtQD4S166Y8hRA8L7BDoXWStt
    - **Formato:** Playlist de 9 videos (ej. Ep. 1: 25:47; Ep. 2 Blocking: 14:50)
    - **Qué aprende la IA:** Interacción completa entre M1, bloqueo, interrupciones y limpieza de estados cuando un jugador recibe daño mientras bloquea.

---

## Sub-módulo 1.3 · Dash Direccional, Dodge, i-Frames, Stun, Knockback y Ragdoll (5)

13. **How To Make DASHES Like A PRO | Roblox Studio** — *Ludius*
    - **Enlace:** https://www.youtube.com/watch?v=MAEXJh5SCRM
    - **Duración / Vistas:** 8:49 | ~101K vistas
    - **Qué aprende la IA:** Dash direccional ágil usando `LinearVelocity` / control suave de impulso con curvas de desaceleración y sincronización de animación.

14. **Roblox Advanced Dash System [2024!!]** — *SxS Scripting*
    - **Enlace:** https://www.youtube.com/watch?v=84233rrWZcw
    - **Duración / Vistas:** 6:11 | ~98K vistas
    - **Qué aprende la IA:** Detección de dirección relativa a la cámara (adelante, atrás, izquierda, derecha), cooldowns y fluidez de esquive para combate moderno.

15. **Battlegrounds Combat System Tutorial (Part2) [Ragdoll, Stun, Knockback, etc...]** — *The Tomato*
    - **Enlace:** https://www.youtube.com/watch?v=5owm3Ok1zgc
    - **Duración / Vistas:** 12:48 | ~44K vistas
    - **Qué aprende la IA:** Implementación conjunta de **Stun** (reducción temporal de `WalkSpeed`/`JumpPower` o bloqueo FSM), empuje direccional (**Knockback**) y **Ragdoll** en finishers.

16. **How to Make Ragdoll Knockback in Roblox | Roblox Tutorial** — *MajesticDev*
    - **Enlace:** https://www.youtube.com/watch?v=RnXKmpmEJ3s
    - **Duración / Vistas:** 5:39 | ~135K vistas
    - **Qué aprende la IA:** Combinar física de ragdoll con impulsos de impacto para ataques pesados o golpes finales de combo sin atravesar paredes.

17. **Roblox Approved Ragdoll System ! (Roblox Studio Tutorial)** — *Albert_Dev*
    - **Enlace:** https://www.youtube.com/watch?v=C7wsyVQ-v4Q
    - **Duración / Vistas:** 4:53 | ~7K vistas
    - **Qué aprende la IA:** Módulo de ragdoll estable usando `BallSocketConstraint` y `HumanoidStateType.Physics`, evitando que el personaje salga volando (*flinging*) o quede atascado en el suelo.

---

## Sub-módulo 1.4 · Hitboxes Modernas (`GetPartBoundsInBox`, `Shapecast`) y Lag Compensation (6)

18. **How To Script Hitboxes Properly | Roblox Studio** — *Ludius*
    - **Enlace:** https://www.youtube.com/watch?v=gmz904QpfxU
    - **Duración / Vistas:** 6:16 | ~75K vistas
    - **Qué aprende la IA:** Por qué jamás usar `.Touched` en melee y cómo construir hitboxes limpias con consultas espaciales y deduplicación de objetivos por golpe.

19. **How to create a hitbox in Roblox with Spatial Query and OverlapParams** — *Knineteen19*
    - **Enlace:** https://www.youtube.com/watch?v=BsC8px_oXdM
    - **Duración / Vistas:** 8:23 | ~37K vistas
    - **Qué aprende la IA:** Uso profundo de `WorldRoot` Spatial Queries (`GetPartBoundsInBox`, `GetPartBoundsInRadius`) y configuración reutilizable de `OverlapParams`.

20. **Bye-bye Raycasting! There's a new kid on the block...** — *Crusherfire*
    - **Enlace:** https://www.youtube.com/watch?v=EIOwGMZYidw
    - **Duración / Vistas:** 15:00 | ~87K vistas
    - **Qué aprende la IA:** Dominio completo de las APIs modernas **Shapecast** (`Blockcast`, `Spherecast`, `Shapecast`) para barridos volumétricos de armas pesadas y proyectiles mágicos.

21. **Raycasts and shapecasts | Roblox Studio** — *Roblox Studio in a Minute*
    - **Enlace:** https://www.youtube.com/watch?v=gCkMA6_VIjE
    - **Duración / Vistas:** 3:26 | ~8.5K vistas
    - **Qué aprende la IA:** Comparativa técnica rápida para elegir correctamente entre `Raycast`, `Blockcast` y `Spherecast` según la geometría del ataque.

22. **How to ACTUALLY make good hitboxes | Roblox Studio Tutorial** — *endermag*
    - **Enlace:** https://www.youtube.com/watch?v=-oVHaPCOIf4
    - **Duración / Vistas:** 14:48 | ~9.6K vistas
    - **Qué aprende la IA:** Solución a los fallos típicos de "golpes fantasma" en combate en movimiento: ventanas multi-tick, posicionamiento relativo al `HumanoidRootPart` y filtrado limpio.

23. **How to make hitboxes with no delay [ROBLOX STUDIO]** — *NikkiDZN*
    - **Enlace:** https://www.youtube.com/watch?v=xjhJXqvzE-w
    - **Duración / Vistas:** 1:28 | ~25K vistas
    - **Qué aprende la IA:** Patrón de hitbox predicha en cliente + validación de distancia/ángulo en servidor para eliminar la sensación de retraso con ping alto.

---

## Sub-módulo 1.5 · Magia, Proyectiles Raycast, Habilidades `[Z]`/`[X]` y Cooldowns (6)

24. **Roblox Studio | Advanced Projectile Tutorial** — *veraktt*
    - **Enlace:** https://www.youtube.com/watch?v=GtqFcyFgIXQ
    - **Duración / Vistas:** 25:00 | ~38K vistas
    - **Qué aprende la IA:** Proyectiles mágicos fluidos renderizados en el cliente (cero lag visual) sincronizados con simulación matemática y detección Raycast en el servidor.

25. **How to make an ADVANCED PROJECTILE? | Roblox Studio** — *JustBeamu*
    - **Enlace:** https://www.youtube.com/watch?v=00LKLVLPZW8
    - **Duración / Vistas:** 29:00 | ~50K vistas
    - **Qué aprende la IA:** Arquitectura modular de proyectiles con trayectorias/gravedad, replicación de VFX, detección de colisión con superficies y limpieza garantizada.

26. **Advanced Projectile Hitbox Tutorial - Roblox (Raycasts)** — *Fusionet*
    - **Enlace:** https://www.youtube.com/watch?v=eWwLylQNd1U
    - **Duración / Vistas:** 43:00 | ~4K vistas
    - **Qué aprende la IA:** Simulación continua frame a frame (anti-*tunneling*) para hechizos de alta velocidad (tipo rayos mágicos *Zoltraak* o lanzas de hielo) que jamás atraviesan enemigos delgados.

27. **The ONLY Raycasting Tutorial You'll EVER NEED** — *script_ing*
    - **Enlace:** https://www.youtube.com/watch?v=YipkISTwGlc
    - **Duración / Vistas:** 23:00 | ~76K vistas
    - **Qué aprende la IA:** Masterclass de `RaycastParams`, vectores de dirección, normales de impacto (para orientar impactos mágicos y cráteres sobre paredes/suelo) y filtrado preciso.

28. **How to make Ability/Skill under 5 Minutes | Roblox studio** — *TankunCodingYT*
    - **Enlace:** https://www.youtube.com/watch?v=Mktaip_WuVY
    - **Duración / Vistas:** 4:59 | ~389K vistas
    - **Qué aprende la IA:** Estructura rápida de habilidades activadas por tecla (`[Z]`, `[X]`, `[C]`), gestión de cooldowns en servidor y disparo de VFX sincronizado.

29. **How To Make A BATTLEGROUNDS GAME In Roblox - 2024** — *polarisprog*
    - **Enlace:** https://www.youtube.com/playlist?list=PLH1di03gos6aX70lrhAVRittXJZaUA9dO
    - **Formato:** Playlist (ej. Ep. 1: 27:06)
    - **Qué aprende la IA:** Arquitectura completa de *movesets* intercambiables (ideal para cambiar habilidades `[Z]`/`[X]` según el arma Melee o Mágica equipada).

---

## Sub-módulo 1.6 · Armas `Motor6D`, Combos Aéreos (Uptilt/Downslam) e IA de Jefes y Enemigos (8)

30. **How To Make Weapons Like A Pro | Roblox Studio** — *Ludius*
    - **Enlace:** https://www.youtube.com/watch?v=TB5maVsu5V0
    - **Duración / Vistas:** 9:10 | ~250K vistas
    - **Qué aprende la IA:** Equipar espadas, guadañas y báculos mediante **`Motor6D`** en vez de `Weld` rígido, habilitando animaciones independientes del arma respecto a la mano.

31. **Tutorial del sistema de combate avanzado en Roblox - Parte 1** — *Ampro*
    - **Enlace:** https://www.youtube.com/watch?v=CG_kfH4QJ7w
    - **Duración / Vistas:** 21:00 | ~279K vistas
    - **Qué aprende la IA:** Combos M1 de 5 golpes, reseteo de secuencia y lanzamientos aéreos (*uptilt*) bien integrados en la cadena de golpes.

32. **Battlegrounds Combat System Tutorial [Part 3] [DownSlam, UpperCut]** — *The Tomato*
    - **Enlace:** https://www.youtube.com/watch?v=6u1-VkpnSsw
    - **Duración / Vistas:** 13:53 | ~59K vistas
    - **Qué aprende la IA:** Combate aéreo controlado: detección de salto para activar **Uppercut** o **Downslam**, impulso vertical y protección al caer.

33. **Combat System Tutorials (Serie de 44 Episodios)** — *Liam 🌈*
    - **Enlace:** https://www.youtube.com/playlist?list=PL172DVXnGg6UkDeNSm65hphjnidt3zFe7
    - **Formato:** Playlist de 44 videos (ej. Ep. 1 Equipping: 25:14; Ep. 9 Hitboxes: 15:56)
    - **Qué aprende la IA:** Referencia paso a paso a gran escala cubriendo equipamiento de armas, múltiples estilos, animaciones, hitboxes y sistemas defensivos.

34. **How to Make a Boss Fight in Roblox Studio (Parry, Dodge, Stun & Rage Phase)** — *MrWonderHow*
    - **Enlace:** https://www.youtube.com/watch?v=ycqx8DUniW4
    - **Duración / Vistas:** 22:00 | ~8.9K vistas
    - **Qué aprende la IA:** Arquitectura de **Jefes RPG** con fases de combate, telegrafiado de ataques para que el jugador pueda hacer Parry o Dodge, estados de stun y fase de furia (*Rage Phase*).

35. **NPC AI - How to Create a Finite State Machine for AI** — *SimTek Game Development*
    - **Enlace:** https://www.youtube.com/watch?v=4tGM1Ac5fcI
    - **Duración / Vistas:** 25:00 | ~18K vistas
    - **Qué aprende la IA:** Máquinas de Estado orientadas a objetos para enemigos NPC (patrullar, detectar rango, perseguir, atacar, retroceder/recuperarse) sin scripts spaghetti.

36. **How to make guard NPCs using a state machine** — *Roblox Creators (Oficial)*
    - **Enlace:** https://www.youtube.com/watch?v=nlVpAZEkxgo
    - **Duración / Vistas:** 8:25 | ~69K vistas
    - **Qué aprende la IA:** Patrón oficial de Roblox con Luau tipado para FSM de NPCs que patrullan, persiguen y defienden zonas con bajo costo de CPU.

37. **Why you need to be using behaviour trees for NPC's // Roblox studio Tutorial** — *pluggnsb*
    - **Enlace:** https://www.youtube.com/watch?v=TxdnHeH1iYc
    - **Duración / Vistas:** 8:35 | ~34K vistas
    - **Qué aprende la IA:** **Behavior Trees** para enemigos inteligentes (ej. magos enemigos que mantienen distancia y lanzan barrera defensiva si el jugador se acerca).

---

## Reglas No Negociables de Combate para la IA

- **Cero `.Touched`** en golpes melee o proyectiles rápidos → usar `GetPartBoundsInBox`, `Blockcast` o `Spherecast` con `OverlapParams`/`RaycastParams`.
- **FSM Autoritativa + Input Buffer (~120–140 ms)** → ningún ataque se dispara en `Staggered`, `Dead` o `Blocking`; los inputs tempranos se encolan y ejecutan en el primer frame libre.
- **Validación Direccional con `DotProduct`** → Parry y Blocking solo bloquean ataques dentro del arco frontal (`DotProduct > 0` o ángulo configurado); los golpes por la espalda rompen o atraviesan guardia.
- **Armas con `Motor6D` y cero scripts dentro de `Tool`** → toda la lógica vive en `CombatService` / `CombatController` y los datos en `WeaponData`.
- **Anti-Stunlock y Equilibrio Melee vs. Magia** → *Diminishing Returns*, knockback de finalizador, barreras mágicas sensibles a daño físico/postura y proyectiles con *startup* legible.
