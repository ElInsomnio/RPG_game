# Ref — Mod 04: UI Única y Artesanal (Anti-"UI de IA")

> Back to: [[References Index]] | [[Ref - Manual Maestro y Reglas de Produccion IA]] | [[00 Start Here]]
> Related Systems: [[UI & HUD System]] | [[Combat System]] | [[Class & Progression System]] | [[Race System]]
> Related Scripts: [[Scripts Index]]

- **Date Added:** 2026-12-25
- **Source File:** `References/Academia_IA_Roblox_RPG/04_UI_Unica_y_Artesanal.md`
- **Total Resources:** 7 videos verificados de YouTube
- **Tags:** `#reference` `#ui` `#ux` `#hud` `#figma` `#photoshop` `#9-slice` `#tweenservice`

---

## 1. Qué contiene este módulo

Enfocado en diseñar interfaces RPG con **alma artesanal e identidad de fantasía** (HUD diegético/limpio, inventarios sin fricción, marcos hechos a mano en Figma/Photoshop, íconos coherentes y micro-animaciones con `TweenService`), erradicando por completo la apariencia de "UI genérica hecha por IA" o plantillas planas de Roblox.

### Catálogo de Videos

| # | Título | Canal | Duración | Enlace | Qué aporta |
| :-: | :--- | :--- | :-: | :--- | :--- |
| 1 | The Power of Video Game HUDs | Game Maker's Toolkit | 16:30 | [YouTube](https://www.youtube.com/watch?v=4Bv45aPMGyI) | Intención artística del HUD, UI diegética/espacial, jerarquía y evitar sobrecarga visual |
| 2 | Can I fix Zelda's UI using Unity? | Game Maker's Toolkit | 24:00 | [YouTube](https://www.youtube.com/watch?v=e4vsgC41bYg) | UX real para inventarios RPG: filtros, navegación rápida y reducción de fricción |
| 3 | El mejor tutorial de interfaces estilo caricatura en Roblox (con Figma) | Kek | 41:54 | [YouTube](https://www.youtube.com/watch?v=z16zs2v-FNI) | Marcos artesanales en Figma: trazos, sombras internas, texturas sutiles y encabezados |
| 4 | How to create Roblox Guis using Figma! | MonzterDEV | 22:08 | [YouTube](https://www.youtube.com/watch?v=_UfFmap5cow) | Exportación nítida Figma → Roblox Studio y escalado responsive (PC, móvil, consola) |
| 5 | Game UI Tutorial - Make a Game Icon without Painting on Photoshop | WOO Visual Art | 14:07 | [YouTube](https://www.youtube.com/watch?v=R32QxeoBNKU) | Íconos artesanales de fantasía (ej. grimorio/libro de misiones) con formas vectoriales, biseles y luz coherente |
| 6 | Roblox GUI Scripting Tutorial #5 - Tweening GUI | TheDevKing | 16:07 | [YouTube](https://www.youtube.com/watch?v=W-vzIohhWr4) | Animación de UI con `TweenService` (`Quint`, `Quart`, `Back`) y barras de retraso de daño (*lag bar*) |
| 7 | Make Your Roblox UI Buttons SUPER Smooth in 8 Minutes! | PineappleDev | 8:35 | [YouTube](https://www.youtube.com/watch?v=2z4rebjBnQA) | Micro-interacciones táctiles (hover, click, escala, brillo y sonido sutil) |

---

## 2. Estudio y Desglose para Roblox

### Manifiesto Anti-"UI de IA" (Reglas Obligatorias)

| ❌ PROHIBIDO (Estética Genérica / IA) | ✅ OBLIGATORIO (Artesanal RPG estilo *Frieren*) |
| :--- | :--- |
| Tarjetas oscuras `#0F172A` con bordes neón cian/morado (`glow` excesivo) y glassmorphism tipo SaaS | Paleta ligada al mundo: **pergamino cálido envejecido**, tinta sepia/carbón, latón/oro apagado, pizarra de piedra y acentos elementales discretos |
| Rectángulos simétricos idénticos con `UICorner = 12px` y márgenes robóticos | **Siluetas intencionales**: marcos ornamentados/biselados en `9-Slice`, divisores finos tipo manuscrito y textura de papel/grano al 4–8% |
| Fuentes genéricas (`FredokaOne` / `Gotham` sin jerarquía) | **Máximo 2 tipografías**: 1 Serif editorial/fantasía para títulos, regiones y hechizos + 1 Sans limpia y legible para números, daño y stats |
| Emojis o mezcla incoherente de íconos | Íconos vectoriales hechos con el mismo grosor de trazo, dirección de luz y paleta limitada |
| Menús secos (`Visible = true/false`) | Transiciones suaves con `TweenService`, *damage lag bar*, sonido suave de pergamino/metal y espacio negativo equilibrado |

### Layout y Escalado Técnico en Roblox Studio
- **9-Slice (`SliceCenter` + `SliceScale`):** Divide los marcos exportados de Figma/Photoshop en una grilla 3×3 para estirar paneles sin deformar esquinas ornamentadas.
- **Cuidado crítico con `SliceScale`:** Como `SliceScale` trabaja en píxeles absolutos y no en escala relativa, en pantallas móviles pequeñas los bordes pueden verse demasiado gruesos. Solución: combinar `UIScale` / `UIAspectRatioConstraint` o ajustar `SliceScale` dinámicamente según la resolución del viewport.
- **Jerarquía de HUD en Combate:**
  - En exploración: HUD mínimo (barra de vida/maná/stamina compacta, brújula o nombre sutil de región al entrar).
  - En combate: visibilidad clara de Postura/Guardia, barra fantasma de daño recibido (*lag bar* blanca/roja que cae con ligero retraso) y hotbar de armas/hechizos con cooldowns legibles.

### Scripting Ideas (Luau)
- Módulo reutilizable `UIButtonController` que aplica hover/click con `TweenService` (`Enum.EasingStyle.Quint` / `Back`) + sonido sutil y registra todas las conexiones en un `Janitor`.
- Módulo `ResourceBar` para Vida, Maná, Stamina y Postura con barra principal instantánea + barra secundaria (*lag bar*) animada tras `0.15s`.
- Nunca acoplar lógica de inventario/clases dentro de los botones: la UI emite acciones por `RemoteEvent` y se actualiza reactivamente cuando el servidor confirma.

---

## 3. Investigación y Fuentes

- **9-Slice UI Scaling en Roblox Studio:**
  - Configura `ScaleType = Enum.ScaleType.Slice`, define `SliceCenter` (`Rect.new(x1, y1, x2, y2)`) para proteger las 4 esquinas y controla el grosor global con `SliceScale`.
  - Requiere atención al escalado multi-dispositivo (PC vs. móvil) mediante `UIScale` / `UIAspectRatioConstraint`.
  - Fuente: [Roblox Creator Docs — UI 9-Slice Design](https://create.roblox.com/docs/ui/9-slice-design)
- **Protocolo de Auditoría Anti-"UI de IA":** Extraído de `PROMPT_ENTRENAMIENTO_IA.md` (auditar cada pantalla como Director de Arte indie AAA: *Hollow Knight*, *Zelda*, *Metaphor*, *Frieren*).

---

## 4. Checklist de Validación (Antes de aprobar cualquier pantalla de UI)

- [ ] ¿Se eliminó cualquier señal de "UI de IA" (cero `#0F172A` neón, cero emojis, cero rectángulos genéricos)?
- [ ] ¿Respeta la paleta artesanal (pergamino, tinta oscura, latón apagado, pizarra) y máximo 2 fuentes?
- [ ] ¿Usa `9-Slice` + `UIScale` / `UIAspectRatioConstraint` probado en resoluciones de PC y móvil?
- [ ] ¿Todas las aperturas, cierres y botones usan `TweenService` con micro-interacciones y SFX sutiles?
- [ ] ¿El HUD se mantiene limpio y legible durante un combate rápido?
- [ ] ¿Las conexiones de UI se limpian con `Janitor`?

---

## 5. Takeaways for [Game Name]

- **El Grimorio como metáfora de menú:** El inventario, lista de hechizos/técnicas de clase y diario de viaje encajan de forma natural con estética de **grimorio / diario de aventurero** (pergamino, tinta, separadores finos, sonido de página), dando una identidad inconfundible estilo *Frieren*.
- **Creación de personaje sin ruletas:** La pantalla de [[Race System]] y [[Class & Progression System]] debe presentarse como un libro o ficha de aventurero sobria y elegante — **jamás** como una máquina tragamonedas de *spins*.
- **Legibilidad Melee vs. Magia:** El HUD debe hacer obvio de un vistazo el estado de **Postura/Stamina** (crucial para melee y bloqueos) y **Maná/Cooldowns** (crucial para hechizos y barreras mágicas).
