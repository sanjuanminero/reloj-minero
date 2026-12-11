# RELOJ MINERO SAN JUAN — CONTEXTO COMPLETO PARA CLAUDE CODE
**Cuenta:** @sanjuanminero · **Versión actual:** v15 · **Última actualización del contexto:** diciembre 2026
**Objetivo de esta sesión de Code:** automatizar (a) la publicación del sitio y (b) la generación de contenido para Instagram.

> Este documento resume TODO lo trabajado en las sesiones previas (concepto, datos, diseño, generador de Instagram, publicación). Pegalo como `CONTEXTO.md` o `CLAUDE.md` en la raíz del repo para que Claude Code tenga el panorama completo desde el primer prompt.

---

## 0. QUÉ QUIERO CONSTRUIR AHORA (META DE AUTOMATIZACIÓN)

1. **Publicación automática del sitio**: el `index.html` (el Reloj Minero) vive en un repo de GitHub y se publica solo vía GitHub Pages. Idealmente con un GitHub Action que valide el HTML/JS en cada push.
2. **Generación automática de contenido de Instagram**: un pipeline que tome los datos de los 27 proyectos y genere los posts (1080×1080) y stories (1080×1920) como PNG, listos para subir, sin tener que pedirlos uno por uno.
3. **Fuente de datos única**: hoy los datos viven hardcodeados en el array `DATA` del HTML. Quiero evaluar centralizarlos en un solo archivo (JSON o Google Sheet CSV) que alimente tanto el sitio como el generador de IG.

Decisiones de arquitectura a tomar con Code: ¿datos en JSON local versionado en git, o Google Sheet publicado como CSV? El HTML ya tiene código preparado para leer un `SHEET_CSV_URL` (integración latente, no activada).

---

## 1. PROPÓSITO Y AUDIENCIA

El **Reloj Minero San Juan** es una herramienta interactiva de divulgación que visualiza el ciclo de vida completo de los proyectos mineros metalíferos de San Juan, Argentina, usando una metáfora de reloj de 24 horas.

- **Audiencia:** público general, comunidad minera, medios.
- **Objetivo:** comunicar de forma visual y accesible en qué etapa está cada proyecto.
- **Canal:** Web (HTML estático, mobile-first) + Instagram (@sanjuanminero).
- **Es un único archivo HTML estático**, sin dependencias salvo Google Fonts.

---

## 2. METÁFORA DEL RELOJ (MARCO CONCEPTUAL CENTRAL)

```
00:00 = Inicio de exploración (prospecto)
12:00 = Primera producción comercial
24:00 = Cierre definitivo de la mina
```

### Regla 12+12
| Segmento | Período | Contenido |
|---|---|---|
| 00:00 → 12:00 | Pre-producción | Prospecto → Exploración → Expl. avanzada → Pre-producción |
| 12:00 → 24:00 | Post-producción | Producción → Cierre |

### Reglas de posicionamiento de horas (IMPORTANTE — no romper)
- **Siempre intervalos de cuarto de hora** (12:15, 12:30, 12:45 — nunca 12:06).
- La posición combina modelado matemático del ciclo + ponderación cualitativa de hitos (aprobación EIA/DIA, RIGI, FS completa, inicio construcción, FID).
- El "reloj congelado" (`frozen:true`) aplica solo a proyectos `latente` y activa el badge ⏸.

---

## 3. ETAPAS Y COLORES (no cambiar sin pedir)

| ID interno | Label | HEX etapa | LED HEX |
|---|---|---|---|
| `cierre` | Cierre | `#C0392B` | `#FF5040` |
| `produccion` | Producción | `#1A7A3A` | `#39E05A` |
| `preproduccion` | Pre-producción | `#1A50A0` | `#4A8FFF` |
| `exploracion_avanzada` | Exploración avanzada | `#7A4A1A` | `#FFAA00` |
| `exploracion` | Exploración | `#5A2D6E` | `#D070FF` |
| `prospecto` | Prospecto | `#607090` | `#5ACFFF` |
| `latente` | Latente / Congelado | `#404858` | `#7090B0` |

Orden de render: `cierre → produccion → preproduccion → exploracion_avanzada → exploracion → prospecto → latente`.

---

## 4. DATOS DE PROYECTOS

> **Fuente única de verdad: `data/proyectos.json`.** El `index.html` y el `kiosk.html` lo consumen por `fetch`; ya no hay array `DATA` hardcodeado. El JSON tiene cuatro bloques: `meta`, `proyectos[]`, `logos{}`, `gantt[]` y `predicciones[]`. Validar siempre con `npm run validate` (o `node scripts/validate.js`) antes de pushear.

**Estado v13 — 27 proyectos, datos verificados al 30/08/2026.**

### En producción
| Proyecto | Empresa | Metal | Depto | Hora |
|---|---|---|---|---|
| Hualilán | Challenger Gold / Golden Mining | Au/Ag/Zn | Ullum | 12:00 |
| Veladero | Barrick / Shandong Gold (50/50) | Au/Ag | Iglesia | 18:45 |
| Casposo | Austral Gold (Grupo Elsztain) | Au/Ag | Calingasta | 21:15 |
| Gualcamayo | Minas Argentinas (AISA) | Au/Ag | Jáchal | 21:30 |

