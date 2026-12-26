# 03 · Animaciones — Bloque 2: Especialización, Procedural, Cinemática y Scripting Avanzado (44 Videos Verificados)

> **Complemento directo de** [02_Animaciones_y_Game_Feel_Avanzado.md](./02_Animaciones_y_Game_Feel_Avanzado.md) (27 recursos) — **Cero duplicados**. Entre ambos bloques suman **71 recursos verificados de animación y Game Feel** para Roblox Action RPG.
>
> **Objetivo para la IA:** Llevar las animaciones del prototipo de *Puños* al nivel de un Action RPG completo: armas pesadas a dos manos (espadones, guadañas, lanzas), conjuros y báculos mágicos, saltos/aterrizajes, monstruos y jefes con rigs personalizados (`AnimationController`), animación procedural e **`IKControl`** en Luau, cámaras cinematográficas y *finishers* de 2 rigs, física secundaria (capas/cabello) y scripting avanzado de `AnimationTrack` (`AnimationPriority`, *blending*, pesos y reemplazo del script `Animate`).

---

## Sub-módulo 3.1 · Armas Pesadas, Espadones, Guadañas, Lanzas y Combate a Dos Manos (6)

1. **Working with Weapons | Two Handed Swords** — *Cascadeur*
   - **Enlace:** https://www.youtube.com/watch?v=LNAEFV_X4aU
   - **Duración / Vistas:** 16:00 | ~43K vistas
   - **Qué aprende la IA:** Rigging, alineación de ambas manos y transferencia de peso corporal para animar espadones y armas pesadas a dos manos sin que se vean livianas o flotantes.

2. **Comfortable two-handed weapon rig | Blender tutorial** — *Kridaran Art*
   - **Enlace:** https://www.youtube.com/watch?v=PnM_owhbhb0
   - **Duración / Vistas:** 8:13 | ~10K vistas
   - **Qué aprende la IA:** Configuración de restricciones (*constraints*) en Blender para bloquear cómodamente las dos manos a un espadón, lanza o guadaña (`M13`/`M25`) durante giros amplios.

3. **Animating HEAVY Weight (Objects, Punches, Throwing)** — *Sir Wade Neistadt*
   - **Enlace:** https://www.youtube.com/watch?v=ZYKAMCZq2UI
   - **Duración / Vistas:** 10:16 | ~63K vistas
   - **Qué aprende la IA:** Mecánica corporal para vender masa real: retardo de la punta del arma (*drag*), compromiso del centro de gravedad, frenado pesado y recuperación con inercia.

4. **How to ANIMATE SWORD COMBAT Part 1** — *Gogan*
   - **Enlace:** https://www.youtube.com/watch?v=sBNDzqO8ZT8
   - **Duración / Vistas:** 1:17:15 | ~17K vistas
   - **Qué aprende la IA:** Masterclass extendida de 77 minutos cubriendo planeación, *blocking*, ritmo, espaciado y pulido de una secuencia completa de 4 golpes con espada.

5. **How to Animate Weapons in Roblox V2 (Tutorial)** — *Draco*
   - **Enlace:** https://www.youtube.com/watch?v=0wD04pZtedk
   - **Duración / Vistas:** 5:02 | ~3.9K vistas
   - **Qué aprende la IA:** Flujo actualizado para montar y animar armas adjuntas entre Roblox Studio, Moon Animator y Blender sin desfasar pivotes.

6. **How to Animate WEAPONS | Moon Animator Tutorial** — *cherrier*
   - **Enlace:** https://www.youtube.com/watch?v=fEx7pJunN84
   - **Duración / Vistas:** 3:05 | ~18K vistas
   - **Qué aprende la IA:** Cómo animar tanto armas de una sola pieza como armas multiparte (ej. guadañas articuladas o báculos con cristales giratorios) en Moon Animator.

---

## Sub-módulo 3.2 · Magia, Báculos, Orbes Catalizadores y Movimientos Especiales Anime (5)

