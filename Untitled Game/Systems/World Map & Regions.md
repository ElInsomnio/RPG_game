# World Map & Regions — El Continente de Aethelis

> Back to: [[World & Exploration System]] | [[Systems Index]] | [[00 Start Here]] | [[Game Idea]]
> Mandatory Reference: [[Ref - Mod 07 Mundos Estilizados Iluminacion y Optimizacion]]
> Related Notes: [[Economy, Materials & Bestiary]] | [[Weapons Catalog - Melee (25)]] | [[Weapons Catalog - Magic (25)]] | [[Weapon & UI Art Style Guide]]

---

## Mapa Visual de Referencia

![[World_Map_Aethelis.svg]]

### Moodboard Ambiental (Estilo Anime-Fantasía de Referencia)
- **Valenora (Praderas, Abedules y Ruinas Musgosas):**
  ![[area_1_meadowvale_haven.jpg]]
  ![[area_2_whispering_birchwood.jpg]]
  ![[area_3_mossbound_ruins.jpg]]
- **Drakenvael (Cañón Otoñal Dorado y Sellos Antiguos):**
  ![[area_4_amberleaf_gorge.jpg]]
  ![[area_5_forgotten_sage_seal.jpg]]

---

## Estructura General del Mundo (2 Regiones Separadas)

El mundo de **Aethelis** está dividido en **dos regiones completamente separadas** conectadas por el **Estrecho de los Vientos Blancos** (cruce disponible mediante barco desde **Puerto Brisalba** o teletransporte en Piedra de Viaje al alcanzar **Nivel 25+**). Cada región posee su propia atmósfera, paleta de color, iluminación (`Lighting` / `Atmosphere`), fauna, minerales, tiendas y progresión de armas.

```mermaid
flowchart LR
    subgraph R1["REGIÓN 1: Tierras Centrales de Valenora (Nv. 1-30)"]
        A1["Aldea Florceleste (Nv. 1-6)"] --> P1["Pradera Flores Blancas"]
        P1 --> C1["Ciudad de Aurelión (Capital Gremial)"]
        C1 --> A2["Aldea Roblegris (Nv. 8-16)"]
        A2 --> B1["Bosque de Abedules Silenciosos"]
        C1 --> A3["Aldea Piedrallana (Minera, Nv. 15-24)"]
        A3 --> M1["Cantera de Plata y Maná"]
        B1 --> D1["Ruinas del Bastión Musgoso (Mazmorra Nv. 20-28)"]
        D1 --> J1["Santuario del Lago Espejo (Jefe R1 Nv. 30)"]
        C1 --> C2["Puerto Brisalba (Ciudad Portuaria)"]
    end

    C2 ===|"Barco / Piedra de Viaje (Nv. 25+)"| A4

    subgraph R2["REGIÓN 2: Marca Septentrional de Drakenvael (Nv. 30-65)"]
        A4["Aldea Ceniza Fría (Paso Norte, Nv. 30-38)"] --> Z1["Cañón de Hojas Doradas"]
        Z1 --> C3["Ciudad de Ocaso Áureo (Comercio Otoñal)"]
        C3 --> A5["Aldea Lumbrealba (Aguas Termales, Nv. 38-48)"]
        A5 --> Z2["Páramo de Escarcha Eterna"]
        Z2 --> C4["Ciudadela de Vaelkor (Bastión del Norte)"]
        C4 --> M2["Minas de Obsidiana y Mitrilo (Nv. 44-54)"]
        M2 --> A6["Aldea Umbravieja (Borde Yermo, Nv. 48-58)"]
        A6 --> D2["Catedral Hundida del Eclipse (Mazmorra Nv. 52-60)"]
        D2 --> J2["Trono de la Ruina Boreal (Jefe R2 Nv. 65)"]
    end
```

---

## REGIÓN 1: Tierras Centrales de Valenora *(Niveles 1 – 30)*

