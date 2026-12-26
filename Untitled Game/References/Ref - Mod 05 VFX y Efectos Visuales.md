# Ref — Mod 05: VFX y Efectos Visuales (Particles, Flipbooks, Beams, Trails y Blender Mesh VFX)

> Back to: [[References Index]] | [[Ref - Manual Maestro y Reglas de Produccion IA]] | [[00 Start Here]]
> Related Systems: [[VFX System]] | [[Combat System]] | [[3D Assets & Animation Pipeline]]
> Related Scripts: [[Scripts Index]]

- **Date Added:** 2026-12-25
- **Source File:** `References/Academia_IA_Roblox_RPG/05_VFX_y_Efectos_Visuales.md`
- **Total Resources:** 7 videos/playlists verificados de YouTube
- **Tags:** `#reference` `#vfx` `#particles` `#flipbooks` `#beams` `#trails` `#mesh-vfx` `#magic`

---

## 1. Qué contiene este módulo

Cubre el diseño completo de efectos visuales estilizados para combate melee y magia en Roblox Studio: dominio de `ParticleEmitter`, **Flipbooks** (2D sprite sheets), `Beam`, `Trail`, luces dinámicas, mallas 3D de VFX hechas en Blender y **Mesh Flipbooks** (secuencias de mallas 3D frame a frame).

### Catálogo de Videos y Playlists

