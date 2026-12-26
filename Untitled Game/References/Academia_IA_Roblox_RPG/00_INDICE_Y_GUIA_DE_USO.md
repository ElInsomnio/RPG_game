# Academia IA — Crear un Juego RPG de Alta Calidad en Roblox

Esta carpeta reúne **49 videos y playlists verificados de YouTube**, organizados en **7 módulos especializados**, diseñados específicamente para **enseñarle a una IA** (y servir como base de estudio) a diseñar, programar, modelar, animar, iluminar y pulir un **Action RPG de nivel profesional en Roblox Studio** (alineado con la arquitectura del proyecto *Journey Beyond the End / Proyecto Frieren*).

---

## Mapa de Módulos

| # | Archivo | Enfoque principal | Videos / Playlists |
| :-: | :--- | :--- | :-: |
| 01 | [01_Arquitectura_RPG_y_Luau.md](./01_Arquitectura_RPG_y_Luau.md) | Arquitectura modular en Luau, inventarios modernos (`Janitor`/`Signal`), `ProfileStore`, matemáticas vectoriales (`DotProduct`, `RunService`) | 7 |
| 02 | [02_Sistema_de_Combate_Fluido.md](./02_Sistema_de_Combate_Fluido.md) | Combos M1/M2, Parry, Blocking, Hitboxes precisas (sin `.Touched`), lanzamientos aéreos, FSM y arquitectura anti-lag | 7 |
| 03 | [03_Modelado_3D_Blender_para_Roblox.md](./03_Modelado_3D_Blender_para_Roblox.md) | Modelado 3D low-poly estilizado, espadas y armas RPG, UVs/texturizado hand-painted, rigging y weight painting en Blender para Roblox | 7 |
| 04 | [04_UI_Unica_y_Artesanal.md](./04_UI_Unica_y_Artesanal.md) | Diseño de HUD e inventarios RPG con identidad artesanal en Figma/Photoshop (**cómo evitar la estética genérica de IA**) y micro-animaciones con `TweenService` | 7 |
| 05 | [05_VFX_y_Efectos_Visuales.md](./05_VFX_y_Efectos_Visuales.md) | `ParticleEmitter`, Flipbooks, Beams, Trails, Mesh VFX en Blender y Mesh Flipbooks para magia y combate estilo anime/fantasía | 7 |
| 06 | [06_Animaciones_y_Game_Feel.md](./06_Animaciones_y_Game_Feel.md) | Animación de combate en Blender y Moon Animator, anticipación/peso/impacto y técnicas profesionales de **Hitstop** (Masahiro Sakurai) | 7 |
| 07 | [07_Mundos_Estilizados_Iluminacion_y_Optimizacion.md](./07_Mundos_Estilizados_Iluminacion_y_Optimizacion.md) | Arte ambiental estilizado (estilo anime/fantasía), terreno, iluminación/`Atmosphere` y optimización avanzada de rendimiento | 7 |

---

## Archivos Especiales para Entrenar / Alimentar a una IA

- **[PROMPT_ENTRENAMIENTO_IA.md](./PROMPT_ENTRENAMIENTO_IA.md)** — Prompts listos para copiar y pegar al alimentar estos videos a una IA (extracción de reglas, prohibiciones anti-código basura, guía de dirección de arte para evitar UI genérica de IA).
- **[urls_directas_para_ia.txt](./urls_directas_para_ia.txt)** — Lista limpia de los 49 enlaces directos de YouTube agrupados por categoría, lista para importar en **NotebookLM**, **Gemini** o un extractor de transcripciones.
- **[videos_dataset.json](./videos_dataset.json)** — Catálogo estructurado en JSON con metadatos y objetivos de aprendizaje para pipelines automáticos, agentes o bases RAG.

---

## Cómo usar esta carpeta para "enseñarle" a una IA paso a paso

1. **Crea un cuaderno o contexto por especialidad (Recomendado):**
   - Si usas **NotebookLM** o **Gemini**, no mezcles los 49 enlaces de golpe en una sola ventana pequeña; crea cuadernos o agentes por área (ej. *Agente de Combate & Luau*, *Agente de Arte 3D & VFX*, *Agente de UI Artesanal*).
   - Nota: En NotebookLM las fuentes de YouTube funcionan con videos individuales (`/watch?v=...`). Para las **playlists** (`/playlist?list=...`), abre la playlist y selecciona los episodios clave que necesites cargar.
2. **Acompaña los videos con el prompt de extracción:**
   - Pega las instrucciones de [PROMPT_ENTRENAMIENTO_IA.md](./PROMPT_ENTRENAMIENTO_IA.md) para que la IA no solo resuma los videos, sino que genere **reglas accionables, plantillas de código Luau, checklists de Blender/Figma y listas de anti-patrones**.
3. **Conecta este conocimiento con tu GDD:**
   - Cuando la IA genere código o diseños, indícale que siga los estándares de tu proyecto en `Frieren game/05 - Roblox Architecture & Roadmap/Roblox Technical Architecture.md` y `Frieren game/01 - Combat & Mechanics/Fluid Combat System.md`.

---

## Orden Recomendado de Estudio / Entrenamiento

```text
1. Arquitectura RPG & Luau (Base de datos, Servicios, Remotes, Cleanup)
        │
        ▼
2. Sistema de Combate Fluido (FSM, Hitboxes espaciales, Parry, Input Buffer)
        │
        ├──► 3. Modelado 3D en Blender (Armas, Personajes, Rigging, Exportación)
        ├──► 6. Animaciones & Game Feel (Blender/Moon Animator + Hitstop)
        └──► 5. VFX & Efectos Visuales (Particles, Beams, Mesh Flipbooks)
        │
        ▼
4. UI Única y Artesanal (Figma/Photoshop -> 9-Slice -> TweenService)
        │
        ▼
7. Mundos Estilizados, Iluminación & Optimización (Arte ambiental + Rendimiento)
```