### Ambiente Único e Iluminación (Basado en [[Ref - Mod 07 Mundos Estilizados Iluminacion y Optimizacion]])
- **Sensación y Estética:** Fantasía contemplativa, luminosa y serena inspirada en los primeros compases del viaje de *Frieren*. Colinas suaves de pasto verde-dorado, campos de flores azul celeste, abedules blancos con hojas que caen suavemente, caminos empedrados y viejas torres de vigilancia cubiertas de musgo.
- **Dirección de Iluminación (`Lighting` / `Atmosphere`):**
  - Sol cálido de mañana/tarde, sombras suaves y azuladas (nunca negras).
  - `Atmosphere`: neblina suave celeste-marfil en el horizonte (`Density` baja, `Haze` moderada) para dar escala al viaje.
  - `Bloom` muy sutil: solo destacan las flores luminosas, cristales de maná y hechizos.
- **Landmarks Visuales:** La **Torre Blanca del Gremio** en Aurelión, el **Faro de Cristal** de Puerto Brisalba y el **Arco Caído** sobre el Lago Espejo.

### Ciudades de Valenora (2)
1. **Ciudad de Aurelión *(Capital Comercial y Gremial)***
   - **Estilo:** Murallas de piedra caliza clara, tejados azul pizarra, plazas amplias con fuentes y un lago sereno al costado.
   - **Servicios:** Gremio de Aventureros (cambio/progreso de clase), **Forja Real del Yunque Blanco** (armas melee Poco Comunes/Raras), **Ateneo de Cristal** (báculos/grimorios R1) y Mercado de Viajeros.
2. **Puerto Brisalba *(Ciudad Portuaria y Acantilados)***
   - **Estilo:** Casas blancas escalonadas sobre acantilados frente al mar, puentes de madera y un gran faro impulsado por cristales de maná.
   - **Servicios:** Muelle de cruce a la Región 2, **Armería del Faro** (armas ágiles/costeñas) y **Bazar de Reliquias Marinas**.

### Aldeas de Valenora (3)
1. **Aldea de Florceleste *(Inicio, Nv. 1–6)***: Aldea tranquila rodeada de flores azul pálido y molinos. Tiendas iniciales: **Herrero Veterano Bram** (melee Común) y **Aprendiz Selene** (magia Común).
2. **Aldea de Roblegris *(Linde del Bosque, Nv. 8–16)***: Aldea maderera en el borde del Bosque de Abedules. Especializada en maderas ligeras, dagas, hachas y varas.
3. **Aldea de Piedrallana *(Puesto Minero, Nv. 15–24)***: Asentamiento excavado junto a canteras de hierro, plata lunar y geodas de cristal. Sede de la **Forja Minera de Piedrallana**.

### Zonas de Aventura y Mazmorras (Región 1)
- **Pradera de las Flores Blancas (Nv. 1–8):** Lobos de Pradera, Bandidos novatos, Hierro de Pradera y Madera de Abedul.
- **Bosque de los Abedules Silenciosos (Nv. 8–16):** Espíritus de Abedul, Bandidos del Camino, Cobre Rúnico.
- **Cantera de Plata y Vetas de Maná (Nv. 14–22):** Gólems de Musgo, vetas ricas de Plata Lunar y Cristal de Maná Puro.
- **Ruinas del Bastión Musgoso *(Mazmorra, Nv. 20–28)*:** Centinelas de Ruina, Bronce de Ruina Antigua y cofres de planos Raros.
- **Santuario del Lago Espejo *(Arena de Jefe, Nv. 28–30)*:** Jefe **Aurelio, Guardián del Lago Espejo**.

---

## REGIÓN 2: Marca Septentrional de Drakenvael *(Niveles 30 – 65)*