### Pre-producción
| Proyecto | Empresa | Metal | Depto | Hora |
|---|---|---|---|---|
| El Pachón | Glencore | Cu/Mo | Calingasta | 08:00 |
| Gualcamayo DCP | Minas Argentinas (AISA) | Au | Jáchal | 09:00 |
| Los Azules | McEwen Copper | Cu | Calingasta | 10:30 |
| Vicuña / Josemaría | Vicuña Corp (Lundin Mining / BHP 50-50) | Cu/Au/Ag | Iglesia | 11:15 |

### Exploración avanzada
| Proyecto | Empresa | Metal | Depto | Hora |
|---|---|---|---|---|
| Taguas | Orvana Minerals | Au/Ag | Iglesia | 05:30 |
| Del Carmen | Shandong Gold | Au/Ag | Iglesia | 05:30 |
| La Coipita | Teck Resources / AbraSilver | Cu/Mo | Calingasta | 06:15 |
| Chita Valley | Minsud Resources / South32 | Cu/Mo/Au | Iglesia | 06:45 |
| Altar | Aldebaran (80%) / Sibanye-Stillwater (20%) | Cu/Au/Mo | Calingasta | 07:45 |

### Exploración
| Proyecto | Empresa | Metal | Depto | Hora |
|---|---|---|---|---|
| Zorro | Sable Resources | Cu/Au | Iglesia | 02:45 |
| TMT | Vantage Metals (ex Belararox) | Cu/Au | Iglesia | 03:00 |
| Nacimiento | Argentina Fortescue S.A.U. | Cu | Iglesia | 03:00 |
| Vanesa I y II | Argentina Fortescue S.A.U. | Cu/Mo | Calingasta | 03:30 |
| San Francisco de los Andes | Aurora Mining (King Copper Discovery) | Cu/Bi/Au/Ag | Calingasta | 03:30 |
| El Fierro | Sable Resources / Moxico Resources | Au/Ag | Iglesia | 03:45 |
| Don Julio | Sable Resources / South32 | Cu/Au/Mo | Iglesia | 04:00 |
| Filo Sur | Mogotes Metals / Rio Tinto (5%) | Cu/Au/Ag/Mo | Iglesia | 04:15 |
| Lunahuasi | NGEx Minerals / Grupo Lundin | Cu/Au/Ag | Iglesia | 04:30 |
| Piuquenes | Andina Copper (ex Pampa Metals) | Cu/Au | Calingasta | 04:45 |

### Prospecto
| Proyecto | Empresa | Metal | Depto | Hora |
|---|---|---|---|---|
| La Ortiga | IPEEM / a licitar | Au/Ag | Iglesia | 02:00 |
| Jagüelito | Shandong Gold | Au/Ag | Iglesia | 02:30 |
| Rincones de Araya | IPEEM (licitación 2026) | Cu/Au | Calingasta | 03:00 |

### Latente / Congelado
| Proyecto | Empresa | Metal | Depto | Hora |
|---|---|---|---|---|
| Lama (Pascua-Lama ARG) | Barrick Mining | Au/Ag/Cu | Iglesia | 07:00 ⏸ |

> **Correcciones históricas ya aplicadas (no revertir):** Veladero en 18:45 (20 años de producción); Hualilán en depto **Ullum** (no Jáchal); Gualcamayo es `produccion` y el DCP es proyecto separado en `preproduccion`; Río Cenicero lo opera Minera Peregrine Argentina S.A.U. (subsidiaria local de Aldebaran, mismo grupo que Altar).

> **Proyectos descartados del dataset (verificado ago-2026, no volver a agregarlos sin chequear):**
> - **San Jorge** (Cu/Mo) NO está en Calingasta: es *PSJ Cobre Mendocino*, en Las Heras, **Mendoza**. Entró al RIGI en may-2026 por US$891M. El esquema bi-provincial con San Juan fue abandonado en 2025.
> - **Chinchillas** (Ag/Pb/Zn) es una mina de **Jujuy** (SSR Mining / Puna Operations), no de Iglesia.
> - **Puyú Mahuida** y **Río Cenicero** no tienen novedades públicas verificables; quedan fuera hasta tener datos citables.
> - **"Río Blanco" de Fortescue NO EXISTE.** Aparece en una sola nota de prensa (Tiempo de San Juan, 15/01/2026) y en ninguna otra fuente. El sitio oficial de Fortescue lista exactamente dos proyectos en Argentina: **Nacimiento** y **Susana** (Calingasta). Probable confusión con Susana o con Río Salinas. No cargarlo.
> - **"Sayanca"** (Fortescue, Iglesia) aparece sólo en un agregador sin citas. Sin corroborar, no cargar.

