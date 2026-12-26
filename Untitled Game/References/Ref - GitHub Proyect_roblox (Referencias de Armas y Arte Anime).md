# Ref — GitHub `ElInsomnio/Proyect_roblox` (Referencias de Armas y Arte Anime-Fantasía)

> Back to: [[References Index]] | [[Ref - Manual Maestro y Reglas de Produccion IA]] | [[00 Start Here]]
> Related Systems: [[Weapon & UI Art Style Guide]] | [[Weapons Catalog - Melee (25)]] | [[Weapons Catalog - Magic (25)]] | [[3D Assets & Animation Pipeline]] | [[Combat System]] | [[World Map & Regions]]

- **Date Added:** 2026-12-25
- **Source / Link:** [github.com/ElInsomnio/Proyect_roblox](https://github.com/ElInsomnio/Proyect_roblox)
- **Saved Local Copy:** `References/GitHub_Proyect_roblox/` + assets organizados en `References/ConceptArt/Weapons/` (50 armas) y `References/ConceptArt/Areas/` (5 biomas)
- **Origin / Style:** Biblioteca conceptual de RPG de fantasía anime inspirada en *Frieren: Beyond Journey's End*
- **Tags:** `#reference` `#weapons` `#anime-fantasy` `#turnaround` `#blender` `#3d-modeling` `#art-direction`

---

## 1. Qué contiene esta referencia

El repositorio contiene un catálogo visual de **50 láminas turnaround pintadas a mano** (25 armas melee + 25 armas mágicas) y **5 ilustraciones de áreas ambientales**, todas con una dirección artística coherente de **fantasía medieval-anime** pensada directamente para producción 3D en Blender y Roblox Studio.

### Muestras Visuales Clave del Estilo Aprobado

![[oathbound_relic_blade.jpg]]
![[crescent_war_scythe.jpg]]
![[lunar_ringed_archstaff.jpg]]
![[twilight_veil_grimoire.jpg]]
![[area_1_meadowvale_haven.jpg]]

---

## 2. Estudio y Desglose para Roblox

### Estilo Visual (El Estándar Oficial de Armas del Juego)
Lo que hace que estas armas se sientan **fantásticas, limpias y con esencia de anime** (en contraste con gráficos vectoriales planos o armas genéricas sobrecargadas):
1. **Lineart / Contorno Cel-Shaded Pintado:** Bordes oscuros definidos con grosor sutilmente variado, biseles de acero cepillado pintados a mano y pequeños desgastes/muescas creíbles que dan historia al arma.
2. **Siluetas Heroicas y Asimetría Elegante:** Guardas aladas asimétricas (`voidglass_sovereign_blade`), huecos en forma de rombo en la hoja (`oathbound_relic_blade`), anillos giroscópicos de latón (`lunar_ringed_archstaff`, `sunken_astrolabe_orb`), cadenas enrolladas con runas (`runic_chain_gauntlets`) y hojas articuladas (`coppervine_whip_blade`).
3. **Brillo Mágico Sobrio (Esencia *Frieren*):** En lugar de cubrir toda el arma de neón, las runas talladas y las gemas suspendidas (rubí-zafiro, amatista, celeste, esmeralda) actúan como **focos puntuales de luz**. Al abrir los grimorios (`twilight_veil_grimoire`, `codex_of_echoes`), flotan círculos mágicos geométricos finos sobre páginas de pergamino.
4. **Materiales Cálidos y Orgánicos:** Cuero trenzado en empuñaduras, madera con vetas pintadas, latón/bronce envejecido, hierro forjado y cintas textiles que caen con elegancia (`tempest_spire_archstaff`, `gale_weave_twin_talismans`).

### Layout de Producción 3D (Turnarounds 3-Vistas para Blender)
- Cada referencia presenta **Vista Frontal | Vista Lateral (grosor real) | Vista 3/4 en Perspectiva** sobre fondo gris neutro de estudio (`#DCDCD8`).
- Esto elimina la adivinanza al modelar en Blender ([[Ref - Mod 03 Modelado 3D Blender para Roblox]]): se coloca la vista frontal y lateral como *Reference Images* ortogonales, manteniendo proporciones exactas, origen en la empuñadura y presupuesto de 500–2,500 tris por arma.

### Mecánicas & Ideas de Scripting (Luau / Roblox)
Del estudio del repositorio destacan 3 mecánicas geniales que se integran perfecto con nuestro [[Combat System]] y [[Economy, Materials & Bestiary]]:
1. **Imbuimiento Temporal de Maná en Armas Melee (*Weapon Mana Imbuement*):** Permitir que guerreros o híbridos canalicen maná en sus runas talladas durante 15–20 s para encender el brillo rúnico del arma (usando `Highlight` / textura emisiva sutil + `Trail`) y ganar alcance leve o choque contra proyectiles menores.
2. **Longevidad Horizontal de Forja (*Smithing Upgrades*):** Permitir mejorar armas Comunes/Poco Comunes con minerales de Región 2 para que un arma favorita no se vuelva inútil por nivel, manteniendo el principio de **cero RNG y 100% habilidad**.
3. **Cintas y Partes Secundarias Animables:** En armas con cadenas (`crescent_war_scythe`, `runic_chain_gauntlets`), cintas (`tempest_spire_archstaff`) o cristales flotantes (`voidglass_sovereign_blade`, `crownwood_sovereign_staff`), animar los huesos secundarios con *damped track* en Blender o `Motor6D`/rotación ligera en cliente (`RunService.RenderStepped`) para dar vida anime en movimiento.

### UI & Integración Visual
- Al inspeccionar un arma en el **Grimorio de Arsenal** ([[Weapon & UI Art Style Guide]]), mostrar su render 3D (`ViewportFrame` con luz cálida suave) o su vista 3/4 recortada sobre fondo pergamino, evitando cajas oscuras neón.

---

## 3. Cómo Potenciar la "Esencia Anime (*Frieren*)" al Modelar estas Armas

Sobre la base fantástica de las 50 láminas, aplicaremos 4 reglas de toque anime en cada arma:
- **Poesía visual y desgaste noble:** Armas que parecen haber acompañado un viaje largo (cintas al viento, filigrana fina de estrellas/flores/lunas, pátina suave en el bronce).
- **Reactividad al Maná:** Las runas grabadas en la hoja o asta permanecen tenues en reposo y se encienden limpiamente al activar `[Z]`, `[X]` o al hacer *Parry* perfecto.
- **Geometría mágica limpia:** En grimorios y báculos, los efectos al castear usan anillos concéntricos y hexágonos finos ([[Ref - Mod 05 VFX y Efectos Visuales]]) que evocan la magia analítica y elegante del anime.
- **Proporción estilizada legible en R15:** Hojas ligeramente más expresivas y empuñaduras estilizadas para que en tercera persona en Roblox Studio se lean con claridad absoluta a 30 studs.

---

## 4. Fuentes y Referencias

- Repositorio fuente provisto por el usuario: [ElInsomnio/Proyect_roblox](https://github.com/ElInsomnio/Proyect_roblox)
- Pipeline 3D y exportación Blender → Roblox: [[Ref - Mod 03 Modelado 3D Blender para Roblox]]
- Reglas de VFX por 3 fases y geometría limpia: [[Ref - Mod 05 VFX y Efectos Visuales]]

---

## 5. Takeaways for [Game Name]

- **Reemplazo completo de las referencias planas anteriores:** Todas las 50 armas de [[Weapons Catalog - Melee (25)]] y [[Weapons Catalog - Magic (25)]] adoptan ahora estas **50 láminas turnaround pintadas a mano** como su referencia oficial de diseño y modelado 3D.
- **Ampliamos la variedad melee:** Incorporar escudos+maza, guanteletes con cadenas rúnicas, espada-látigo segmentada, kris gemelos, guadañas y lanzas solares enriquece enormemente el combate fluido melee vs. magia.
- **Listas para Blender desde el día 1:** Tener vista frontal, lateral y 3/4 para cada una de las 50 armas acelera enormemente la futura fase de modelado en Blender sin tener que improvisar proporciones.