7. **VFX Academy: How to use Moon Animator for Roblox VFX** — *Plebarae*
   - **Enlace:** https://www.youtube.com/watch?v=2J5n4xqUf3s
   - **Duración / Vistas:** 7:18 | ~60K vistas
   - **Qué aprende la IA:** Cómo coreografiar la postura del personaje junto con mallas de hechizos, círculos mágicos y proyectiles dentro de Moon Animator para que magia y cuerpo respiren al unísono.

8. **HOW TO Make Anime Moves In Blender! | Easy VFX Tutorial!** — *BlenderBuilder*
   - **Enlace:** https://www.youtube.com/watch?v=3_TB6R_FeDE
   - **Duración / Vistas:** 4:27 | ~282K vistas
   - **Qué aprende la IA:** Animación y temporización de movimientos especiales estilo anime en Blender para habilidades `[Z]`/`[X]` de alto impacto.

9. **How to make Impact Frames EASILY!** — *Maplestorm*
   - **Enlace:** https://www.youtube.com/watch?v=pS6UkQJYvKI
   - **Duración / Vistas:** 16:51 | ~40K vistas
   - **Qué aprende la IA:** Tres técnicas distintas para crear *Impact Frames* anime limpios en Roblox en el instante exacto en que se libera un conjuro definitivo o un Guard Break.

10. **Tutorial: How to add Animation Events to Create Magic Spells in Your Game** — *Infinity PBR • Magic Pig Games*
    - **Enlace:** https://www.youtube.com/watch?v=5hp9H0t1gP4
    - **Duración / Vistas:** 5:46 | ~3K vistas
    - **Qué aprende la IA:** Principio universal de eventos de animación para magia: separar las fases *CastCharge*, *CastRelease* y *CastRecovery* para que el hechizo nazca en el frame exacto del gesto.

11. **Catalyst Attacks/Abilities - Part 1 - Intro** — *Christopher Hsing*
    - **Enlace:** https://www.youtube.com/watch?v=-OXt8Cmt0Jc
    - **Duración / Vistas:** 9:45 | ~1.2K vistas
    - **Qué aprende la IA:** Coreografía, siluetas y lenguaje corporal para armas tipo **catalizador / orbe / grimorio** (ideal para los orbes flotantes y báculos mágicos `G01`–`G25`).

> *Nota:* Para el scripting de activación de habilidades `[Z]`/`[X]`, consultar también el video de *TankunCodingYT* en [01_Sistema_de_Combate_Avanzado.md](./01_Sistema_de_Combate_Avanzado.md) (Sub-módulo 1.5).

---

## Sub-módulo 3.3 · Saltos, Aterrizajes (*Landings*) y Transiciones de Movilidad (3)

12. **Advanced Movement Tutorial | Part 4 | Landing Animations | Roblox Studio** — *KatanaBladeHD*
    - **Enlace:** https://www.youtube.com/watch?v=5K-Md7m3kQw
    - **Duración / Vistas:** 12:15 | ~10K vistas
    - **Qué aprende la IA:** Cómo detectar velocidad vertical / altura de caída en Luau y disparar animaciones de aterrizaje ligero vs. pesado con *blending* suave al tocar el suelo.

13. **Blender 2.83 : Jumping Animations Tutorial (In 2 Minutes!!!)** — *Royal Skies*
    - **Enlace:** https://www.youtube.com/watch?v=UEU7EPmpoJA
    - **Duración / Vistas:** 2:28 | ~64K vistas
    - **Qué aprende la IA:** Las 4 poses esenciales de un salto creíble en Blender: compresión previa (*crouch*), despegue explosivo, ápice en el aire y absorción al aterrizar.

14. **How To Animate A Jump Animation (Episode 15)** — *BrianKouhi*
    - **Enlace:** https://www.youtube.com/watch?v=VvTEovuTCgA
    - **Duración / Vistas:** 7:27 | ~62K vistas
    - **Qué aprende la IA:** Curvas de gravedad en el Graph Editor (*hang-time* realista en el punto más alto y aceleración progresiva en la caída).