### Estructura de cada objeto de `proyectos[]`
`nombre, etapa, hora, empresa, metal, depto, frozen, desc, recursos, historial[], nota_hist, factores[]`
- `historial[]`: `{n, a (período), dur (años), c (color), hi (hora inicio), hf (hora fin), hs (horas en el reloj)}`
- `factores[]`: `{l (label), v (valor 0-100)}` — 5 factores que determinan la posición en el reloj, se dibujan como barras de %.
- `logos{}` mapea nombre de proyecto → URL de logo (clearbit). **Cuidado al editar con scripts: en sesiones previas se borró accidentalmente `LOGOS`. Validar siempre.**

---

## 5. SISTEMA DE DISEÑO

### Tipografías (Google Fonts)
| Uso | Familia |
|---|---|
| Títulos / logotipo | `Bebas Neue` |
| Datos / monoespaciado | `Share Tech Mono` |
| Cuerpo / UI | `DM Sans` |

### Paleta (variables CSS)
```css
--bg:#F2EFE9; --bg2:#FAFAF7; --bg3:#EDEAE3; --bg4:#E4E0D8;
--border:#D8D2C8; --border2:#C4BDB0; --border3:#A89E90;
--amber:#8A5200; --amber-mid:#B86800;
--led-bg:#1C1A16;
--text1:#1A1410; --text2:#4A3C2C; --text3:#7A6A58; --text4:#A89878;
```

### Display LED 7-segmentos
Componente JS que renderiza la hora como dígitos segmentados (relojes digitales clásicos). Aparece en cada tarjeta y en el modal. Dos tamaños: `'sm'` (tarjetas) y `'lg'` (modal). Color según etapa. Fondo `#1C1A16` con sombra interior. Funciones clave: `buildDigit()`, `buildColon()`, `buildLED()`, tabla `SEG7`.

### ELEMENTOS RECHAZADOS (nunca usar)
- ❌ Fuente **Playfair Display**
- ❌ Divisiones / badges **AM/PM** (chocan con etiquetas de metal Au/Ag/Cu)
- ❌ Reloj **analógico** con agujas (superado por los displays LED)
- ❌ Cualquier referencia a **DAMS SRL** en los outputs
- ❌ Layouts **densos con texto chico que obligue a hacer zoom**

---

## 6. ESTRUCTURA DEL SITIO (TABS)

```
⬡ PROYECTOS    → Grid de tarjetas filtrable por etapa (LED + nombre + empresa + depto)
◷ GRAN RELOJ   → Canvas infográfico: dos mitades (00→12 / 12→24), arcos por etapa + badges de proyectos
◈ COMPARACIÓN  → Comparador regional de ciclos de vida: 36 proyectos de AR/CL/PE (ver §15)
◎ PREDICCIONES → Cards con hitos proyectados 2026–2035 por proyecto
```

Funciones JS principales: `showTab()`, `render()` (grid), `openModal()`, `setFilter()`, `drawGranRelojes()`/`_drawInfographic()` (canvas), `_buildGantt()`/`_gxChart()`, `_buildPred()`.

**Punto abierto declarado:** mejorar el impacto visual del Gran Reloj (canvas) — es el principal pendiente de diseño.

---

## 7. GENERADOR DE CONTENIDO INSTAGRAM (herramienta separada)

Archivos HTML separados que renderizan posts en `<canvas>` y los descargan como PNG (sin screenshots). Mismo sistema de diseño que el sitio.

### Formatos
- **Posts cuadrados:** 1080×1080px
- **Stories:** 1080×1920px (9:16)
- Cada canvas tiene botón `↓ PNG` que descarga el archivo individual.
- Constantes de diseño replicadas en el generador: `BG='#F2EFE9'`, `AM2='#B86800'`, `BB="'Bebas Neue'..."`, `MN="'Share Tech Mono'..."`, objeto `ST{}` con etapas+LED+rango horario.

### "MODO DISEÑO INTENCIONAL" (default obligatorio para posts)
Tras feedback explícito ("posts que no necesiten zoom"), se definió el estándar:
- **Un solo héroe visual dominante** por post (ej: el número "6" a 520px).
- **Contraste extremo de tamaños** (520px vs 22px, sin tamaños intermedios que diluyan).
- **Espacio negativo activo** (el vacío dirige la mirada, no se rellena por reflejo).
- **Jerarquía de 3 niveles, no 5:** VEO (héroe) → LEO (título/dato) → DETALLO (datos chicos).
- **Texto grande:** títulos 148–200px, stats 90–100px, cuerpo nunca < 22px.
- **Máximo 3 stats por card, una idea por post.**

### Selección del héroe por proyecto (criterio estratégico, un dato icónico)
Ej. ya producidos: Hualilán → "6" (años hasta producción); Lunahuasi → "2023" (año descubrimiento); Piuquenes → "801m" (intercepto); El Fierro → "2.582 g/t AgEq" (ley); Don Julio → "SOUTH32" (respaldo); Vanesa I y II → "2" (dos pórfidos); TMT → "1.300m" (profundidad); Lama → reloj congelado / impacto emocional.

