# Class & Progression System

> Back to: [[Systems Index]] | [[00 Start Here]] | [[Game Idea]]
> Mandatory References: [[Ref - Mod 01 Arquitectura RPG y Luau]] | [[Ref - Mod 04 UI Unica y Artesanal]] | [[Ref - Manual Maestro y Reglas de Produccion IA]]
> Related Scripts: [[Scripts Index]]
> Related Systems: [[Combat System]] | [[UI & HUD System]]

## Purpose
Gestionar la identidad del personaje a través de su **nivel** y la progresión de su **clase**, recompensando el esfuerzo, la exploración y la habilidad del jugador.

## Player Experience & Mechanics
- El jugador tiene su propio personaje y elige/desarrolla una clase (ej. Guerrero / Vanguardia melee, Mago, Sacerdote/Soporte o clases híbridas — *por definir*).
- El progreso depende de subir nivel y dominar habilidades de la clase, no de mecánicas de suerte/spins.
- Al subir de nivel o avanzar en la clase se desbloquean nuevas técnicas de arma, hechizos o mejoras de estadísticas.

## Roblox Architecture
- **Server (`ServerScriptService`):** Cálculo de XP, subida de nivel, asignación de puntos/habilidades y validación de requisitos de clase.
- **Client (`StarterPlayerScripts` / `StarterGui`):** Interfaz de progreso, árbol/lista de habilidades y notificaciones de subida de nivel.
- **Shared (`ReplicatedStorage`):** Definiciones de clases, curvas de XP y habilidades desbloqueables por nivel.

## Data & Persistence
- Nivel actual, XP, clase(s), estadísticas asignadas, inventario y habilidades desbloqueadas guardadas en servidor con `ProfileStore` (*Session Locking* anti-duplicación) y gestión de eventos/limpieza con `Janitor` + `GoodSignal` (ver [[Ref - Mod 01 Arquitectura RPG y Luau]]).

## Open Questions / TODO
- [ ] Definir las clases iniciales y si el jugador puede cambiar de clase o mezclar melee + magia
- [ ] Diseñar la curva de niveles y qué se desbloquea en cada hito
- [ ] Definir cómo se aprenden nuevos hechizos/técnicas (por nivel, entrenadores NPC o grimorios explorando el mundo)