> *Nota:* Para animaciones sincronizadas con scripts de **Dash direccional** y **Parry/Blocking**, ver también *Ludius*, *SxS Scripting* y *Verity* en [01_Sistema_de_Combate_Avanzado.md](./01_Sistema_de_Combate_Avanzado.md) (Sub-módulos 1.2 y 1.3).

---

## Sub-módulo 3.4 · Rigs Personalizados, Monstruos, Cuadrúpedos y Jefes (`AnimationController`) (6)

15. **How to import custom models and animations in Roblox Studio** — *complexequilibria*
    - **Enlace:** https://www.youtube.com/watch?v=PxJVmfZXWj8
    - **Duración / Vistas:** 2:51 | ~51K vistas
    - **Qué aprende la IA:** Importación limpia de criaturas/jefes personalizados con su esqueleto y animaciones desde Blender a Roblox Studio vía `.fbx`.

16. **!!Bone animations in Roblox!!** — *Sirius Kawana*
    - **Enlace:** https://www.youtube.com/watch?v=pvzAeZ7sess
    - **Duración / Vistas:** 3:47 | ~11K vistas
    - **Qué aprende la IA:** Flujo de mallas deformables (*Skinned Meshes* / `Bone`) en Roblox Studio para enemigos orgánicos, dragones, tentáculos o capas animadas con huesos.

17. **Animation Controller - Roblox Scripting Tutorial** — *Suphi Kaner*
    - **Enlace:** https://www.youtube.com/watch?v=ZPviBfpPloE
    - **Duración / Vistas:** 24:00 | ~21K vistas
    - **Qué aprende la IA:** Uso profesional en Luau de `AnimationController` + `Animator` para mover modelos y jefes no-humanoides sin el costo de rendimiento de un `Humanoid`.

18. **ROBLOX ANIMATION CONTROLLER | NON-HUMANOID RIGS** — *PrizeCP Roblox*
    - **Enlace:** https://www.youtube.com/watch?v=Wcd2xUdTvNg
    - **Duración / Vistas:** 7:00 | ~8.7K vistas
    - **Qué aprende la IA:** Configuración práctica de carga y reproducción de `AnimationTrack` en rigs no-humanoides (ej. cofres Mimic, gólems, puertas mágicas, bestias).

19. **How to Rig a Four-Legged Animal in Blender | Rigify Quadruped Tutorial** — *What Make Art*
    - **Enlace:** https://www.youtube.com/watch?v=x7mb93MN_bg
    - **Duración / Vistas:** 5:31 | ~36K vistas
    - **Qué aprende la IA:** Creación rápida de un rig cuadrúpedo limpio en Blender para monstruos y jefes bestiales del bestiario.

20. **How to animate an animal WALK cycle** — *Kuzillon*
    - **Enlace:** https://www.youtube.com/watch?v=fzaSRNTbJX8
    - **Duración / Vistas:** 4:56 | ~70K vistas
    - **Qué aprende la IA:** Orden de pisadas, balanceo de columna y peso delantero/trasero para que un monstruo cuadrúpedo no se vea deslizando sobre el suelo.

---

## Sub-módulo 3.5 · Animación Procedural e `IKControl` Dinámico en Roblox Luau (6)

21. **Inverse Kinematics | Roblox Studio IK guide** — *Paul1Rb*
    - **Enlace:** https://www.youtube.com/watch?v=iWRlgOw8fW4
    - **Duración / Vistas:** 6:03 | ~82K vistas
    - **Qué aprende la IA:** Uso nativo de la instancia `IKControl` de Roblox para plantar pies en terrenos inclinados/escaleras y apuntar brazos dinámicamente hacia un objetivo.

22. **Inverse Kinematics, HingeConstraint - Roblox Scripting Tutorial** — *Suphi Kaner*
    - **Enlace:** https://www.youtube.com/watch?v=8fV-XOOj6O4
    - **Duración / Vistas:** 59:03 | ~88K vistas
    - **Qué aprende la IA:** Clase maestra de 59 minutos sobre programación de cinemática inversa (`IKControl`), restricciones físicas y control procedural de articulaciones en Luau.