### Referencias de calidad de diseño (vocabulario compartido)
Bloomberg Graphics · NYT Magazine · Koto Studio · Collins.

### Series ya producidas
- Serie concepto (5 posts): qué es el reloj / las dos mitades / las 6 etapas / el mapa / el próximo relevo.
- 10 posts individuales por proyecto.
- Serie comparación (6 posts) desde la data del Gantt.
- 6 posts de proyectos en exploración (modo intencional).
- Versión stories de la serie concepto.

**Pendiente de contenido:** seguir produciendo posts para las etapas restantes más allá de exploración.

---

## 8. PUBLICACIÓN (estado actual y meta)

### Cómo se publica hoy (manual)
GitHub Pages, gratis:
1. Repo público en GitHub.
2. Subir el archivo como `index.html`.
3. Settings → Pages → Source: Deploy from branch → `main` → `/ (root)`.
4. URL: `https://USUARIO.github.io/REPO`.
- Sitio de referencia mencionado: `https://sanjuanminero.github.io/reloj-minero/`

### Integración Google Sheets (latente, no activada)
El HTML tiene código preparado para leer `const SHEET_CSV_URL=''`. Columnas esperadas del Sheet:
`nombre, empresa, metal, hora, etapa, depto, inversion, descripcion, f1_nombre..f6_color`.
Al publicar el Sheet como CSV y pegar la URL, el sitio se actualiza solo al recargar. **Decisión pendiente:** activar esto vs. mantener datos en JSON versionado.

### Meta de automatización (lo nuevo)
- GitHub Action que en cada push valide el JS (`node --check`) y publique.
- Pipeline de generación de PNGs de Instagram (evaluar: Puppeteer/Playwright headless para rasterizar los canvas a PNG automáticamente, o un script Node con `canvas`/`node-canvas`).
- Fuente de datos única que alimente sitio + generador.

---

## 9. FUENTES Y GLOSARIO

- **Estándares:** NI 43-101, JORC. Reportes corporativos, resoluciones oficiales y prensa especializada verificados hasta el 30/08/2026.
- **RIGI:** Régimen de Incentivo a las Grandes Inversiones (Argentina).
- **DCP:** Deep Carbonates Project (Gualcamayo). **POX:** oxidación por presión.
- **FID:** Final Investment Decision. **EIA/DIA:** Evaluación / Declaración de Impacto Ambiental.
- **Toll milling:** procesamiento en planta de terceros (Hualilán → Casposo).
- **PEA/PFS/FS:** Preliminary Economic Assessment / Pre-Feasibility / Feasibility Study.

---

## 10. APRENDIZAJES TÉCNICOS (para no repetir errores)

1. **Validar siempre el JS con `node --check`** tras editar el HTML (extraer el bloque `<script>` a un `.js` temporal y chequear).
2. **No editar el HTML con manipulación de strings de Python a ciegas:** en el pasado borró el objeto `LOGOS` y dejó caracteres sin escapar dentro de strings JS. Preferir `str_replace` quirúrgico y re-validar.
3. **Fuentes en canvas:** esperar `document.fonts.ready` antes de dibujar, con fallback `setTimeout`, o las fuentes (Bebas Neue / Share Tech Mono) no renderizan en el PNG.
4. **Archivo único, sin build:** el sitio no usa bundler. Mantenerlo así salvo decisión explícita.
5. **Idioma:** todo el contenido de cara al público en **español rioplatense** (voseo).

---

## 11. ARCHIVOS DE REFERENCIA

- `index.html` — sitio principal · `kiosk.html` — modo kiosko.
- `data/proyectos.json` — **fuente única de verdad de los datos** (la consumen el sitio, el kiosko y los generadores de IG).
- `scripts/validate.js` — validación de sintaxis JS + forma del JSON (`npm run validate`).
- `INSTRUCCIONES_RELOJ_MINERO.md` — instrucciones de proyecto (lista extendida de proyectos).
- Generadores IG: `reloj-minero-ig-v2.html` (posts), `reloj-minero-ig-stories.html` (stories), `reloj-minero-ig-claros.html` (modo intencional).
- Cuenta: **@sanjuanminero**.

---

## 12. CHANGELOG v10 → v11 (agosto 2026)

Actualización de datos a partir del relevamiento de noticias de marzo–agosto 2026.

