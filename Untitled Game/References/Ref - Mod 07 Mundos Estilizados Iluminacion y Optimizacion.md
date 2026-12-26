# Ref — Mod 07: Mundos Estilizados, Iluminación y Optimización en Roblox Studio

> Back to: [[References Index]] | [[Ref - Manual Maestro y Reglas de Produccion IA]] | [[00 Start Here]]
> Related Systems: [[World & Exploration System]] | [[3D Assets & Animation Pipeline]] | [[VFX System]]
> Related Scripts: [[Scripts Index]]

- **Date Added:** 2026-12-25
- **Source File:** `References/Academia_IA_Roblox_RPG/07_Mundos_Estilizados_Iluminacion_y_Optimizacion.md`
- **Total Resources:** 7 videos verificados de YouTube
- **Tags:** `#reference` `#world-building` `#lighting` `#atmosphere` `#terrain` `#optimization` `#streaming`

---

## 1. Qué contiene este módulo

Cubre el diseño y construcción de entornos estilizados de fantasía/anime (praderas luminosas, bosques, pueblos, ruinas y mazmorras al estilo *Frieren*), configuración cinematográfica de `Lighting` y `Atmosphere`, e ingeniería de rendimiento para mantener FPS altos en PC y móvil en mapas RPG grandes.

### Catálogo de Videos