23. **How to USE Inverse Kinematics in Roblox Studio** — *Rustysillyband*
    - **Enlace:** https://www.youtube.com/watch?v=LeMQfVy-YC8
    - **Duración / Vistas:** 10:28 | ~29K vistas
    - **Qué aprende la IA:** Configuración por código de `ChainRoot`, `EndEffector`, `Target` y `Pole` en `IKControl` para evitar que codos y rodillas se doblen al revés.

24. **How To EASILY Make Procedural Animations In Roblox** — *Roox4*
    - **Enlace:** https://www.youtube.com/watch?v=DPpAsjUr278
    - **Duración / Vistas:** 6:46 | ~365K vistas
    - **Qué aprende la IA:** Método en 4 pasos con Raycasts para animar pasos procedurales en tiempo real (ideal para monstruos arácnidos, gólems o pies adaptándose a rocas).

25. **How to make a Directional Movement System on Roblox Studio** — *devdump*
    - **Enlace:** https://www.youtube.com/watch?v=aP_VzBxrPOA
    - **Duración / Vistas:** 7:06 | ~382K vistas
    - **Qué aprende la IA:** Inclinación procedural del torso (*character leaning/tilt*) según la dirección de movimiento y giro en `RenderStepped` para hacer que correr y esquivar se sientan ultra fluidos.

26. **Rotate Head to Camera Direction! - Roblox (Motor6D CFrame and Trigonometry)** — *okeanskiy*
    - **Enlace:** https://www.youtube.com/watch?v=mdXRnNb0S6o
    - **Duración / Vistas:** 14:49 | ~195K vistas
    - **Qué aprende la IA:** Rotación suave de cabeza y torso superior hacia la dirección de cámara/apuntado usando `Motor6D.C0` y trigonometría (crucial para apuntar báculos mágicos hacia arriba o abajo sin crear 20 animaciones separadas).

---

## Sub-módulo 3.6 · Cámaras Animadas, Cutscenes de Jefes y *Finishers* de 2 Rigs (6)

27. **How to USE/ANIMATE your CAMERA in MOON ANIMATOR | In Depth Tutorial!** — *Plutonium*
    - **Enlace:** https://www.youtube.com/watch?v=0s6QCAIEY8A
    - **Duración / Vistas:** 4:31 | ~11K vistas
    - **Qué aprende la IA:** Animación de keyframes de cámara, cambios dinámicos de `FieldOfView` (FOV), encuadre y curvas de velocidad dentro de Moon Animator.

28. **Moon Animator Camera and Export Camera Animation from Blender Tutorial** — *R1N*
    - **Enlace:** https://www.youtube.com/watch?v=Iw9kzUc6R0M
    - **Duración / Vistas:** 8:10 | ~22K vistas
    - **Qué aprende la IA:** Cómo animar una cámara cinematográfica profesional en Blender (con curvas suaves) y exportarla lista para reproducirse en Roblox Studio.

29. **Moon Animator Camera and Export Animation from Blender Tutorial/FOV import** — *Lian*
    - **Enlace:** https://www.youtube.com/watch?v=3DMoT3AARqE
    - **Duración / Vistas:** 4:03 | ~5.6K vistas
    - **Qué aprende la IA:** Transferencia exacta de keyframes de **FOV** junto con la trayectoria de cámara desde Blender hacia Moon Animator/Studio (clave para *zoom-in* anime al castear ultimates).

30. **How to make Cutscenes in Roblox Studio (Camera-Movement/Animations/VFX/Subtitles)** — *Jayyy*
    - **Enlace:** https://www.youtube.com/watch?v=APfRtdLkcYc
    - **Duración / Vistas:** 3:49 | ~123K vistas
    - **Qué aprende la IA:** Reproducción en Luau de cámaras animadas con `CameraType.Scriptable` en `RenderStepped`, sincronizando animaciones de personaje, VFX y subtítulos de presentación de jefes.

31. **How to Animate an ENTIRE SCENE with ROBLOX STUDIO!!!** — *Chicken Nugget Man Official*
    - **Enlace:** https://www.youtube.com/watch?v=HhJxk4Fzneg
    - **Duración / Vistas:** 3:49 | ~201K vistas
    - **Qué aprende la IA:** Coreografía conjunta de múltiples personajes, armas y props dentro de una misma línea de tiempo para escenas de historia o entradas de jefes.