### Horas movidas
| Proyecto | v10 | v11 | Motivo |
|---|---|---|---|
| Vicuña / Josemaría | 09:30 | **10:45** | DIA actualizada (mar), RIGI PEELP US$9.737M (jun–jul), ENReGE habilita la línea de 500 kV (jul), 1,1 Mt de movimiento de suelos en Q2 |
| Gualcamayo DCP | 08:30 | **09:00** | RIGI oficializado (Res. 6/2026) y obras de infraestructura por US$15M iniciadas en ago-2026 |
| Altar | 07:30 | **07:45** | Bought deal C$40M, campaña con 6 equipos, MRE prevista Q3 2026 (PFS corrida a 2027) |
| Chita Valley | 06:30 | **06:45** | Nuevo recurso feb-2026 + programa de 10.500 m financiado por South32 |
| La Coipita | 06:00 | **06:15** | 747,5 m a 0,69% Cu, descubrimiento Yaretas Sur, Teck excedió su earn-in |
| Piuquenes | 04:30 | **04:45** | Financiamiento US$27,5M + tercer centro mineralizado (Piuquenes Norte, jul-2026) |
| Lunahuasi | 04:00 | **04:30** | Fase 4 completa (27.318 m) con leyes excepcionales + permiso de galería |
| El Fierro | 03:30 | **03:45** | Extensión del pórfido Pyros financiada por Moxico Resources |
| Hualilán | 12:15 | **12:00** | Primera colada jun-2026 **pero** fin del toll milling en ago-2026: el reloj queda detenido en las 12:00 hasta que arranque la planta propia de Ullum (2029) |

Sin cambio de hora (sólo texto): Gualcamayo 21:30, Veladero 18:45, Casposo 21:15, Los Azules 10:30, El Pachón 08:00, Taguas 05:30, Del Carmen 05:30, Don Julio 04:00, Vanesa 03:30, TMT 03:00, Rincones de Araya 03:00, Jagüelito 02:30, La Ortiga 02:00, Lama 07:00 ⏸.

### Alta nueva
- **Zorro** (Sable Resources, Iglesia, Cu/Au) — `exploracion` **02:45**. ~8.460 ha, anomalía magnética de 7 × 4 km, perforación inaugural iniciada el 5-ago-2026.

### Correcciones de ficha
- **La Coipita**: departamento Iglesia → **Calingasta**.
- **El Pachón**: se eliminó "FS presentada" — la factibilidad NO está completa; el RIGI (US$11.600M) sigue en evaluación y Glencore lo ubica tercero en su cola argentina (Alumbrera → Agua Rica → El Pachón).
- **Altar**: empresa → "Aldebaran (80%) / Sibanye-Stillwater (20%)". El earn-in de Sibanye ya se completó; la opción viva es la de Nuton (Rio Tinto) por US$250M.
- **TMT**: empresa → "Vantage Metals (ex Belararox)" (cambio de nombre y ticker ASX: VAN, jul-2026).
- **El Fierro**: empresa → "Sable Resources / Moxico Resources" (Moxico financió la campaña, no South32).
- **Piuquenes**: empresa → "Andina Copper (ex Pampa Metals)".
- **Vicuña / Josemaría**: empresa → "Vicuña Corp (Lundin Mining / BHP 50-50)".
- **Rincones de Araya**: empresa → "IPEEM (licitación 2026)" — volvió a concurso público; única oferta de Cía. Minera Aguilar San Juan, sin adjudicar al 30/08/2026.

### Otros cambios
- `meta.version` → v11, `meta.actualizado` → 2026-08. El `index.html` ahora **lee la versión y la fecha desde `meta`** (barra de estado y footer), en vez de tenerlas hardcodeadas.
- Gantt actualizado: Hualilán (pausa 2026–2029 + planta propia), Los Azules (FID mediados 2027), Vicuña (RIGI + 500 kV + construcción 2027), Casposo (reactivación hasta 2032), Veladero (RIGI US$380M).
- Predicciones reescritas para Hualilán, Gualcamayo → DCP, Veladero, Los Azules, Vicuña y Lama. **Nueva card de Altar.**

### Pendiente de verificar (no se tocó por falta de fuente concluyente)
- Departamento de **Rincones de Araya**: la licitación del IPEEM la ubica en Calingasta; el dataset dice Iglesia.
- **Adjudicación de la licitación IPEEM 2026** (9 áreas): sin resolver al 30/08/2026.
- **Concesión de agua de Los Azules**: sin acto administrativo publicado.

---

## 13. SECCIÓN COMPARACIÓN — REDISEÑO v12 (agosto 2026)

Motivo: los datos eran buenos pero el gráfico era ilegible (49 años comprimidos al 100% del ancho, tipografía de 7px, etiquetas cortadas, imposible en mobile).

### Qué cambió
- **Ancho fijo por año con scroll propio** (17px/año escritorio, 13px mobile) en vez de porcentajes. Las barras siempre tienen lugar para su etiqueta.
- **Columna de proyecto fija (`position:sticky`)** con nombre en Bebas Neue 16px, metal y el stat **"N años a producción"**.
- **Dos vistas conmutables:**
  - `CRONOLÓGICO` — eje de año calendario, línea ámbar en HOY.
  - `ALINEADO EN 1ª PRODUCCIÓN` — cada proyecto desplazado para que su primera producción caiga en x=0. Es la vista que responde "¿cuánto tarda un proyecto en producir?" de un vistazo. Un punto ámbar marca dónde está HOY en cada fila.
- **Strip de ranking** arriba: tarjetas ordenadas por años hasta producción (Hualilán 7 → Lama 35).
- **Tooltip** en hover y en tap (etapa, años, duración, y aviso si es proyección).
- Filas de 66px, barras de 30px, separación de 2px entre barras contiguas (`box-shadow` del color de fondo).
- **Proyecciones con rayado diagonal a 45°** en vez de sólo borde punteado.
- Abre con scroll automático centrado en la línea de referencia (antes arrancaba en 1990, vacío).