| # | Título | Canal | Formato | Enlace | Qué aporta |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | Complete Beginner's Guide to VFX in Roblox Studio | Tomiasz | Video (26:39) | [YouTube](https://www.youtube.com/watch?v=RdUMXGgEWxA) | Dominio de `ParticleEmitter` (`Squash`, `Size`/`ColorSequence`, `LightEmission`, `Drag`, `ZOffset`), `Beams` y `Trails` |
| 2 | TUTORIAL DE EMISOR DE PARTÍCULAS (JJS) | jjsmonkeyman | Video (12:12) | [YouTube](https://www.youtube.com/watch?v=RWLAFmj6bCk) | Orientación (`VelocityPerpendicular`, `FacingCameraWorldUp`), **Flipbooks** y composición de impactos anime |
| 3 | Tutorial de efectos visuales de Roblox | Jam Pro | Video (9:32) | [YouTube](https://www.youtube.com/watch?v=exWx1kYy0P0) | Flujo limpio con `:Emit(n)` sincronizado, carga y disipación de hechizos |
| 4 | how to make mesh flipbook roblox vfx | ghxstying | Video (36:24) | [YouTube](https://www.youtube.com/watch?v=ziwM2R2njeA) | **Mesh Flipbooks** (mallas 3D por frame) para cortes de espada y ondas expansivas con volumen real |
| 5 | Roblox 3D Mesh VFX Guide - Tornado ! | DazMuky | Video (26:50) | [YouTube](https://www.youtube.com/watch?v=Ro7cra2v6Yw) | Pipeline Blender → Studio para mallas VFX, mapeo UV para *scrolling textures* y `Beam` sobre malla |
| 6 | Best VFX Tutorials!!! (Blender & Roblox) | BlenderBuilder | Playlist (6 videos) | [YouTube](https://www.youtube.com/playlist?list=PLPYM7koeAzDRqywqfs0Nu1jJ8nwFyMScB) | Combinación de partículas anime y mallas de Blender para ataques y hechizos |
| 7 | Vfx Tutorial \| roblox studio | Bazz | Playlist (6 videos) | [YouTube](https://www.youtube.com/playlist?list=PLdAAXiohmg8y0tJE2v2tCKr4UvOlX2dES) | Composición por capas (*layering*): núcleo brillante + energía secundaria + chispas + humo/polvo + onda de choque |

---

## 2. Estudio y Desglose para Roblox

### Mecánicas & Lectura en Combate (Estructura Obligatoria de 3 Fases)
Todo hechizo y golpe especial debe diseñarse pensando en la jugabilidad (Parry/Dodge), nunca como ruido visual caótico:
1. **Anticipación / Carga:** Runa, círculo mágico geométrico o destello en el filo del arma que comunica claramente al oponente *qué viene* y *cuándo* hacer Parry o Dash.
2. **Impacto / Pico:** Destello breve de alto contraste (2–4 frames) + malla 3D expansiva / corte + `PointLight` efímera + chispas direccionales.
3. **Disipación:** Brasas, polvo de suelo, cristales mágicos o humo estilizado que desaparecen suavemente mediante `Transparency NumberSequence`.

### Estilo Visual y Composición por Capas
- **Geometría reconocible sobre brillo cegador:** Prohibido saturar `Bloom` o emitir 500 partículas opacas. Cada elemento tiene su propia forma icónica:
  - **Barreras mágicas (estilo *Frieren*):** Placas hexagonales / facetadas translúcidas con brillo en bordes y fractura en impacto.
  - **Cortes melee:** Arcos limpios con `Trail` en la hoja + malla curva (o Mesh Flipbook) + chispas metálicas al chocar o hacer Parry.
  - **Magia ofensiva (ej. rayos/proyectiles):** Núcleo blanco/dorado + aura elemental + estela de `Beam`/partículas `VelocityPerpendicular` + anillos concéntricos al disparar.
- **Flipbooks 2D:** Usar `FlipbookLayout` (`Grid2x2`, `Grid4x4`, `Grid8x8` o `Custom` con `FlipbookSizeX`/`Y`) y `FlipbookMode = OneShot` para que toda la animación del sprite se ajuste exactamente al `Lifetime` de la partícula.

### Scripting Ideas & Arquitectura de Rendimiento (Luau)
- **100% Renderizado en Cliente:** El servidor NUNCA crea ni emite partículas directamente; solo dispara un `UnreliableRemoteEvent` (`VFXEvent:FireAllClients(effectId, originCFrame, payload)` o filtrado por distancia para jugadores cercanos, manteniendo payload < 1 KB).
- **Control por Atributos (`EmitCount` / `EmitDelay`):** Guardar plantillas de VFX en `ReplicatedStorage/Assets/VFX/` donde cada `ParticleEmitter` tiene atributos `EmitCount` y `EmitDelay` para que un único módulo `VFXController` los dispare con `:Emit(count)` sin código duplicado.
- **Limpieza garantizada:** Registrar clones, luces y tweens en `Janitor` o sistema de *object pooling* (`PartCache`) para cero fugas de memoria durante peleas largas.

---

## 3. Investigación y Fuentes

- **`ParticleEmitter.FlipbookLayout`:** Soporta `None`, `Grid2x2` (4 frames), `Grid4x4` (16 frames), `Grid8x8` (64 frames) y `Custom` (`FlipbookSizeX`/`Y`). Con `FlipbookMode = OneShot`, Roblox reproduce la secuencia completa a lo largo del `Lifetime` de cada partícula automáticamente.
  - Fuente: [Roblox Creator Docs — ParticleEmitter Flipbooks](https://create.roblox.com/docs/effects/particle-emitters)
- **`UnreliableRemoteEvent`:** Ideal para disparar VFX efímeros en cliente sin bloquear el tráfico confiable de daño o estado del juego (límite ~900–1,000 bytes por envío).
  - Fuente: [Roblox Creator Docs — UnreliableRemoteEvent](https://create.roblox.com/docs/reference/engine/classes/UnreliableRemoteEvent)

---

## 4. Checklist de Validación (Antes de aprobar cualquier VFX)

- [ ] ¿Se renderiza exclusivamente en el cliente mediante `UnreliableRemoteEvent`?
- [ ] ¿Tiene las 3 fases claras (Anticipación legible → Impacto de alto contraste → Disipación limpia)?
- [ ] ¿Se lee con claridad sin cegar al jugador ni saturar el `Bloom`?
- [ ] ¿Usa capas equilibradas (núcleo + energía + chispas + onda/humo) y geometría/silueta reconocible?
- [ ] ¿Se limpia automáticamente con `Janitor` / `Debris` / pooling sin dejar partes huérfanas?

---

## 5. Takeaways for [Game Name]

- **Estética mágica estilo *Frieren*:** Los círculos mágicos geométricos, los rayos concentrados con anillos concéntricos y las **barreras hexagonales/poligonales** son el sello visual perfecto para diferenciar la magia del combate melee.
- **Balance visual = Balance jugable:** Si la fase de **Anticipación** de un hechizo es igual de legible que el *startup* de un golpe de espada, los jugadores melee podrán leer y hacer Parry/Dodge a la magia por pura habilidad (reforzando la regla de cero RNG y 100% skill en [[Combat System]]).
