# Race System

> Back to: [[Systems Index]] | [[00 Start Here]] | [[Game Idea]]
> Mandatory References: [[Ref - Mod 01 Arquitectura RPG y Luau]] | [[Ref - Mod 03 Modelado 3D Blender para Roblox]] | [[Ref - Mod 04 UI Unica y Artesanal]]
> Related Scripts: [[Scripts Index]]
> Related Systems: [[3D Assets & Animation Pipeline]] | [[UI & HUD System]]

## Purpose
Permitir que cada jugador elija libremente la **raza** de su personaje al crearlo, dando identidad y sabor de fantasía sin introducir sistemas de *spins*, *lucky spins*, apellidos raros ni clanes gacha.

## Player Experience & Mechanics
- **Elección libre:** El jugador selecciona su raza directamente (sin ruletas ni probabilidades).
- **Sin clanes ni apellidos especiales:** Ningún jugador tiene ventaja por "nacer" con un apellido legendario.
- **Posibles razas inspiradas en el mundo de Frieren *(por confirmar)*:**
  - Humanos
  - Elfos
  - Enanos
  - Demonios *(opcional / por definir lore y balance)*
- **Balance:** Si las razas tienen pasivas o afinidades cosméticas/menores, deben estar estrictamente balanceadas para que ninguna obligue a elegir una sola meta.

## Roblox Architecture
- **Server (`ServerScriptService`):** Validación de selección de raza al crear personaje y guardado en perfil del jugador.
- **Client (`StarterPlayerScripts` / `StarterGui`):** Pantalla de creación de personaje y personalización visual por raza (orejas, altura/proporciones, accesorios).
- **Shared (`ReplicatedStorage`):** Configuración de razas (descripción, rasgos visuales, pasivas balanceadas si aplica).

## Data & Persistence
- Raza seleccionada y apariencia del personaje guardadas en servidor mediante `ProfileStore` (*Session Locking*, ver [[Ref - Mod 01 Arquitectura RPG y Luau]]). Cero campos de *spins*, clanes o apellidos RNG.

## Open Questions / TODO
- [ ] Definir la lista exacta de razas jugables
- [ ] Decidir si las razas serán solo estéticas/lore o tendrán pequeñas pasivas balanceadas
- [ ] Definir cómo se modelarán las diferencias visuales en 3D / Roblox