### Paleta del Gantt — REDUCIDA A 5 FAMILIAS + 1 ESTADO
La paleta vieja tenía **10 colores categóricos** y fallaba la validación: `#534AB7` (construcción) y `#185FA5` (factibilidad) daban ΔE 8,3 en visión normal — indistinguibles incluso sin daltonismo. Diez categorías superan lo que cualquier paleta puede separar.

| Familia | HEX | Qué agrupa |
|---|---|---|
| Exploración | `#D97E23` | exploración inicial y avanzada |
| Estudios y permisos | `#2E8FE0` | PEA, PFS, FS, EIA/DIA, RIGI |
| Construcción | `#7B35B8` | obra, incluida la planta POX del DCP |
| Producción | `#1E7A45` | producción, expansión, 2ª fase, reactivación productiva |
| Cierre / suspensión | `#C0392B` | cierre, suspensión, litigios |
| Pausa / congelado *(estado)* | `#6E7684` | C&M, congelado — siempre con etiqueta |

Las 5 familias categóricas **pasan la validación completa** (`scripts/validate_palette.js` del skill dataviz, `--pairs all`). El par producción↔cierre queda en ΔE 6,8 deutan, admisible sólo por el encoding secundario que ahora existe: etiqueta dentro de la barra, separación de 2px y tooltip.

**El detalle no se perdió:** la etiqueta de cada barra sigue diciendo "Exploración inicial" vs "Exploración avanzada". El color agrupa, el texto distingue.

### Campos nuevos en `gantt[]` de `data/proyectos.json`
- `t0` — año de la primera producción comercial (el "12:00" del proyecto).
- `t0_proyectado` — `true` si esa primera producción todavía no ocurrió.

| Proyecto | t0 | Años hasta producción |
|---|---|---|
| Hualilán | 2026 | 7 |
| Veladero | 2005 | 11 |
| Casposo | 2011 | 13 |
| Gualcamayo | 2009 | 15 |
| Vicuña / Josemaría | 2030 * | 20 |
| Los Azules | 2030 * | 22 |
| Lama (Pascua-Lama) | 2029 * | 35 |

\* proyectado.

### Bug de layout corregido de paso
`.gantt-inner` tenía `min-width:620px`, heredado del layout viejo: en mobile empujaba toda la sección y cortaba el texto de la nota y las tarjetas. El scroll ahora vive sólo en `.gx-scroll`, que es el único elemento que debe desbordar.

---

## 14. ALTAS v13 (agosto 2026) — 3 proyectos nuevos, total 27

| Proyecto | Etapa | Hora | Empresa | Depto | Metal |
|---|---|---|---|---|---|
| **Filo Sur** | exploración | 04:15 | Mogotes Metals / Rio Tinto (5%) | Iglesia | Cu/Au/Ag/Mo |
| **San Francisco de los Andes** | exploración | 03:30 | Aurora Mining (King Copper Discovery) | Calingasta | Cu/Bi/Au/Ag |
| **Nacimiento** | exploración | 03:00 | Argentina Fortescue S.A.U. | Iglesia | Cu |

### Por qué esas horas
- **Filo Sur 04:15** — entre Don Julio (04:00) y Lunahuasi (04:30). Tiene dos descubrimientos en su primera temporada completa (Cruz del Sur en mayo, Albor en junio; FS_DDH_016: 180 m @ 0,98% CuEq incl. 58 m @ 1,77%) y a Rio Tinto como socio, pero sólo 6.207 m perforados contra los 27.318 m de Lunahuasi, y ningún recurso declarado.
- **San Francisco de los Andes 03:30** — tiene más historia que Vanesa (mina de bismuto 1940-1980, ~7.600 m perforados 2019-2023, interceptos de 72,3 m @ 3,47% Cu), pero **no perfora desde 2023**: la matriz se renombró King Copper Discovery en mar-2025 y volcó el capital a Perú (Colquemayo). La hora refleja el promedio entre un activo bueno y un dueño ausente.
- **Nacimiento 03:00** — exploración inicial con perforación en curso pero **cero resultados publicados**. Empatado con TMT, que tampoco reporta nada.

