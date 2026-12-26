# Módulo 05 · VFX y Efectos Visuales (Particles, Flipbooks, Beams, Trails y Blender Mesh VFX)

> **Objetivo para la IA:** Construir efectos visuales impactantes, legibles en combate y optimizados en Roblox Studio combinando `ParticleEmitter`, **Flipbooks**, `Beam`, `Trail`, luces dinámicas (`PointLight`), y **mallas 3D animadas creadas en Blender** (cortes de espada, barreras hexagonales/facetadas, círculos mágicos, tornados y explosiones elementales).

---

## Videos y Playlists Recomendados

### 1. Complete Beginner's Guide to VFX in Roblox Studio
- **Canal:** Tomiasz
- **Enlace:** https://www.youtube.com/watch?v=RdUMXGgEWxA
- **Duración / Vistas:** 26:39 | ~188 k vistas
- **Qué debe aprender la IA:** Base completa en 8 capítulos sobre todas las propiedades críticas de `ParticleEmitter` (`Squash`, `Size NumberSequence`, `ColorSequence`, `LightEmission`, `LightInfluence`, `Drag`, `ZOffset`), `Beams`, `Trails` y capas de un VFX profesional.

### 2. TUTORIAL DE EMISOR DE PARTÍCULAS (JJS)
- **Canal:** jjsmonkeyman
- **Enlace:** https://www.youtube.com/watch?v=RWLAFmj6bCk
- **Duración / Vistas:** 12:12 | ~194 k vistas
- **Qué debe aprender la IA:** Orientación de partículas (`VelocityPerpendicular`, `FacingCameraWorldUp`), configuración de **Flipbooks** (sprite sheets animadas) y composición de impactos estilo anime/battlegrounds.

### 3. Tutorial de efectos visuales de Roblox
- **Canal:** Jam Pro
- **Enlace:** https://www.youtube.com/watch?v=exWx1kYy0P0
- **Duración / Vistas:** 9:32 | ~184 k vistas
- **Qué debe aprender la IA:** Flujo práctico y limpio para diseñar efectos mágicos y de combate combinando emisiones sincronizadas (`:Emit(n)`), timings de carga y disipación.

### 4. how to make mesh flipbook roblox vfx
- **Canal:** ghxstying
- **Enlace:** https://www.youtube.com/watch?v=ziwM2R2njeA
- **Duración / Vistas:** 36:24 | ~15 k vistas
- **Qué debe aprender la IA:** Técnica avanzada de **Mesh Flipbooks** (secuencias de mallas 3D que cambian frame a frame) para lograr cortes de energía, ondas expansivas y magia estilizada con volumen real en 3D.

### 5. Roblox 3D Mesh VFX Guide - Tornado !
- **Canal:** DazMuky
- **Enlace:** https://www.youtube.com/watch?v=Ro7cra2v6Yw
- **Duración / Vistas:** 26:50 | ~23 k vistas
- **Qué debe aprender la IA:** Pipeline en 9 capítulos desde Blender hasta Roblox Studio: modelado de mallas de VFX, mapeo UV para desplazamiento de textura (*scrolling UVs* / `Beam` sobre malla) e integración en Studio.

### 6. Best VFX Tutorials!!! (Blender & Roblox)
- **Canal:** BlenderBuilder
- **Enlace:** https://www.youtube.com/playlist?list=PLPYM7koeAzDRqywqfs0Nu1jJ8nwFyMScB
- **Formato / Duración:** Playlist de 6 videos (ej. Anime Particles: 7:20, Anime Moves in Blender: 4:27)
- **Qué debe aprender la IA:** Combinación de mallas creadas en Blender con partículas anime en Roblox para ataques especiales y hechizos elementales.

### 7. Vfx Tutorial | roblox studio
- **Canal:** Bazz
- **Enlace:** https://www.youtube.com/playlist?list=PLdAAXiohmg8y0tJE2v2tCKr4UvOlX2dES
- **Formato / Duración:** Playlist de 6 videos (ej. Part 1: 9:06, Part 2: 15:18)
- **Qué debe aprender la IA:** Construcción por capas (*layering*) de efectos complejos: núcleo brillante + energía secundaria + chispas + humo/polvo de piso + onda de choque.

---

## Reglas Clave que la IA debe consolidar de este módulo

- **VFX siempre en el Cliente:** El servidor solo emite un `UnreliableRemoteEvent` con coordenadas, tipo de hechizo y dirección; cada cliente renderiza y destruye sus propios VFX (usando `Debris` o pooling / `Janitor`) para mantener 60 FPS en el servidor.
- **Estructura de 3 fases en cada hechizo/golpe:**
  1. **Anticipación / Carga** (runa/círculo mágico o brillo en el arma que avisa al oponente para hacer Parry/Dodge).
  2. **Impacto / Pico** (destello de alto contraste de 2–4 frames + malla 3D expansiva + `PointLight` breve).
  3. **Disipación** (brasas, humo estilizado o partículas flotantes que se desvanecen suavemente con `Transparency NumberSequence`).
- **Legibilidad antes que ruido visual:** Prohibido llenar la pantalla de `Bloom` cegador o 500 partículas opacas; cada elemento mágico debe tener **geometría y silueta reconocibles** (ej. placas hexagonales para barreras, arcos finos para cortes, anillos concéntricos para impulsos).
