# Weapon & UI Art Style Guide — [Game Name]

> Back to: [[Systems Index]] | [[UI & HUD System]] | [[3D Assets & Animation Pipeline]] | [[00 Start Here]]
> Mandatory References: [[Ref - Mod 04 UI Unica y Artesanal]] | [[Ref - Mod 03 Modelado 3D Blender para Roblox]] | [[Ref - Mod 05 VFX y Efectos Visuales]] | [[Ref - Manual Maestro y Reglas de Produccion IA]]

---

## 1. Referencia Visual de Interfaz (UI Artesanal Anti-"UI de IA")

![[UI_Style_Concept.svg]]

---

## 2. Estilo de UI (Dirección de Arte Artesanal estilo *Frieren*)

Cumple estrictamente el **Manifiesto Anti-"UI de IA"** de [[Ref - Mod 04 UI Unica y Artesanal]]: **prohibido** usar tarjetas oscuras `#0F172A`, bordes neón cian/morado, glassmorphism tipo dashboard SaaS, emojis como íconos o rectángulos planos con `UICorner = 12`.

### Paleta Oficial de UI
- **Pergamino Principal (Fondos de Grimorio/Menús):** `#EFE5D1` (cálido) / `#E3D4B8` (sombra de página)
- **Tinta Sepia / Carbón (Texto y Trazos):** `#241E19` (títulos) / `#4A3F35` (texto secundario)
- **Pizarra Oscura de Piedra (Fondo HUD en combate):** `#23272E` al 85% de opacidad (nunca negro puro ni neón)
- **Latón / Oro Envejecido (Marcos `9-Slice` y ornamentos):** `#C4A259` (borde) / `#8A6D33` (bisel oscuro)
- **Acentos Funcionales del HUD:**
  - **Vida (HP):** `#B5423E` (rojo carmesí cálido) + barra de retraso (*lag bar*) `#F0D6A8`
  - **Maná:** `#3E78A8` (azul zafiro arcano)
  - **Stamina / Postura:** `#C9A449` (ámbar dorado)

### Tipografía (Máximo 2 Familias)
1. **Títulos, Regiones, Nombres de Armas y Hechizos:** Serif editorial/fantasía clásica (ej. *Cinzel / Cormorant Garamond / Fondamento* en Figma → `Merriweather` o `Antique` en Roblox Studio).
2. **Números, Daño, Cooldowns, Stats y Descripciones:** Sans-Serif limpia y de alta lectura en combate (ej. *Inter / Plus Jakarta Sans* → `SourceSans` / `BuilderSans` limpia).

### Layout del HUD y Menús
- **Esquina Inferior Izquierda (Compacta):** Retrato minimalista de Raza/Clase + Nivel + 3 barras estilizadas con puntas biseladas (HP con *lag bar*, Maná, Postura/Stamina).
- **Centro Inferior (Hotbar Estilo Action RPG / Blox Fruits):**
  - Ranuras de armas equipadas (Melee + Mágica) + **2 ranuras grandes de Habilidad Única (`[Z]` y `[X]`)** con íconos artesanales pintados/vectoriales, enfriamiento radial en latón y brillo tenue cuando están listas.
- **Superior Central (Sutil y Contextual):** Banner de pergamino translúcido que aparece brevemente con `TweenService` al entrar en una nueva ciudad, aldea o mazmorra (ej. *«Ciudad de Aurelión — Tierras Centrales»*), desapareciendo en exploración para dejar la vista libre.
- **Menú Principal (Metáfora de Grimorio / Diario de Viaje):** Al pulsar `Tab`/`M`, se abre un libro ilustrado con sonido suave de papel: pestañas de **Personaje & Raza**, **Arsenal (50 Armas)**, **Grimorio de Habilidades**, **Mapa de Aethelis** y **Materiales/Forja**.
- **Implementación futura en Roblox Studio:** Todos los marcos en Figma → `9-Slice` (`SliceCenter` + `UIScale` / `UIAspectRatioConstraint`), animaciones con `TweenService` (`Quint`/`Back`) y limpieza con `Janitor`.