32. **How to ANIMATE 2 Rigs in MOON ANIMATOR | Tutorial #5** — *Plutonium*
    - **Enlace:** https://www.youtube.com/watch?v=BrqFa_6diJc
    - **Duración / Vistas:** 3:40 | ~24K vistas
    - **Qué aprende la IA:** Sincronización cuadro a cuadro de **2 rigs interactuando** (atacante + víctima) para **Ripostes tras Guard Break**, agarres y remates cinematográficos (*Finishers*).

---

## Sub-módulo 3.7 · Maestría en Principios de Animación: Peso, Arcos, *Follow-Through* y Capas/Cabello (6)

33. **12 Principles of Animation (Official Full Series)** — *AlanBeckerTutorials*
    - **Enlace:** https://www.youtube.com/watch?v=uDqjIdI4bF4
    - **Duración / Vistas:** 24:00 | ~16M vistas
    - **Qué aprende la IA:** Referencia definitiva de los 12 principios de animación (Squash & Stretch, Anticipation, Staging, Follow-Through, Slow In/Out, Arcs, Timing, Exaggeration) explicados con ejemplos visuales impecables.

34. **The principles of animation in Blender** — *Pierrick Picaut*
    - **Enlace:** https://www.youtube.com/watch?v=QqBxR1QuemQ
    - **Duración / Vistas:** 16:00 | ~192K vistas
    - **Qué aprende la IA:** Traducción directa de los principios clásicos de animación al entorno 3D de Blender: siluetas legibles en cámara, espaciado y contraste entre poses rápidas y sostenidas.

35. **Blender's animation tool you should always use** — *Pierrick Picaut*
    - **Enlace:** https://www.youtube.com/watch?v=5QAdQwCRbBM
    - **Duración / Vistas:** 13:01 | ~588K vistas
    - **Qué aprende la IA:** Uso de **Motion Paths** en Blender para visualizar en 3D la trayectoria exacta de las manos y la punta de una espada/báculo, corrigiendo quiebres feos y puliendo arcos limpios.

36. **Animating with Arcs** — *The Art of Aaron Blaise*
    - **Enlace:** https://www.youtube.com/watch?v=GHf8ie4Nq9Y
    - **Duración / Vistas:** 6:03 | ~47K vistas
    - **Qué aprende la IA:** Por qué todo movimiento orgánico (espadas, brazos, saltos, giros de cabeza) sigue arcos curvos y cómo eliminar el aspecto rígido de interpolación lineal.

37. **Principles of Animation - Follow Through and Overlapping Action** — *Dsource Ekalpa India*
    - **Enlace:** https://www.youtube.com/watch?v=vVg9fM0I2bA
    - **Duración / Vistas:** 2:08 | ~116K vistas
    - **Qué aprende la IA:** Diferencia entre *Follow-Through* (partes que siguen moviéndose tras frenar el cuerpo) y *Overlapping Action* (desfase temporal entre cadera → torso → hombros → brazos → arma → capa).

38. **Animate fluid / flowing hair with overlap** — *Animate with Dermot*
    - **Enlace:** https://www.youtube.com/watch?v=dDJNzCtp3bg
    - **Duración / Vistas:** 18:00 | ~4.6K vistas
    - **Qué aprende la IA:** Principio de onda en curvas C/S para animar **cabello largo, bufandas, capas y túnicas** con fluidez anime (esencial para una estética estilo *Frieren*).

---

## Sub-módulo 3.8 · Scripting Avanzado de Animaciones en Luau (`AnimationPriority`, Blending, Curve Editor y `Animate`) (6)

39. **Animations (Rigs, Editor, Tracks) - Roblox Advanced Scripting #20 (2024)** — *BrawlDev*
    - **Enlace:** https://www.youtube.com/watch?v=zSK7bOoxuig
    - **Duración / Vistas:** 31:04 | ~124K vistas
    - **Qué aprende la IA:** Referencia completa en Luau sobre `Animator:LoadAnimation()`, `AnimationPriority`, `AdjustSpeed()`, `AdjustWeight()`, `FadeTime`, `GetMarkerReachedSignal` y solución a conflictos de mezcla.

