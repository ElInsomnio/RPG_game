# World & Exploration System

> Back to: [[Systems Index]] | [[00 Start Here]] | [[Game Idea]]
> Mandatory References: [[Ref - Mod 07 Mundos Estilizados Iluminacion y Optimizacion]] | [[Ref - Mod 03 Modelado 3D Blender para Roblox]] | [[Ref - Manual Maestro y Reglas de Produccion IA]]
> Related Scripts: [[Scripts Index]]
> Related Systems: [[3D Assets & Animation Pipeline]] | [[VFX System]]
> Design Docs: [[World Map & Regions]] | [[Economy, Materials & Bestiary]]

## Purpose
Crear un mundo de fantasía vivo y agradable de recorrer que transmita la sensación de **viaje** de *Frieren: Beyond Journey's End*: pueblos tranquilos, caminos, ruinas antiguas, bosques y zonas de peligro progresivo.

## Player Experience & Mechanics
- Viajar entre distintas regiones/pueblos con identidad visual propia.
- Descubrir puntos de interés, misiones, entrenadores, tiendas o secretos durante la travesía.
- Progresión geográfica natural según el nivel del jugador.

## Roblox Architecture
- **Flujo obligatorio:** *Greyboxing* + prueba de escalas/Dash/landmarks → Terreno (`Terrain:SetMaterialColor`) + `MaterialVariant` estilizado → `Lighting` (`Future`) + `Atmosphere` + `Bloom` controlado.
- **Optimización obligatoria:** `CanCollide = false`, `CanTouch = false`, `CanQuery = false` y `CastShadow = false` en follaje y decorados; `CollisionFidelity = Box/Hull`; compatibilidad con `StreamingEnabled` y `Workspace:BulkMoveTo` para entidades/proyectiles en masa.
- **Server (`ServerScriptService`):** Spawners de enemigos por zona, control de misiones/NPCs, guardado de puntos de viaje o progreso en `ProfileStore`.
- **Client (`StarterPlayerScripts` / `StarterGui`):** Transiciones suaves con `TweenService` de iluminación/atmósfera/música por región, gestión compatible con `StreamingEnabled` y perfilado en MicroProfiler.
- **Shared (`ReplicatedStorage`):** Datos de regiones, misiones y ubicaciones.

## Data & Persistence
- Última zona visitada / punto de spawn, regiones descubiertas y misiones completadas (DataStore).

## Open Questions / TODO
- [ ] Definir si el mundo será un solo mapa grande con `StreamingEnabled` o múltiples *Places* conectados por teletransporte
- [ ] Bocetar la primera región para el MVP (pueblo inicial + ruta + zona de enemigos)
- [ ] Definir cómo será el viaje (a pie, puntos de descanso/carruajes/viaje rápido desbloqueable)