| # | Título | Canal | Duración | Enlace | Qué aporta |
| :-: | :--- | :--- | :-: | :--- | :--- |
| 1 | Roblox Studio - Building Tutorial \| Environmental Art | BONES | 35:00 | [YouTube](https://www.youtube.com/watch?v=-DoOf32pkPo) | Arte ambiental completo: *greyboxing*, escala y recorrido, rocas/follaje, *landmarks* y pulido atmosférico |
| 2 | El tutorial estilizado DEFINITIVO para ROBLOX Studio | DatBoiEle | 12:27 | [YouTube](https://www.youtube.com/watch?v=YG-IZoKAaQI) | Estética estilizada/anime coherente con `MaterialVariant`, follaje suave y armonía de color |
| 3 | The EASIEST Guide to Making Amazing Terrain | SmartyRBX | 7:17 | [YouTube](https://www.youtube.com/watch?v=CippiATeZ54) | Esculpido natural de terreno, mezcla de biomas y `Terrain:SetMaterialColor` (adiós al look Roblox default) |
| 4 | How I Do Lighting & Atmosphere in Roblox | RingWorld Studio | 12:15 | [YouTube](https://www.youtube.com/watch?v=UlvSrWHESwA) | Configuración balanceada de `Lighting` (`Future`), `Atmosphere`, `ColorCorrectionEffect` y `SunRays` |
| 5 | MASTER Roblox Lighting With This Video | Ice Guy | 34:00 | [YouTube](https://www.youtube.com/watch?v=j2ZhZv_L38M) | Iluminación exterior, interiores/mazmorras (ruinas, tabernas) e iluminación estilizada sin sombras negras duras |
| 6 | Your Roblox Game LAGS (and how to fix it) | Crusherfire | 39:02 | [YouTube](https://www.youtube.com/watch?v=YWyJHwynM1M) | Draw calls, `Occlusion Culling`, `StreamingEnabled`, costo real de `Humanoids` en NPCs, `BulkMoveTo` y red |
| 7 | Cómo optimizar el rendimiento en Roblox | Roblox Creators (Oficial) | 9:58 | [YouTube](https://www.youtube.com/watch?v=VDO_amtWfDw) | Perfilado con **MicroProfiler**, `CollisionFidelity` (`Box`/`Hull`), `RenderFidelity` y optimización móvil |

---

## 2. Estudio y Desglose para Roblox

### Layout & Flujo de Construcción de Mundo
1. **Greyboxing Obligatorio Primero:** Construir la región con bloques grises simples y probar en Playtest: distancias de caminar/correr/Dash, visibilidad de enemigos, líneas de visión (*sightlines*) hacia puntos de referencia (*landmarks* como torres, ruinas o pueblos).
2. **Terreno y Materiales Estilizados:** Esculpir el terreno, mezclar biomas y sobreescribir la paleta por defecto usando `Terrain:SetMaterialColor` + `MaterialVariant` estilizados (evitar el aspecto plástico/realista genérico de Roblox).
3. **Iluminación y Atmósfera por Región:**
   - `Lighting.Technology = Enum.Technology.Future`
   - `Atmosphere` (`Density`, `Haze`, `Glare`, `Color`, `Decay`) + `ColorCorrectionEffect` + `SunRays` sutiles para dar profundidad aérea al horizonte.
   - `Bloom` estrictamente controlado (`Intensity` baja, `Threshold` alto) para que solo brillen hechizos, runas y cristales sin quemar el cielo.
   - En interiores/mazmorras: luz de rebote suave para evitar sombras negras ilegibles durante el combate.

### Optimización & Scripting Ideas (Luau + Studio)
- **Propiedades de Decorado (Regla obligatoria):** Todo follaje, hierba, flores, adornos y mallas no interactivas deben tener:
  - `CanCollide = false`
  - `CanTouch = false`
  - `CanQuery = false` (clave para que `GetPartBoundsInBox` y `Raycast` de combate los ignoren sin costo!)
  - `CastShadow = false` en pasto, partículas, rocas pequeñas y props lejanos.
- **Colisiones y LOD:** Usar `CollisionFidelity = Box` o `Hull` en decorados (nunca `PreciseConvexDecomposition` salvo arquitectura transitable compleja) y `RenderFidelity = Automatic` / `Performance`.
- **Mapas Grandes (`StreamingEnabled`):** Diseñar todos los scripts cliente asumiendo que `Workspace.StreamingEnabled = true` (usar `WaitForChild` con cuidado, `CollectionService` / `InstanceAddedSignal` para vincular lógica a NPCs/cofres/zonas cuando se cargan en el cliente).
- **NPCs y Proyectiles Masivos:** Evitar decenas de `Humanoids` completos en el servidor si no son necesarios; usar `Workspace:BulkMoveTo(partList, cframeList)` para mover lotes de proyectiles/entidades en un solo paso y renderizar visuales/animaciones de enemigos de forma optimizada.
- **Controlador Dinámico de Biomas (Cliente):** Al cruzar de una pradera luminosa a unas ruinas antiguas o bosque denso, un controlador cliente interpola suavemente con `TweenService` los valores de `Atmosphere`, `Lighting` y música ambiental.

---

## 3. Investigación y Fuentes

- **`Workspace.StreamingEnabled`:** Transmite dinámicamente partes del mundo a la memoria RAM del cliente según proximidad; imprescindible para mundos RPG abiertos en dispositivos de gama media/baja.
  - Fuente: [Roblox Creator Docs — Instance Streaming](https://create.roblox.com/docs/workspace/streaming)
- **`WorldRoot:BulkMoveTo()`:** Mueve lotes de piezas/ensamblajes en una sola llamada nativa, evitando el sobrecosto de actualizar cientos de `CFrame` individualmente en cada frame.
  - Fuente: [Roblox Creator Docs — WorldRoot:BulkMoveTo](https://create.roblox.com/docs/reference/engine/classes/WorldRoot#BulkMoveTo)
- **`CollisionFidelity` & `RenderFidelity` + MicroProfiler:** Guías oficiales de rendimiento de Roblox para reducir tiempo de CPU/GPU y draw calls.
  - Fuente: [Roblox Creator Docs — Performance Optimization](https://create.roblox.com/docs/performance-optimization)

---

## 4. Checklist de Validación (Antes de aprobar cualquier zona del mundo)

- [ ] ¿Pasó por *greyboxing* y prueba de movimiento/combate antes de añadir arte final?
- [ ] ¿Tiene *landmarks* visibles que guíen la exploración sin depender de flechas gigantes en pantalla?
- [ ] ¿El follaje y los props decorativos tienen `CanCollide = false`, `CanTouch = false`, `CanQuery = false` y `CastShadow = false`?
- [ ] ¿`CollisionFidelity` está en `Box`/`Hull` donde corresponde?
- [ ] ¿El `Bloom` está controlado y la iluminación funciona tanto de día como en interiores/mazmorras?
- [ ] ¿Los scripts de la zona son compatibles con `StreamingEnabled` y perfilados en MicroProfiler?

---

## 5. Takeaways for [Game Name]

- **La sensación de viaje de *Frieren*:** Praderas amplias con neblina suave en el horizonte (`Atmosphere`), pueblos acogedores con *landmarks* visibles a la distancia y ruinas cubiertas de musgo que invitan a explorar — con transiciones suaves de iluminación y música al viajar entre regiones.
- **Optimización directa para combate:** Poner `CanQuery = false` en todo el follaje y decorado no solo ahorra FPS, sino que mantiene las hitboxes espaciales de [[Combat System]] rápidas y libres de falsos positivos contra arbustos o hierba.
- **MVP inteligente:** Empezar con **una primera región piloto** (pueblo inicial + camino panorámico + zona de ruinas con enemigos) aplicando *greyboxing* primero antes de escalar a todo el continente.
