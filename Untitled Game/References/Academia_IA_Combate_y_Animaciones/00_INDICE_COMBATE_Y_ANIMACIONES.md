# Academia IA — Lista Completa Deep-Dive: Sistema de Combate y Animaciones (108 Recursos Verificados)

Esta colección ampliada reúne **108 videos y playlists únicos verificados de YouTube** (cero duplicados y cero Shorts menores a 1 minuto), especializados en los dos pilares clave de un Action RPG en Roblox:

1. **Sistema de Combate Fluido (37 recursos / 6 sub-módulos):** FSM, Input Buffering, Parry/Postura/Guard Break, Dash direccional con i-frames, Ragdoll/Stun/Knockback, Hitboxes modernas (`GetPartBoundsInBox`, `Shapecast`) + Lag Compensation, Magia/Proyectiles Raycast, Armas `Motor6D`, Combos Aéreos (*Uptilt*/*Downslam*) e IA de Enemigos y Jefes.
2. **Animaciones y Game Feel — Bloque 1: Fundamentos y Combate Base (27 recursos / 4 sub-módulos):** Blender para Roblox (Rigs IK/FK, Graph Editor), Combos de Espadas/Puños y Herramientas `Motor6D`, Locomoción/Idle/Reacciones de Impacto (*Victim Animations*), *Anticipation*, *Smear Frames*, `GetMarkerReachedSignal`, Camera Shake, Impact Frames e Hitstop (Masahiro Sakurai).
3. **Animaciones — Bloque 2: Especialización, Procedural, Cinemática y Luau Avanzado (44 recursos / 8 sub-módulos):** Armas pesadas a dos manos (espadones/guadañas/lanzas), conjuros/báculos/orbes catalizadores, saltos y aterrizajes, rigs personalizados de monstruos/cuadrúpedos (`AnimationController`), animación procedural e `IKControl` en Luau, cámaras cinematográficas y *finishers* de 2 rigs, física secundaria (capas/cabello/arcos/Motion Paths) y `AnimationPriority`/Blending/Script `Animate`.

---

## Mapa de Archivos

| Archivo | Contenido | Recursos |
| :--- | :--- | :-: |
| [01_Sistema_de_Combate_Avanzado.md](./01_Sistema_de_Combate_Avanzado.md) | 6 sub-módulos de ingeniería de combate Luau (FSM, parry, dash/ragdoll, hitboxes/lag, magia/habilidades, Motor6D + combos aéreos + IA de jefes) | 37 |
| [02_Animaciones_y_Game_Feel_Avanzado.md](./02_Animaciones_y_Game_Feel_Avanzado.md) | **Bloque 1 Animaciones:** Blender IK/Graph Editor, espadas/puños/combos/tools, locomoción/reacciones, Animation Events + Impact Frames + Hitstop | 27 |
| [03_Animaciones_Bloque_2_Especializacion_y_Procedural.md](./03_Animaciones_Bloque_2_Especializacion_y_Procedural.md) | **Bloque 2 Animaciones:** Armas pesadas 2H, magia/báculos/catalizadores, saltos/landings, monstruos/rigs custom, `IKControl`/procedural, cámaras/finishers 2 rigs, capas/cabello/arcos y scripting Luau avanzado | 44 |
| [urls_animaciones_bloque_2_para_ia.txt](./urls_animaciones_bloque_2_para_ia.txt) | Solo los 44 enlaces directos nuevos del Bloque 2 de Animaciones (listos para cargar por separado en NotebookLM/Gemini) | 44 |
| [urls_combate_y_animaciones_para_ia.txt](./urls_combate_y_animaciones_para_ia.txt) | Lista maestra de los **108 enlaces directos únicos** agrupados en 18 sub-módulos | 108 |
| [combate_y_animaciones_dataset.json](./combate_y_animaciones_dataset.json) | Catálogo JSON estructurado con los 108 recursos y sus objetivos exactos de aprendizaje para agentes o RAG | 108 |

---

## Orden Recomendado para Entrenar a la IA

```text
FASE 1 · Cimientos de Combate
  ├── Sub 1.1: FSM, State Manager & Input Buffering
  └── Sub 1.4: Hitboxes Espaciales (GetPartBoundsInBox / Shapecast) & Lag Compensation
        │
        ▼
FASE 2 · Interacción Táctica, Magia y Jefes
  ├── Sub 1.2: Parry, Perfect Block & Guard Break (Postura)
  ├── Sub 1.3: Dash Direccional (i-frames), Stun, Knockback & Ragdoll
  ├── Sub 1.5: Magia, Proyectiles Raycast, Habilidades [Z]/[X] & Cooldowns
  └── Sub 1.6: Motor6D Weapons, Uptilt/Downslam & Boss/NPC AI
        │
        ▼
FASE 3 · Animación Base y Game Feel (Bloque 1 — 27 recursos)
  ├── Sub 2.1: Blender Rigs (IK/FK) & Graph Editor Curves
  ├── Sub 2.2: Combos de Espadas, Puños y Herramientas Motor6D
  ├── Sub 2.3: Walk, Run, Idle y Victim Hit Reactions
  └── Sub 2.4: Anticipation, Smears, GetMarkerReachedSignal, Impact Frames & Hitstop
        │
        ▼
FASE 4 · Animación Especializada, Procedural y Cinemática (Bloque 2 — 44 recursos)
  ├── Sub 3.1–3.3: Armas Pesadas 2H (Espadones/Guadañas), Magia/Catalizadores y Saltos/Landings
  ├── Sub 3.4: Rigs Personalizados, Monstruos Cuadrúpedos y AnimationController
  ├── Sub 3.5: Animación Procedural, IKControl, Torso Tilt y Head Look-At
  ├── Sub 3.6: Cámaras Animadas (Blender/Moon Animator), Cutscenes y Finishers de 2 Rigs
  └── Sub 3.7–3.8: Arcos, Motion Paths, Capas/Cabello, AnimationPriority y Blending en Luau
```

---

## Integración con el Vault del Proyecto (`Game/Untitled Game/`)

- Desglose Bloque 1 (Combate + Animaciones Base): `Game/Untitled Game/References/Ref - Lista Ampliada Combate y Animaciones (Deep-Dive).md`
- Desglose Bloque 2 (Animaciones Especialización, Procedural y Cinemática): `Game/Untitled Game/References/Ref - Animaciones Bloque 2 (Especializacion, Procedural y Cinematica).md`
