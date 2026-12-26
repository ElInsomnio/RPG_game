# VFX System

> Back to: [[Systems Index]] | [[00 Start Here]] | [[Game Idea]]
> Mandatory References: [[Ref - Mod 05 VFX y Efectos Visuales]] | [[Ref - Mod 06 Animaciones y Game Feel]] | [[Ref - Manual Maestro y Reglas de Produccion IA]]
> Related Systems: [[Combat System]] | [[3D Assets & Animation Pipeline]] | [[World & Exploration System]]
> Related Scripts: [[Scripts Index]]

## Purpose
Centralizar el diseño, disparo y limpieza de todos los efectos visuales (magia, barreras hexagonales, cortes melee, chispas de Parry, impactos y partículas ambientales) de forma legible en combate y optimizada en el cliente.

## Normas Obligatorias (Antes de crear o programar VFX)
1. **100% Cliente vía `UnreliableRemoteEvent`:** El servidor solo notifica `effectId`, origen/dirección y parámetros mínimos (< 1 KB); el cliente instancia, reproduce y limpia los efectos con `Janitor` o *pooling*.
2. **Estructura en 3 Fases:**
   - **Anticipación / Carga** (runa/círculo mágico o brillo en arma legible para Parry/Dodge)
   - **Impacto / Pico** (destello de alto contraste + malla 3D expansiva + `PointLight` breve)
   - **Disipación** (brasas, humo estilizado o partículas con `Transparency NumberSequence`)
3. **Geometría sobre ruido visual:** Combinar `ParticleEmitter` + **Flipbooks** (`OneShot`) + `Beams` + `Trails` + **mallas 3D / Mesh Flipbooks de Blender**, sin saturar el `Bloom` ni cegar al jugador.
4. **Control por Atributos:** Usar `EmitCount` y `EmitDelay` en las plantillas de `ReplicatedStorage/Assets/VFX/` para que un único `VFXController` dispare cualquier efecto.

## Open Questions / TODO
- [ ] Diseñar biblioteca base de VFX para MVP: corte melee + chispas de Parry + rayo mágico ofensivo + barrera mágica hexagonal
- [ ] Crear `VFXController.luau` en cliente con `UnreliableRemoteEvent` + `Janitor`