---

## 3. Estilo de Armas (Melee vs. Magia — Estándar Anime-Fantasía 3-Vistas)

Basado en [[Ref - GitHub Proyect_roblox (Referencias de Armas y Arte Anime)]], [[Ref - Mod 03 Modelado 3D Blender para Roblox]] y [[Ref - Mod 05 VFX y Efectos Visuales]], combinando **fantasía medieval artesanal** con la **esencia poética y limpia del anime *Frieren: Beyond Journey's End*** (sin copiar diseños ni nombres originales).

### Reglas Visuales Compartidas (Estándar Aprobado)
- **Formato de Referencia 3-Vistas (Turnaround):** Cada arma se diseña en lámina **Frontal | Lateral | 3/4** sobre fondo gris neutro, lista para modelado ortogonal en Blender.
- **Acabado Cel-Shaded / Hand-Painted Anime:** Contornos oscuros limpios, biseles metálicos pintados con variación tonal, desgaste sutil de viaje, vetas de madera cálidas y cuero trenzado (nunca plástico liso ni SVGs planos).
- **Esencia Anime (*Toque Frieren*):**
  - **Ornamentación con alma:** Filigrana fina de latón/plata, motivos astronómicos (lunas, constelaciones, astrolabios), botánicos (raíces, flores, abedul) y cintas textiles fluidas al viento.
  - **Asimetría heroica:** Guardas aladas asimétricas, aberturas romboidales en hojas, pomos de cristal suspendido y anillos giroscópicos alrededor de gemas facetadas.
  - **Runas reactivas y brillo sobrio:** Las runas talladas y cristales brillan de forma contenida en reposo y se intensifican solo al canalizar `[Z]`/`[X]`, imbuir maná o ejecutar un *Parry* perfecto (jamás saturar el `Bloom`).

### Identidad Visual: 25 Armas Melee
- **Familias ampliadas:** Espadas cortas/largas/heroicas, Mandobles estelares y de cristal, Sables curvos, Estoques de media luna, Hachas y Grandes Hachas rúnicas, Lanzas, Alabardas y Picas, Martillos y Mazos, Escudos+Maza, Dagas y Kris gemelos, Espada-Látigo articulada, Guanteletes/Cestus con cadenas rúnicas y **2 Guadañas icónicas** (`M13` y `M25`).
- **Combate (Mod 02):** Dependen de **Stamina**, combos M1 fluidos (4–5 golpes), presión de **Postura**, *dash-cancel*, imbuimiento opcional de maná y **2 habilidades únicas (`[Z]` y `[X]`)**.

### Identidad Visual: 25 Armas Mágicas
- **Familias:** Báculos viajeros de madera y anillos giroscópicos, Báculos alados y de combate, Báculos pastorales/sagrados (*croziers*), Varitas simples y dobles (eclipse), Talismanes gemelos con cintas, Grimorios abiertos con círculos mágicos geométricos flotantes, Bastones de basalto/brasa y Orbes/Astrolabios celestiales.
- **Combate (Mod 02):** Dependen de **Maná**, M1 con `SphereCast`, barreras geométricas hexagonales y **2 habilidades únicas (`[Z]` y `[X]`)** con círculos mágicos de anticipación legible.

---

## 4. Estructura de Habilidades por Arma (Estilo Blox Fruits Balanceado)

Cada una de las 50 armas tiene:
- **Ataque Básico (`M1`)** + **Ataque Pesado / Defensivo (`M2`)** propios de su familia.
- **Habilidad `[Z]` *(Desbloqueo: Maestría de Arma Nv. 15)***: Habilidad táctica principal de enfriamiento corto/medio (6–12 s).
- **Habilidad `[X]` *(Desbloqueo: Maestría de Arma Nv. 40)***: Técnica insignia de mayor impacto visual y mecánico (14–22 s), con telegrafiado claro para contrajuego justo.
