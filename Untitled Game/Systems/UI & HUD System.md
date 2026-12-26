# UI & HUD System

> Back to: [[Systems Index]] | [[00 Start Here]] | [[Game Idea]]
> Mandatory References: [[Ref - Mod 04 UI Unica y Artesanal]] | [[Ref - Mod 01 Arquitectura RPG y Luau]] | [[Ref - Manual Maestro y Reglas de Produccion IA]]
> Related Scripts: [[Scripts Index]]
> Related Systems: [[Combat System]] | [[Class & Progression System]] | [[Race System]]
> Design Docs: [[Weapon & UI Art Style Guide]]

## Purpose
Presentar la información del RPG (salud, maná/stamina, nivel, habilidades, inventario, menú de personaje y creación de raza) de forma clara, estilizada y coherente con la atmósfera de fantasía del juego.

## Player Experience & Mechanics
- **Dirección de Arte Artesanal (PROHIBIDA estética "UI de IA"):** Paleta de pergamino cálido, tinta sepia/carbón, latón/oro apagado y pizarra (cero `#0F172A` neón SaaS, cero emojis, cero rectángulos genéricos con `UICorner = 12`).
- **Máximo 2 tipografías:** 1 Serif editorial/fantasía para títulos/regiones/hechizos + 1 Sans limpia para estadísticas y números.
- **HUD limpio y táctil:** Marcos `9-Slice` hechos en Figma/Photoshop + `UIScale`/`UIAspectRatioConstraint`, transiciones suaves con `TweenService`, *damage lag bar* en barras de vida/postura y SFX sutiles (ej. papel de grimorio).
- **Arquitectura desacoplada:** La UI nunca almacena la verdad del inventario/stats; escucha señales/remotes del servidor y limpia conexiones con `Janitor`.

## Roblox Architecture
- **Server (`ServerScriptService`):** Envío de actualizaciones de estado (vida, XP, inventario, cooldowns).
- **Client (`StarterGui` / `StarterPlayerScripts`):** Controladores de UI, tweens/transiciones, hotbar de armas y hechizos.
- **Shared (`ReplicatedStorage`):** Metadatos de íconos, descripciones de habilidades y formatos visuales.

## Data & Persistence
- Preferencias de interfaz y distribución de hotbar del jugador (opcional en DataStore).

## Open Questions / TODO
- [ ] Recopilar y analizar las referencias de UI en [[References Index]]
- [ ] Definir paleta de colores, tipografía y estilo de marcos (fantasía limpia estilo anime)
- [ ] Definir qué elementos deben ser visibles siempre vs. solo en combate
