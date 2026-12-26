# Módulo 04 · UI Única y Artesanal (Que NO Parezca Hecha por IA ni Genérica)

> **Objetivo para la IA:** Aprender principios reales de diseño de interfaces de videojuegos (UX, jerarquía visual, diegética, dirección de arte en Figma y Photoshop) y su implementación pulida en Roblox Studio (`9-Slice`, `UIScale`, `UIListLayout`, `TweenService`) para crear HUDs, grimorios e inventarios con **alma artesanal** que jamás parezcan una plantilla genérica ni "UI generada por IA".

---

## Videos Recomendados

### 1. The Power of Video Game HUDs
- **Canal:** Game Maker's Toolkit
- **Enlace:** https://www.youtube.com/watch?v=4Bv45aPMGyI
- **Duración / Vistas:** 16:30 | ~1 M vistas
- **Qué debe aprender la IA:** Cómo diseñar HUDs con intención artística y claridad funcional: cuándo usar UI diegética/espacial, cómo evitar sobrecargar la pantalla y cómo hacer que las barras de vida/mana/postura pertenezcan al mundo del juego.

### 2. Can I fix Zelda's UI using Unity?
- **Canal:** Game Maker's Toolkit
- **Enlace:** https://www.youtube.com/watch?v=e4vsgC41bYg
- **Duración / Vistas:** 24 min | ~538 k vistas
- **Qué debe aprender la IA:** Caso de estudio real de UX para RPG: cómo reducir fricción en inventarios, menús de equipamiento, filtros, navegación rápida y feedback claro para el jugador.

### 3. El mejor tutorial de interfaces estilo caricatura en Roblox (con Figma)
- **Canal:** Kek
- **Enlace:** https://www.youtube.com/watch?v=z16zs2v-FNI
- **Duración / Vistas:** 41:54 | ~112 k vistas
- **Qué debe aprender la IA:** Flujo profesional completo en Figma para construir marcos, botones, sombras internas, texturas sutiles y encabezados personalizados a mano en lugar de usar rectángulos planos de Roblox Studio.

### 4. How to create Roblox Guis using Figma!
- **Canal:** MonzterDEV
- **Enlace:** https://www.youtube.com/watch?v=_UfFmap5cow
- **Duración / Vistas:** 22:08 | ~165 k vistas
- **Qué debe aprender la IA:** Pipeline de 17 capítulos para diseñar componentes vectoriales en Figma, exportarlos sin pérdida de nitidez y ensamblarlos correctamente en Roblox Studio con escalado adaptable (PC, móvil, consola).

### 5. Game UI Tutorial - Make a Game Icon without Painting on Photoshop | Path & Shape
- **Canal:** WOO Visual Art
- **Enlace:** https://www.youtube.com/watch?v=R32QxeoBNKU
- **Duración / Vistas:** 14:07 | ~91 k vistas
- **Qué debe aprender la IA:** Cómo crear íconos artesanales de fantasía (ej. un **libro/grimorio de misiones**) con formas vectoriales, iluminación coherente, biseles y textura en Photoshop, evitando íconos planos genéricos o artefactos de IA.

### 6. Roblox GUI Scripting Tutorial #5 - Tweening GUI (Beginner to Pro)
- **Canal:** TheDevKing
- **Enlace:** https://www.youtube.com/watch?v=W-vzIohhWr4
- **Duración / Vistas:** 16:07 | ~220 k vistas
- **Qué debe aprender la IA:** Fundamentos de animación de interfaces con `TweenService` (`EasingStyle.Quint`, `Quart`, `Back`) para transiciones suaves de menús, notificaciones de misiones y barras con retraso visual (*damage lag bar*).

### 7. Make Your Roblox UI Buttons SUPER Smooth in 8 Minutes!
- **Canal:** PineappleDev
- **Enlace:** https://www.youtube.com/watch?v=2z4rebjBnQA
- **Duración / Vistas:** 8:35 | ~142 k vistas
- **Qué debe aprender la IA:** Micro-interacciones táctiles (hover, click, escala, brillo y sonido sutil) que hacen que cada botón e ítem de inventario se sienta físico y responsivo.

---

## Manifiesto Anti-"UI de IA": Reglas Críticas para la IA

Cuando una IA diseña UI sin dirección artística estricta, cae en el "síndrome de interfaz genérica de IA". La IA debe **prohibir** lo siguiente y aplicar las alternativas artesanales:

| ❌ Señal de "UI hecha por IA / Genérica" (EVITAR) | ✅ Diseño de UI Artesanal RPG (APLICAR) |
| :--- | :--- |
| Tarjetas oscuras `#0F172A` con bordes neón cian/morado (`glow` excesivo) y glassmorphism genérico tipo dashboard SaaS. | Paleta **ligada al lore del mundo**: pergamino cálido envejecido, tinta sepia/carbón, latón/oro apagado, pizarra de piedra y acentos elementales discretos. |
| Todo con el mismo `UICorner = 12px`, rectángulos simétricos aburridos y márgenes uniformes sin ritmo. | **Siluetas intencionales**: esquinas biseladas/ornamentadas (`9-Slice`), divisores finos tipo manuscrito, marcos asimétricos sutiles y textura de grano/papel al 4–8% de opacidad. |
| Tipografía por defecto (`FredokaOne` o `Gotham` genérica) sin jerarquía clara ni contraste. | **Máximo 2 fuentes coherentes**: una Serif editorial/fantasía para títulos y nombres de hechizos/regiones + una Sans limpia y legible para números, daño y estadísticas. |
| Íconos emojis o arte inconsistente con estilos mezclados. | Sistema de íconos vectoriales coherentes con el mismo grosor de trazo, dirección de luz y paleta limitada. |
| Menús estáticos que aparecen/desaparecen en seco (`Visible = true/false`). | Micro-animaciones con `TweenService`, barra de daño fantasma blanca/roja que cae con ligero retraso, sonido suave de papel al abrir el Grimorio y respiración visual (espacio negativo). |
