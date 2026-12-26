# Ref — Mod 01: Arquitectura RPG Completa y Programación Luau

> Back to: [[References Index]] | [[Ref - Manual Maestro y Reglas de Produccion IA]] | [[00 Start Here]]
> Related Systems: [[Class & Progression System]] | [[Race System]] | [[Combat System]] | [[Scripts Index]]

- **Date Added:** 2026-12-25
- **Source File:** `References/Academia_IA_Roblox_RPG/01_Arquitectura_RPG_y_Luau.md`
- **Total Resources:** 7 videos/playlists verificados de YouTube
- **Tags:** `#reference` `#luau` `#architecture` `#datastore` `#profilestore` `#janitor` `#signal`

---

## 1. Qué contiene este módulo

Reúne 7 cursos/videos enfocados en estructurar un RPG escalable en Roblox Studio con Luau moderno, arquitectura Cliente–Servidor limpia, inventarios desacoplados, persistencia segura con *Session Locking* y matemáticas vectoriales para combate.

### Catálogo de Videos y Playlists

| # | Título | Canal | Formato | Enlace | Qué aporta |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | RPG Tutorial (Serie Completa) | GnomeCode | Playlist (16 videos) | [YouTube](https://www.youtube.com/playlist?list=PLtMUa6NlF10eTKSVlNrTiPRqiR87f-V1j) | Arquitectura RPG modular, cargadores de `ModuleScripts`, enemigos y flujo escalable |
| 2 | Roblox how to make an RPG game | SushiMaster | Playlist (11 videos) | [YouTube](https://www.youtube.com/playlist?list=PLam4UCb4VtQALjuzaHmuC8CNuKv2Uz9oi) | Sistemas de clases/builds, ranuras de equipamiento (`Slots`) y conexión datos-mundo |
| 3 | Roblox Studio Inventory 2024 Tutorial | Knineteen19 | Playlist (9 lecciones) | [YouTube](https://www.youtube.com/playlist?list=PLA-sC7NcRycg2mK3_rBLSDHphIwpjEsaP) | Inventario moderno separando estado de la UI con **Janitor** y **Signal** |
| 4 | How to Save Player Data using Profile Store! | MonzterDEV | Video (20:00) | [YouTube](https://www.youtube.com/watch?v=evBhoqeYegQ) | Integración de **ProfileStore** con *Session Locking* anti-duplicación |
| 5 | Conceptos básicos del módulo DataStore de Suphi | Suphi Kaner | Video (1:18:59) | [YouTube](https://www.youtube.com/watch?v=UAdE8-AfuMo) | Fundamentos profundos de DataStore, caché en memoria y manejo de fallos de red |
| 6 | Luau Roblox Scripting Tutorial Series | Soyer Nova | Playlist (37 videos) | [YouTube](https://www.youtube.com/playlist?list=PL3N2tL49qgVE1LuAX9_PdyBu8FRN24sQz) | **Dot Product** direccional (parry frontal vs. espalda), `RunService` (`Heartbeat`/`RenderStepped`), Luau limpio |
| 7 | Roblox Beginners Scripting Tutorial Guide (2025) | BrawlDev | Playlist (18 videos) | [YouTube](https://www.youtube.com/playlist?list=PLQ1Qd31Hmi3W_CGDzYOp7enyHlOuO3MtC) | Sintaxis Luau 2025+, librería `task` y eliminación de APIs obsoletas |

---

## 2. Estudio y Desglose para Roblox

### Mecánicas & Flujo de Datos
- **Separación estricta Datos vs. Lógica vs. Vista:**
  - Los datos estáticos (armas melee, báculos/hechizos, razas, clases, enemigos) viven como diccionarios inmutables en `ReplicatedStorage/Data/`.
  - El estado dinámico del jugador (nivel, XP, clase, raza, equipamiento, inventario) vive en el servidor (`ServerScriptService`) dentro del perfil de `ProfileStore`, y se replica al cliente solo lo necesario para renderizar UI y predicción.
- **Matemáticas vectoriales (`DotProduct`):**
  - `attackerDir:Dot(targetLookVector)` permite saber si un ataque golpea de frente (válido para Bloqueo/Parry) o por la espalda (backstab / ignora guardia).

### UI & Layout (Conexión con Arquitectura)
- El inventario y las ranuras de clase/equipamiento nunca guardan "la verdad" en la UI (`StarterGui`): la UI solo escucha eventos (`Signal` / `RemoteEvent`) y renderiza el estado enviado por el servidor.

### Estilo de Código y Scripting Ideas (Luau)
- **Single-Script / Bootstrap Architecture:**
  - `ServerScriptService/Bootstrap.server.luau` carga todos los servicios de `ServerScriptService/Services/`.
  - `StarterPlayerScripts/Bootstrap.client.luau` carga todos los controladores de `StarterPlayerScripts/Controllers/`.
  - Cero scripts sueltos dentro de `Tools` o modelos en `Workspace`.
- **Ciclo de vida sin fugas de memoria (`Janitor` + `GoodSignal`):**
  - Cada jugador, enemigo, habilidad activa o pantalla de UI posee su propio `Janitor`.
  - Cuando un jugador sale o se cierra un menú, `janitor:Cleanup()` desconecta señales (`"Disconnect"`), cancela hilos/tweens y destruye instancias temporales.
- **Persistencia con `ProfileStore` (solo servidor):**
  - `ProfileStore.New("PlayerStore_V1", PROFILE_TEMPLATE)`
  - Al entrar: `PlayerStore:StartSessionAsync(tostring(player.UserId), { Cancel = ... })`
  - Al salir: `profile:EndSession()` (guarda de forma segura y libera el bloqueo de sesión).
- **Luau Moderno:** `--!strict` cuando aplique, `task.wait`, `task.spawn`, `task.delay`, `RunService.Heartbeat` para simulación de servidor y `RunService.RenderStepped` solo para cámara/UI en cliente.

---

## 3. Investigación y Fuentes

- **ProfileStore (MadStudioRoblox / loleris):** Sucesor moderno de *ProfileService* en un solo `ModuleScript` de `ServerScriptService`. Garantiza *Session Locking* (un perfil solo se edita en un servidor a la vez), evitando corrupción y duplicación de ítems.
  - Fuente: [MadStudioRoblox/ProfileStore Docs](https://madstudioroblox.github.io/ProfileStore/) | [GitHub Repo](https://github.com/MadStudioRoblox/ProfileStore) | [DevForum Thread](https://devforum.roblox.com/t/profilestore-save-your-player-data-easy-datastore-module/2855146)
- **Janitor (`howmanysmall/Janitor`):** Gestor estándar de limpieza de recursos en Roblox Luau; soporta `Destroy`, métodos personalizados (`Disconnect`, `Stop`), promesas y `LinkToInstance`.
  - Fuente: [howmanysmall/Janitor (GitHub)](https://github.com/howmanysmall/Janitor)
- **GoodSignal (`stravant/goodsignal`):** Implementación pura en Luau de señales personalizadas usando la librería `task`, evitando el sobrecosto y la copia profunda de tablas de los `BindableEvent` nativos.
  - Fuente: [Stravant GoodSignal / DevForum Patterns](https://devforum.roblox.com/)

---

## 4. Checklist de Validación (Antes de aprobar cualquier script del juego)

- [ ] ¿Usa `--!strict` (o tipos explícitos) y exclusivamente `task.wait` / `task.spawn` / `task.delay`?
- [ ] ¿Se inicializa desde el `Bootstrap` en vez de ser un script suelto dentro de un `Tool`?
- [ ] ¿Toda validación de daño, XP, nivel, raza, clase e inventario ocurre en el servidor?
- [ ] ¿Usa `Janitor` para limpiar todas las conexiones (`RBXScriptConnection` y `Signal`) al destruir/salir?
- [ ] ¿El guardado pasa por `ProfileStore` con `StartSessionAsync` y `EndSession`?
- [ ] ¿Los datos estáticos (`WeaponData`, `SpellData`, `ClassData`, `RaceData`) están separados de la lógica?

---

## 5. Takeaways for [Game Name]

- **Perfil del jugador limpio y sin gacha:** Nuestro `PROFILE_TEMPLATE` en `ProfileStore` guardará `Race` (elegida libremente), `Class`, `Level`, `XP`, `UnlockedSkills`, `EquippedMelee`, `EquippedMagic` e `Inventory` — **cero campos de spins, clanes o apellidos RNG**.
- **Base sólida para Melee + Magia:** Separar `WeaponData` y `SpellData` en `ReplicatedStorage/Data/` hará muy fácil balancear estadísticas (daño, costo de stamina/maná, frames de startup/recovery) desde un solo lugar.
- **Preparado para combate táctico:** Dominar `DotProduct` y `RunService` desde el día 1 nos da las matemáticas exactas para validar Parries frontales, esquives y barreras mágicas en [[Combat System]].
