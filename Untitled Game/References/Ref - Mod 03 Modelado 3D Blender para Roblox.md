# Ref — Mod 03: Modelado 3D en Blender para Roblox RPG (Armas, Personajes y Rigging)

> Back to: [[References Index]] | [[Ref - Manual Maestro y Reglas de Produccion IA]] | [[00 Start Here]]
> Related Systems: [[3D Assets & Animation Pipeline]] | [[Race System]] | [[Combat System]] | [[World & Exploration System]]

- **Date Added:** 2026-12-25
- **Source File:** `References/Academia_IA_Roblox_RPG/03_Modelado_3D_Blender_para_Roblox.md`
- **Total Resources:** 7 videos/playlists verificados de YouTube
- **Tags:** `#reference` `#blender` `#3d-modeling` `#weapons` `#rigging` `#weight-painting` `#texturing`

---

## 1. Qué contiene este módulo

Pipeline completo desde Blender hasta Roblox Studio para activos estilizados de fantasía: personajes low-poly estilizados, armas RPG (espadas, báculos, hachas, grimorios), texturizado hand-painted / paletas UV, rigging con huesos compatibles con Roblox, weight painting y movimiento secundario de túnicas/capas.

### Catálogo de Videos y Playlists

| # | Título | Canal | Formato | Enlace | Qué aporta |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | Cómo crear personajes low poly estilizados en Blender | lacruzo | Video (23:46) | [YouTube](https://www.youtube.com/watch?v=-XYryP_GU8o) | Modelado low-poly estilizado, proporciones expresivas, UV unwrapping y texturizado *hand-painted* |
| 2 | LEARN LOW POLY Character Modeling - Blender 3.5 Full Course | Imphenzia | Video (2:00:46) | [YouTube](https://www.youtube.com/watch?v=PTWV67qUX2k) | Pipeline completo: extrusión limpia, **paletas UV** ultra eficientes, armaduras, IK rigging, weight painting y FBX |
| 3 | Full Blender Character Modeling Tutorial Series | Crashsune Academy | Playlist (14 videos) | [YouTube](https://www.youtube.com/playlist?list=PLcaQc6eQjXCxWXmn5jxE_GTOft9ZxChu1) | Anatomía estilizada y topología limpia para deformación en hombros, codos y rodillas |
| 4 | Creating a 3D character in Blender - Rigging & Weight Painting | sorry stacy | Video (24:00) | [YouTube](https://www.youtube.com/watch?v=kssTxoyd_C8) | Weight painting limpio, restricciones IK/FK y *damped track* para capas, mangas y túnicas |
| 5 | How To Make ANY Sword In 8 Minutes | mojoGameDev | Video (10:55) | [YouTube](https://www.youtube.com/watch?v=vq8S_0p_tZU) | Flujo rápido para armas RPG con siluetas memorables (hoja, guarda, empuñadura, pomo) |
| 6 | Cómo hacer una espada en 10 minutos | Kingkade 3D | Video (10:49) | [YouTube](https://www.youtube.com/watch?v=stPP7zdKya0) | Biselado (*bevel*), bordes duros vs. suaves (*Shade Auto Smooth*) y proporciones sólidas |
| 7 | How to Rig a Roblox Character In Blender | Johny 3d | Video (3:25) | [YouTube](https://www.youtube.com/watch?v=Efa7QSpIIjM) | Nombres de huesos y jerarquía exacta para rigs compatibles con Roblox Studio |

---

## 2. Estudio y Desglose para Roblox

### Mecánicas & Integración Técnica en Studio
- **Armas (`MeshPart` + `Motor6D`):**
  - El **origen/pivote en Blender** DEBE colocarse exactamente en el punto de agarre (empuñadura de la espada o agarre central del báculo), orientado de forma consistente para todos los modelos.
  - Exportar en `.fbx` o `.glb` siempre después de `Ctrl + A` → **Apply Scale & Rotation**.
- **Razas y Personajes:**
  - Accesorios raciales (orejas de elfo, proporciones de enano, cuernos opcionales, túnicas, capas) deben construirse respetando la escala R15/rig custom y con topología que no se rompa al girar hombros y torso durante ataques.

### Estilo Visual y Texturizado
- **Silueta antes que micro-detalle:** En tercera persona a 30 studs, la silueta de un báculo mágico o una espada ancha debe leerse de inmediato.
- **Texturizado con alma (sin plástico plano):**
  - Opción A (Rendimiento máximo): **Paletas de color UV con gradientes** (técnica de Imphenzia) para props y armas estilizadas.
  - Opción B (Héroe / Arma principal): **Texturas hand-painted** o mapas PBR en `SurfaceAppearance` (Albedo + Roughness + Metalness + Normal).

### Presupuesto Poligonal Recomendado
- **Límite duro de Roblox por `MeshPart`:** 20,000 triángulos (si se supera, Roblox decima la malla automáticamente y arruina la topología).
- **Nuestro presupuesto objetivo de producción:**
  - Armas (espadas, hachas, báculos, grimorios): **500 – 2,500 tris**
  - Personajes / Enemigos / NPCs: **2,000 – 5,000 tris**
  - Props de entorno: **100 – 1,500 tris**

### Scripting / Pipeline Ideas (Blender MCP + Roblox Studio MCP)
- Podemos usar Blender (incluso vía MCP de Blender) para prototipar armas/props respetando origen, escala y conteo de triángulos antes de importarlos a Roblox Studio.
- En Studio, configurar `CollisionFidelity = Box` o `Hull` para armas/decorado (nunca `PreciseConvexDecomposition` innecesario) y `CanCollide = false` en las mallas de armas equipadas.

---

## 3. Investigación y Fuentes

- **Límites de `MeshPart` y `SurfaceAppearance` en Roblox:**
  - El límite técnico de un `MeshPart` estándar es de **20,000 triángulos** (~65,535 vértices); superarlo provoca decimación forzada.
  - `SurfaceAppearance` (hijo de `MeshPart`) acepta mapas PBR de Color (Albedo), Normal (OpenGL tangent-space), Roughness y Metalness sin alterar propiedades físicas.
  - Fuente: [Roblox Creator Docs — SurfaceAppearance & Mesh Specifications](https://create.roblox.com/docs/art/modeling/specifications)

---

## 4. Checklist de Validación (Antes de importar cualquier modelo 3D)

- [ ] ¿La silueta del arma/personaje se distingue claramente a distancia en tercera persona?
- [ ] ¿Está dentro del presupuesto (500–2,500 tris armas; 2,000–5,000 tris personajes)?
- [ ] ¿Se aplicó `Ctrl + A` (Scale y Rotation) y las normales apuntan hacia afuera (*Recalculate Outside*)?
- [ ] ¿El origen/pivote del arma está exactamente en la empuñadura?
- [ ] ¿Tiene UV limpio y textura hand-painted / paleta UV / `SurfaceAppearance` (no plástico liso)?
- [ ] ¿Los huesos y weights en articulaciones (hombros, codos, rodillas, capas) se deforman sin picos?

---

## 5. Takeaways for [Game Name]

- **Identidad visual estilo *Frieren*:** La combinación de **low-poly estilizado + texturas hand-painted / gradientes suaves** (lacruzo + Imphenzia) encaja perfecto con la estética anime-fantasía contemplativa y mantiene 60 FPS incluso en combates con varios jugadores.
- **Armas icónicas y diferenciadas:** Las espadas/hachas melee deben transmitir peso y acero trabajado; los báculos y grimorios mágicos deben tener siluetas limpias (aros, gemas, grabados) que se complementen con los VFX del [[Ref - Mod 05 VFX y Efectos Visuales]].
- **Razas distinguibles sin gacha:** Con un pipeline modular de accesorios/proporciones en Blender, podremos dar personalidad real a cada raza elegible en [[Race System]] sin costos absurdos de rendimiento.