40. **How to Animate NPCs in Roblox Studio** — *GnomeCode*
    - **Enlace:** https://www.youtube.com/watch?v=0295ALTs538
    - **Duración / Vistas:** 7:47 | ~75K vistas
    - **Qué aprende la IA:** Cómo funciona la replicación de animaciones en NPCs vs. jugadores y cómo construir controladores de animación limpios para enemigos del mundo.

41. **How to Change Default Animations in ROBLOX STUDIO (IDLE, WALKING, RUNNING...)** — *script_ing*
    - **Enlace:** https://www.youtube.com/watch?v=sr34MYv35XU
    - **Duración / Vistas:** 7:31 | ~269K vistas
    - **Qué aprende la IA:** Cómo clonar y personalizar el script `Animate` nativo para cambiar dinámicamente las poses de *Idle/Walk/Run/Jump* según el arma equipada o estado de combate.

42. **Roblox Graph Editor Tutorial (for default animator)** — *Snale*
    - **Enlace:** https://www.youtube.com/watch?v=Rm0rGajT5e4
    - **Duración / Vistas:** 3:13 | ~24K vistas
    - **Qué aprende la IA:** Manejo del **Curve Editor / Graph Editor** integrado en el Animation Editor de Roblox Studio para afinar tangentes sin salir de Studio.

43. **Fixing Roblox Action Animation Bugs - Simple Tutorial** — *Dragon DEV*
    - **Enlace:** https://www.youtube.com/watch?v=43NfSyx7Fcw
    - **Duración / Vistas:** 1:29 | ~32K vistas
    - **Qué aprende la IA:** Diagnóstico y solución rápida a los bugs de **Weighted Animation Blending** en Roblox cuando dos animaciones `Action` se promedian a la mitad en vez de sobrescribirse limpiamente (`Action`, `Action2`, `Action3`, `Action4`).

44. **Animations and Animation Editor in Roblox Studio Tutorial 2026** — *deveLOL*
    - **Enlace:** https://www.youtube.com/watch?v=fAQXqkmXt_Y
    - **Duración / Vistas:** 14:31 | ~28K vistas
    - **Qué aprende la IA:** Flujo actualizado 2026 del Animation Editor de Roblox Studio para crear, editar, publicar y reproducir animaciones R6 y R15.

---

## Reglas Técnicas Clave que la IA debe consolidar del Bloque 2

- **Jerarquía estricta de `AnimationPriority` (evitar bugs de blending):**
  - `Idle` → `Enum.AnimationPriority.Idle` (pose de espera / postura de arma)
  - `Walk` / `Run` / `Jump` / `Fall` / `Land` → `Enum.AnimationPriority.Movement`
  - `Block` / `Aim` / `Dash` → `Enum.AnimationPriority.Action`
  - `M1` / `M2` / `SpellCast` → `Enum.AnimationPriority.Action2`
  - `ParrySuccess` / `HitReaction` / `GuardBreakStagger` → `Enum.AnimationPriority.Action3`
  - `Finisher` / `Ultimate` / `Death` → `Enum.AnimationPriority.Action4`
- **Procedural + Keyframe = Calidad AAA:** Combinar animaciones horneadas (Blender/Moon Animator) con capas procedurales ligeras en cliente: inclinación de torso al correr (`devdump`), giro suave de cabeza/torso superior al apuntar hechizos (`okeanskiy`) e `IKControl` para pies en terreno irregular (`Suphi Kaner` / `Paul1Rb`).
- **Enemigos/Jefes no-humanoides sin `Humanoid`:** Usar `AnimationController` + `Animator` para criaturas custom, Mimics, gólems o props animados y ahorrar CPU en servidor.
- **Validación visual con Motion Paths:** En Blender, revisar siempre las trayectorias 3D (*Motion Paths*) de las manos y punta del arma para garantizar arcos limpios y *overlapping action* en capas/túnicas/cabello.
