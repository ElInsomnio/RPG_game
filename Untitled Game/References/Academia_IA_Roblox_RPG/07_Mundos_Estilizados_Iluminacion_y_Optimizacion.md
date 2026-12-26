# Módulo 07 · Mundos Estilizados, Iluminación y Optimización en Roblox Studio

> **Objetivo para la IA:** Crear mundos RPG memorables, atmosféricos y estilizados (estética contemplativa anime/fantasía como *Frieren*: praderas luminosas, bosques de abedules, ruinas cubiertas de musgo y cañones dorados) aprovechando `Lighting`, `Atmosphere`, terreno + assets de Blender, **sin destruir los FPS** en PC o móvil.

---

## Videos Recomendados

### 1. Roblox Studio - Building Tutorial | Environmental Art
- **Canal:** BONES
- **Enlace:** https://www.youtube.com/watch?v=-DoOf32pkPo
- **Duración / Vistas:** 35 min | ~435 k vistas
- **Qué debe aprender la IA:** Flujo profesional en 21 capítulos de **arte ambiental**: *greyboxing* de nivel para probar escala y recorrido, esculpido de terreno, composición de rocas/follaje, puntos de referencia visuales (*landmarks*) y pulido atmosférico.

### 2. El tutorial estilizado DEFINITIVO para ROBLOX Studio
- **Canal:** DatBoiEle
- **Enlace:** https://www.youtube.com/watch?v=YG-IZoKAaQI
- **Duración / Vistas:** 12:27 | ~98 k vistas
- **Qué debe aprender la IA:** Cómo lograr una estética estilizada/anime coherente en Roblox Studio mediante materiales personalizados (`MaterialVariant`), follaje suave, colores armonizados y control de contraste.

### 3. The EASIEST Guide to Making Amazing Terrain (Roblox Studio)
- **Canal:** SmartyRBX
- **Enlace:** https://www.youtube.com/watch?v=CippiATeZ54
- **Duración / Vistas:** 7:17 | ~539 k vistas
- **Qué debe aprender la IA:** Esculpido eficiente de terreno natural, mezclado de biomas, pintado de texturas orgánicas y personalización de colores de terreno (`Terrain:SetMaterialColor`) para escapar del aspecto "Roblox por defecto".

### 4. How I Do Lighting & Atmosphere in Roblox
- **Canal:** RingWorld Studio
- **Enlace:** https://www.youtube.com/watch?v=UlvSrWHESwA
- **Duración / Vistas:** 12:15 | ~81 k vistas
- **Qué debe aprender la IA:** Configuración equilibrada de `Lighting` (`Technology = Future`), `Atmosphere` (`Density`, `Haze`, `Glare`, `Color`, `Decay`), `ColorCorrectionEffect` y `SunRays` para dar profundidad cinematográfica a zonas abiertas.

### 5. MASTER Roblox Lighting With This Video
- **Canal:** Ice Guy
- **Enlace:** https://www.youtube.com/watch?v=j2ZhZv_L38M
- **Duración / Vistas:** 34 min | ~37 k vistas
- **Qué debe aprender la IA:** Guía en 13 capítulos que cubre iluminación exterior, interiores/mazmorras (ruinas, tabernas, sellos antiguos) e iluminación estilizada sin sombras negras duras ni reflejos quemados.

### 6. Your Roblox Game LAGS (and how to fix it)
- **Canal:** Crusherfire
- **Enlace:** https://www.youtube.com/watch?v=YWyJHwynM1M
- **Duración / Vistas:** 39:02 | ~80 k vistas
- **Qué debe aprender la IA:** Ingeniería de rendimiento profunda en 19 capítulos: reducción de *draw calls*, `Occlusion Culling`, `StreamingEnabled`, costo real de los `Humanoids` en NPCs, `Workspace:BulkMoveTo`, colisiones innecesarias y uso de ancho de banda.

### 7. Cómo optimizar el rendimiento en Roblox
- **Canal:** Roblox Creators (Oficial)
- **Enlace:** https://www.youtube.com/watch?v=VDO_amtWfDw
- **Duración / Vistas:** 9:58 | ~126 k vistas
- **Qué debe aprender la IA:** Guía oficial de Roblox para perfilar CPU/GPU con el MicroProfiler, configurar `CollisionFidelity` (`Box`/`Hull` en lugar de `PreciseConvexDecomposition` en decorados), `RenderFidelity` y optimización para dispositivos móviles.

---

## Reglas Clave que la IA debe consolidar de este módulo

- **Greyboxing primero, arte después:** Nunca decorar una zona sin antes probar distancias de Dash, saltos, visibilidad de enemigos y líneas de visión (*sightlines*) en bloques grises.
- **Atmósfera controlada:** Usar `Bloom` sutil (`Intensity` baja, `Threshold` alto) para que solo brillen los hechizos y cristales mágicos; jamás quemar los cielos ni saturar el contraste.
- **Presupuesto técnico de mundo RPG:**
  - `CanCollide = false`, `CanTouch = false`, `CanQuery = false` en follaje, hierba, adornos y mallas puramente decorativas.
  - Desactivar `CastShadow` en pasto, partículas, rocas pequeñas y props lejanos.
  - Activar `StreamingEnabled` en mapas grandes y usar `BulkMoveTo` / `Client-side NPC visuals` cuando haya decenas de enemigos o proyectiles simultáneos.