### Ambiente Único e Iluminación (Basado en [[Ref - Mod 07 Mundos Estilizados Iluminacion y Optimizacion]])
- **Sensación y Estética:** Territorio duro, antiguo y majestuoso donde se libraron las viejas guerras contra fuerzas oscuras. Combina **cañones de bosques otoñales dorados y carmesí** al sur de la región con **mesetas nevadas, bosques petrificados, aguas termales humeantes y catedrales de obsidiana** hacia el extremo norte.
- **Dirección de Iluminación (`Lighting` / `Atmosphere`):**
  - **Sub-bioma Otoñal (Ocaso Áureo):** Luz ámbar inclinada, `Atmosphere` cálida-brumosa, partículas suaves de hojas doradas.
  - **Sub-bioma Glacial/Ruinas (Vaelkor y Umbravieja):** Luz fría gris-azulada, niebla de altura densa, nieve fina en cliente y auroras verdes/violetas muy sutiles de noche.
  - Interiores/mazmorras iluminados con braseros de fuego azul-dorado y luz de rebote para mantener legibilidad total en combate.
- **Landmarks Visuales:** Los **Puentes Colgantes del Cañón Dorado**, la **Aguja de Vaelkor** y la **Cúpula Fracturada de la Catedral del Eclipse**.

### Ciudades de Drakenvael (2)
1. **Ciudad de Ocaso Áureo *(Ciudad Puente del Cañón)***
   - **Estilo:** Construida sobre puentes de piedra rojiza y balcones entre árboles gigantes de hojas doradas.
   - **Servicios:** **Taller de la Hoja Carmesí** (armas melee Épicas ágiles) y **Torre del Astrolabio** (báculos/astrolabios Épicos).
2. **Ciudadela de Vaelkor *(Bastión del Norte)***
   - **Estilo:** Gran fortaleza militar y académica de basalto oscuro, cobre envejecido y estandartes azul-oro sobre un acantilado helado.
   - **Servicios:** **Gran Forja del Acero Estelar** (Legendarias melee), **Sanctum de los Archimagos del Norte** (Legendarias/Míticas mágicas) y **Casa de Contratos de Élite**.

### Aldeas de Drakenvael (3)
1. **Aldea de Ceniza Fría *(Paso del Norte, Nv. 30–38)***: Primer refugio al desembarcar en el Norte. Tienda de equipo de transición y forja básica de Obsidiana Glacial.
2. **Aldea de Lumbrealba *(Valle de Aguas Termales, Nv. 38–48)***: Refugio envuelto en vapor cálido y cristales térmicos. Especializada en armas elementales de hielo/vapor y templado de gemas.
3. **Aldea de Umbravieja *(Borde de las Tierras Yermas, Nv. 48–58)***: Puesto fronterizo sombrío de cazadores veteranos. Hogar del **Forjador Ermitaño Kaelen**, único capaz de forjar recetas **Míticas**.

### Zonas de Aventura y Mazmorras (Región 2)
- **Cañón de las Hojas Doradas (Nv. 30–40):** Espectros del Cañón, Wargs Invernales, Madera de Fresno Dorado y Bronce de Ruina.
- **Páramo de la Escarcha Eterna (Nv. 38–48):** Wargs Invernales, Autómatas Rúnicos, vetas de Obsidiana Glacial y Corazón de Escarcha.
- **Minas Profundas de Obsidiana y Mitrilo (Nv. 44–54):** Autómatas Rúnicos, Caballeros Juramentados Caídos, vetas de **Acero Estelar / Mitrilo del Alba**.
- **Catedral Hundida del Eclipse *(Mazmorra, Nv. 52–60)*:** Magos del Sello Roto, Caballeros Caídos y **Sub-Jefe: Lady Isolde, Segadora de la Luna Fría (Nv. 58)**.
- **Trono de la Ruina Boreal *(Arena Endgame, Nv. 60–65)*:** **Jefe Final R2: Malakor, Soberano del Eclipse Boreal (Nv. 65)** y nodos de **Fragmento de Eclipse**.

---

## Notas de Optimización Futura (Pre-Producción)
- Cada región se construirá iniciando con **Greyboxing** para validar distancias de viaje, tiempos de Dash y *sightlines* antes de detallar.
- Todo follaje, flores y nieve decorativa usará `CanCollide = false`, `CanTouch = false`, `CanQuery = false`, `CastShadow = false` y se diseñará pensando en `StreamingEnabled = true` (o separación en 2 *Places* del mismo universo si las regiones crecen mucho).