### Hallazgos que corrigen el dataset
- **Rincones de Araya pasa a Calingasta** (era Iglesia). Confirmado por IPEEM y Diario de Cuyo. Cierra el pendiente que quedaba de v11.
- **Fortescue se está achicando en San Juan**, no ampliando: pasó de ~5-6 áreas a 2 declaradas (Nacimiento y Susana). Soltó Rincones de Araya y Calderón-Calderoncito, que volvieron a licitación del IPEEM, y no se presentó a ese concurso. En paralelo compró Cañariaco (Perú) por US$2.160M, así que no es una salida del cobre ni de Argentina.
- **Vanesa I y II queda en duda**: el IPEEM sigue listando a Argentina Fortescue como tenedora, pero el área ya no figura en el sitio de la empresa. Se dejó en el dataset con la ambigüedad explicitada en la descripción. Nombre societario corregido a **Argentina Fortescue S.A.U.** (no "Fortescue Argentina").
- **Rio Tinto entró al distrito Vicuña** por la puerta de Filo Sur: US$15M cerrados el 27/08/2026, alianza técnica, exclusividad 15 meses y derecho de top-up hasta 9,99%. Sumado a su opción de US$250M sobre Altar vía Nuton, Rio Tinto ya tiene dos apuestas en San Juan.
- **Bismuto**: San Francisco de los Andes es el único proyecto de Bi del reloj. EE.UU. lo incluyó en su lista de minerales críticos (nov-2025) y el precio saltó de ~US$6 a ~US$35/lb tras las restricciones chinas de feb-2025. Ojo: es un rasgo geológico e histórico del yacimiento, **no una tesis de inversión declarada por el titular** — la empresa siempre lo comunicó como Cu-Au-Ag.

### Pendientes que siguen abiertos
- Departamento oficial de **Filo Sur**: se cargó Iglesia por contigüidad con Filo del Sol y porque Mogotes ofertó por Bordo Atravesado (Iglesia), pero no hay fuente que lo diga de forma explícita.
- **Adjudicación de la licitación IPEEM 2026**: sin resolver al 30/08/2026.
- **Susana** (Fortescue, Calingasta, +4.600 msnm) es un candidato a alta futura: está confirmado por fuente primaria pero sin datos de campaña.

---

## 15. COMPARADOR REGIONAL — v14 (septiembre 2026)

La pestaña COMPARACIÓN dejó de ser un Gantt de San Juan y pasó a ser un **comparador regional de tiempos de desarrollo**: cuánto tarda un yacimiento en convertirse en mina, en Argentina, Chile y Perú.

**Sólo cobre y oro. El litio queda explícitamente fuera** (decisión del usuario).

### Campos nuevos en `gantt[]`
| Campo | Valores | Para qué |
|---|---|---|
| `pais` | `AR` · `CL` · `PE` | filtro de país |
| `region` | provincia o región | etiqueta de fila |
| `mineral` | `Cu` · `Au` | filtro de mineral (uno solo, el dominante) |
| `estado` | `produccion` · `construccion` · `desarrollo` · `frenado` · `cerrada` · `reactivacion` | color del borde de fila |
| `nota` | texto | caveat que aparece en el tooltip |
| `t0` | año o **`null`** | `null` = nunca produjo |

**`t0: null` es un estado de primera clase**, no un dato faltante: son los proyectos que nunca produjeron (MARA, Taca Taca, Norte Abierto, Pascua Chile, Conga, La Granja). Se muestran con "N AÑOS SIN PRODUCIR" y quedan **fuera de la vista alineada**, con una nota al pie que lo explica.

### Interfaz
- **Filtros por chips:** país (multi-selección, arranca en Argentina) y mineral (Todos / Cobre / Oro). Nunca se pueden apagar los tres países a la vez.
- **Cinco tarjetas de síntesis** calculadas sobre el conjunto filtrado: mediana cobre, mediana oro, el más rápido, el más lento y cuántos nunca produjeron.
- Las filas se **ordenan por años a producción**, de ciclo más corto a más largo. Los `t0: null` van al final.
- **Panel de jurisdicciones** al pie: una tarjeta por país filtrado con la mediana calculada del propio dataset más dominio del recurso, permiso ambiental, plazo legal vs. real, consulta indígena, restricciones, incentivos y puesto en el ranking Fraser 2025.
- El eje ahora usa pasos de 10 años (20 si el rango supera 120 años), porque la serie va de 1879 a 2064.

### EL HALLAZGO QUE ORDENA LA SECCIÓN
| Filtro | Mediana Cu | Mediana Au |
|---|---|---|
| **Argentina** | **42 años** | **14 años** |
| Los tres países | 31 años | 13 años |

**El cobre tarda tres veces más que el oro en Argentina.** Confirma la intuición del usuario: Vicuña (20) y Los Azules (22) no son lentos por gestión, es lo que tarda un pórfido de cobre. Veladero (11), Casposo (13) y Gualcamayo (15) son oro y por eso fueron más rápidos.

Medianas por país (todos los minerales): **Argentina 19 · Chile 26 · Perú 31**. Ojo al leerlo: la mediana argentina es baja porque su muestra está cargada de oro; filtrando sólo cobre, Argentina (42) queda **peor** que Chile (30) y Perú (41).

