# Módulo 01 · Arquitectura RPG Completa y Programación Luau

> **Objetivo para la IA:** Dominar la estructura profesional Cliente–Servidor de un RPG en Roblox Studio, evitando scripts sueltos dentro de `Tools` o `Workspace`, manejando limpieza de memoria (`Janitor`/`Signal`), persistencia segura contra duplicación de ítems (`ProfileStore` / DataStores con Session Lock) y matemáticas vectoriales (`DotProduct`, `RunService`).

---

## Videos y Playlists Recomendados

### 1. RPG Tutorial (Serie Completa)
- **Canal:** GnomeCode
- **Enlace:** https://www.youtube.com/playlist?list=PLtMUa6NlF10eTKSVlNrTiPRqiR87f-V1j
- **Formato / Duración:** Playlist de 16 videos (ej. Ep. 1: 8:43, Ep. 2: 15:41)
- **Qué debe aprender la IA:** Cómo estructurar un juego RPG de principio a fin con arquitectura modular, cargadores de módulos (`ModuleScripts`), gestión de enemigos/sistemas y flujo escalable de proyecto.

### 2. Roblox how to make an RPG game
- **Canal:** SushiMaster
- **Enlace:** https://www.youtube.com/playlist?list=PLam4UCb4VtQALjuzaHmuC8CNuKv2Uz9oi
- **Formato / Duración:** Playlist de 11 videos (ej. Ep. 10 Class System: 38:51, Ep. 11 Slots: 38:08)
- **Qué debe aprender la IA:** Implementación de sistemas de clases/builds, ranuras de equipamiento (`Slots`) y cómo conectar los datos del jugador con el mundo jugable.

### 3. Roblox Studio Inventory 2024 Tutorial
- **Canal:** Knineteen19
- **Enlace:** https://www.youtube.com/playlist?list=PLA-sC7NcRycg2mK3_rBLSDHphIwpjEsaP
- **Formato / Duración:** Playlist de 9 lecciones (ej. Ep. 1 GUI: 43:48, Ep. 2 Janitor & Signal Preparation: 41:53)
- **Qué debe aprender la IA:** Arquitectura moderna de inventario en Luau separando estado/datos de la vista (UI), usando **Janitor** para evitar *memory leaks* y **Signal** para desacoplar eventos internos (coincide directamente con `SharedUtils` de tu arquitectura).

### 4. How to Save Player Data using Profile Store! Roblox Development
- **Canal:** MonzterDEV
- **Enlace:** https://www.youtube.com/watch?v=evBhoqeYegQ
- **Duración / Vistas:** 20 min | ~35 k vistas
- **Qué debe aprender la IA:** Uso de **ProfileStore** (el sucesor moderno de ProfileService) con *Session Locking* para guardar niveles, grimorios, oro e inventario sin pérdida de datos ni exploits de duplicación.

### 5. Conceptos básicos del módulo DataStore de Suphi - Tutorial de scripting en Roblox
- **Canal:** Suphi Kaner
- **Enlace:** https://www.youtube.com/watch?v=UAdE8-AfuMo
- **Duración / Vistas:** 1:18:59 | ~27 k vistas
- **Qué debe aprender la IA:** Fundamentos profundos de persistencia en Roblox, caché en memoria, manejo de fallos de red/API de DataStore y patrones seguros de lectura/escritura.

### 6. Luau Roblox Scripting Tutorial Series
- **Canal:** Soyer Nova
- **Enlace:** https://www.youtube.com/playlist?list=PL3N2tL49qgVE1LuAX9_PdyBu8FRN24sQz
- **Formato / Duración:** Playlist de 37 videos (ej. Dot Product: 33:49, RunService Guide: 23:39)
- **Qué debe aprender la IA:** Matemáticas esenciales para un Action RPG: **Dot Product** (para detectar si un golpe viene de frente para hacer Parry o por la espalda), `RunService` (`Heartbeat`/`RenderStepped`) y código Luau limpio y tipado.

### 7. Roblox Beginners Scripting Tutorial Guide (2025)
- **Canal:** BrawlDev
- **Enlace:** https://www.youtube.com/playlist?list=PLQ1Qd31Hmi3W_CGDzYOp7enyHlOuO3MtC
- **Formato / Duración:** Playlist de 18 videos (ej. Ep. 1: 11:26, Ep. 2: 9:59)
- **Qué debe aprender la IA:** Sintaxis y buenas prácticas actualizadas de Luau (2025+), evitando APIs obsoletas (`wait()` en vez de `task.wait()`, `spawn()` en vez de `task.spawn()`).

---

## Reglas Clave que la IA debe consolidar de este módulo

- **Nunca confiar en el cliente** para daño, oro, inventario, experiencia o desbloqueo de hechizos.
- Usar **un único punto de entrada** (`Bootstrap.server.luau` / controladores cliente) y separar datos estáticos (`WeaponData`, `SpellData`, `EnemyData`) de la lógica de servicios.
- Usar siempre `task.wait`, `task.delay`, `task.spawn`, `Janitor`/`Maid` para limpiar conexiones y `ProfileStore` con *SessionLock*.
