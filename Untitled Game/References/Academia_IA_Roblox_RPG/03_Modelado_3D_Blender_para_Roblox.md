# Módulo 03 · Modelado 3D en Blender para Roblox RPG (Armas, Personajes y Rigging)

> **Objetivo para la IA:** Comprender el pipeline completo de Blender a Roblox Studio para activos estilizados de fantasía (espadas, báculos mágicos, grimorios, armaduras, NPCs y monstruos): topología limpia, bajo conteo de triángulos, UV unwrapping, texturizado estilizado/hand-painted, rigging con esqueletos compatibles con Roblox y exportación correcta (`.fbx` / `.glb`) respetando escala y pivotes.

---

## Videos y Playlists Recomendados

### 1. Cómo crear personajes low poly estilizados en Blender
- **Canal:** lacruzo
- **Enlace:** https://www.youtube.com/watch?v=-XYryP_GU8o
- **Duración / Vistas:** 23:46 | ~1.7 M vistas
- **Qué debe aprender la IA:** Flujo completo en 13 capítulos de modelado low-poly estilizado, proporciones expresivas, UV unwrapping limpio y **texturizado pintado a mano (hand-painted)** ideal para una estética anime/fantasía tipo *Frieren*.

### 2. LEARN LOW POLY Character Modeling - Blender 3.5 Full Course (Model | Rig | Animate | Export)
- **Canal:** Imphenzia
- **Enlace:** https://www.youtube.com/watch?v=PTWV67qUX2k
- **Duración / Vistas:** 2:00:46 | ~389 k vistas
- **Qué debe aprender la IA:** Curso magistral de 2 horas que abarca modelado rápido con extrusión limpia, técnica de paletas UV (ultra eficiente para rendimiento en Roblox), armaduras/accesorios, rigging IK, weight painting y exportación limpia en FBX.

### 3. Full Blender Character Modeling Tutorial Series
- **Canal:** Crashsune Academy
- **Enlace:** https://www.youtube.com/playlist?list=PLcaQc6eQjXCxWXmn5jxE_GTOft9ZxChu1
- **Formato / Duración:** Playlist de 14 videos (ej. Part 1: 14:00, Part 2: 14:49)
- **Qué debe aprender la IA:** Paso a paso estructurado de anatomía estilizada, topología amigable para deformación en articulaciones (hombros, codos, rodillas) y limpieza de malla antes del rigging.

### 4. Creating a 3D character in Blender - Rigging & Weight Painting Tutorial
- **Canal:** sorry stacy
- **Enlace:** https://www.youtube.com/watch?v=kssTxoyd_C8
- **Duración / Vistas:** 24 min | ~134 k vistas
- **Qué debe aprender la IA:** Rigging avanzado, **Weight Painting** sin deformaciones rotas, restricciones IK/FK y movimiento secundario (*damped track*) útil para capas, mangas largas y túnicas de magos.

### 5. How To Make ANY Sword In 8 Minutes | Blender Tutorial
- **Canal:** mojoGameDev
- **Enlace:** https://www.youtube.com/watch?v=vq8S_0p_tZU
- **Duración / Vistas:** 10:55 | ~611 k vistas
- **Qué debe aprender la IA:** Flujo repetible y veloz para modelar espadas y armas RPG con siluetas memorables (hoja, guarda, empuñadura, pomo) manteniendo un presupuesto poligonal óptimo para Roblox.

### 6. Cómo hacer una espada en 10 minutos | Blender
- **Canal:** Kingkade 3D
- **Enlace:** https://www.youtube.com/watch?v=stPP7zdKya0
- **Duración / Vistas:** 10:49 | ~272 k vistas
- **Qué debe aprender la IA:** Técnica limpia de biselado (*bevel*), bordes duros vs. suaves (*Shade Auto Smooth*) y proporciones sólidas para armas medievales/fantasía.

### 7. How to Rig a Roblox Character In Blender
- **Canal:** Johny 3d
- **Enlace:** https://www.youtube.com/watch?v=Efa7QSpIIjM
- **Duración / Vistas:** 3:25 | ~85 k vistas
- **Qué debe aprender la IA:** Configuración específica de esqueletos y nombres de huesos para que un personaje o rig personalizado de Blender funcione correctamente al importarlo en Roblox Studio.

---

## Reglas Clave que la IA debe consolidar de este módulo

- **Presupuesto poligonal y silueta primero:** Antes de añadir micro-detalles que se pierden en tercera persona, la silueta de un báculo o espada debe ser reconocible a 30 studs de distancia. Respetar el límite de triángulos de Roblox (`MeshPart` < 10,000 tris; idealmente 500–2,500 tris para armas y 2,000–5,000 para personajes/enemigos).
- **Aplicar Transformaciones siempre (`Ctrl + A` -> Scale/Rotation)** antes de exportar `.fbx` / `.glb`, orientar el frente consistentemente y colocar el **origen/pivote en el punto de agarre (empuñadura)** de cada arma.
- **Texturizado con personalidad:** Usar `SurfaceAppearance` (Albedo + Roughness + Metalness + Normal) o texturas estilizadas pintadas a mano/degradados sutiles en lugar de plásticos planos sin variación tonal.