### Casos ancla del comparador
- **El Pachón — 70 años** (1964 → 2034 proy.). Descubierto por St. Joe Minerals, con su primer estudio de factibilidad terminado en **1977**. Es el caso que el usuario pidió destacar. Los Pelambres, a 5 km del otro lado de la frontera, produce desde 1999.
- **Toromocho (Perú) — 85 años**, el más largo que sí llegó a producir. Congelado 22 años tras el estudio estatal de 1980.
- **Quellaveco (Perú) — 84 años**, destrabado por la Mesa de Diálogo de 2011-2012 tras once años detenido **con el EIA ya aprobado**.
- **Lagunas Norte (Perú) — 4 años**, el ciclo más corto.
- **El Teniente — 2 años** de ciclo moderno: la explotación artesanal desde 1819 hace que no tenga período comparable. Está anotado en su `nota`.
- **Bajo de la Alumbrera — 61 años**, y no está cerrada: Glencore reinicia producción en 2027 para después alimentar a MARA.
- **Conga (Perú)** y **Pascua (Chile)**: permiso obtenido y proyecto muerto igual. Son el argumento de que la aprobación ambiental no es el final del camino.

### Correcciones que trajo la investigación
- **Cerro Moro es de Pan American Silver** desde 2023, no de AngloGold. AngloGold opera Cerro Vanguardia.
- **Bajo de la Alumbrera no está cerrada**: reinicia en 2027.
- El descubrimiento de Alumbrera es **1936-41** (distrito Agua de Dionisio, Abel Peirano); el pórfido se definió como económico recién en 1992-93. Las dos fechas que circulan son correctas según qué se cuente.

### Años que se dejaron fuera por no ser verificables
No se inventó ninguna fecha de construcción ni de producción. Quedaron sin proyectar: **MARA** y **Taca Taca** (Glencore y First Quantum no publicaron cronograma), **La Granja** (sin estudio de factibilidad tras 57 años) y **Norte Abierto**. Sus barras terminan en 2026, en la etapa donde realmente están.

Cuando un yacimiento tenía explotación artesanal o colonial previa, la barra arranca en el **ciclo moderno verificable** y el dato histórico va en la `nota` — así el ranking de "años a producción" compara cosas comparables. Aplica a El Teniente, Chuquicamata, Los Pelambres, Antamina, Cerro Verde y Quebrada Blanca.

---

## 16. CHANGELOG v14 → v15 (diciembre 2026)

Disparador: el 2 de diciembre de 2026 los directorios de Lundin Mining y BHP aprobaron la decisión final de inversión (FID) de la Etapa 1 de Vicuña.

### Hora movida
| Proyecto | v14 | v15 | Motivo |
|---|---|---|---|
| Vicuña / Josemaría | 10:45 | **11:15** | FID Etapa 1 por US$8.700M (100%, dólares de enero de 2027; +22% sobre los US$7.100M de febrero). Obra a gran escala desde el 1T 2027, hormigón del molino en el 2S 2027, primera producción 2S 2030. |

Criterio: la FID es el último hito "de escritorio" y vale dos cuartos de hora. Quedan reservados **11:30** para la obra a pleno y **11:45** para la puesta en marcha. Vicuña sigue en `preproduccion`.

Salvedad cargada en la ficha (precisada el 11/12/2026): Josemaría tuvo factibilidad con reservas (nov-2020) y EIA aprobado (abr-2022), pero ese estudio fue reemplazado por el informe integrado de Vicuña y sus reservas se desclasificaron el 15/04/2025; Lundin aclara que la FID no se basa en una factibilidad con reservas vigentes y las etapas 2 y 3 (Filo del Sol) requieren aprobación aparte; su prefactibilidad está prevista para 2027.

### Sólo texto (sin cambio de hora)
- **Los Azules**: financiamiento total requerido por encima de US$4.000M y primera producción que podría pasar de 2030 a 2031 (nov-2026).
- **Gualcamayo DCP**: mayor ley de oro de la historia de la mina, 1,80 m a 1.510 g/t Au (cuerpo Santiago, nov-2026).
- **Hualilán**: hasta US$30,3M de financiamiento para la primera fase con planta propia (sep-2026).
- **El Pachón**: Glencore obtuvo el RIGI de Agua Rica/MARA (oct-2026); el de El Pachón sigue en evaluación.
- **Altar**: cierre de campaña con 1.728,9 m a 0,45% CuEq (oct-2026); RIGI apuntado a 2027.

### Otros cambios
- `meta.version` → v15, `meta.actualizado` → 2026-12. Vicuña actualizada también en `gantt[]` (etiquetas) y `predicciones[]` (resumen e hitos).
- **Los otros 21 proyectos NO se revisaron**: sus datos siguen al 30/08/2026. `meta.fuente` lo dice explícitamente.

### Correcciones de texto del 11/12/2026 (sin cambio de hora ni de versión)
- **Vicuña / Josemaría**: la ficha ahora distingue la factibilidad de Josemaría de 2020 (reemplazada, reservas desclasificadas en abr-2025) de la falta de una factibilidad con reservas vigentes detrás de la FID.
- **Los Azules** (predicciones): se reemplazó "el proyecto de cobre más avanzado de Argentina en permisos" por "el único proyecto de cobre de San Juan con factibilidad con reservas vigentes, DIA y RIGI aprobados", y se aclaró que FID mediados de 2027 y producción 2030 son objetivos de la compañía (posible corrimiento a 2031).
