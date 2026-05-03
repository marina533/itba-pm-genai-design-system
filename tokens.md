# Design Tokens — ITBA PM GenAI

Tokens visuales y reglas de diseño extraídos de la plantilla institucional ITBA Escuela de Innovación 2025. Usar este archivo como referencia para generar slides nuevas que respeten el sistema visual del curso.

---

## Paleta de colores

### Principales
- **Charcoal:** `#3F3F3F` — color de texto principal en fondo claro y de elementos secundarios.
- **Gris medio:** `#7F7F7F` — texto secundario, captions, separadores.
- **Negro:** `#000000` — texto principal cuando hace falta máximo contraste.
- **Blanco:** `#FFFFFF` — fondo de slides claras, texto sobre fondo oscuro.

### Variantes de fondo
- **Fondo claro:** blanco roto o gris muy claro (~`#F5F5F5`).
- **Fondo oscuro:** charcoal o gradiente oscuro de charcoal a negro.

### Acento visual
La plantilla usa **blobs iridiscentes 3D** como elemento decorativo en esquinas. Combinan rosa, violeta, teal y cyan en superficie metálica/holográfica. No son colores planos; son render de objetos 3D. Para reusar: copiar los blobs originales del template, no recrear con CSS o gradiente plano.

---

## Tipografía

### Familia
- **Headlines:** `Chivo` (sans-serif geométrica, condensada, con presencia fuerte en mayúsculas).
- **Cuerpo:** `Ropa Sans` (sans-serif humanista, alta legibilidad para párrafos).
- **Fallback:** `Arial`, `Verdana` (si el sistema no tiene Chivo o Ropa Sans).

### Tamaños sugeridos
| Elemento | Tamaño | Peso |
|---|---|---|
| Slide title | 36-44pt | Bold, mayúsculas |
| Subtítulo | 20-24pt | Regular o medium |
| Cuerpo | 14-16pt | Regular |
| Captions / footer | 10-12pt | Light o regular |

### Reglas de uso
- Títulos suelen ir en MAYÚSCULAS o en versales.
- Subtítulos en sentence case.
- El "/" se usa como separador después del nombre del programa o como acento al final de slides de cierre (ej: `GRACIAS /`).
- El "_" se usa como acento debajo de subtítulos o como prefijo de bullets (ej: `_ Excelencia y calidad`).

---

## Layouts disponibles

Numerados según orden en la plantilla original. Cada layout tiene su uso específico.

### 1. Portada (slides 1 y 2)
- **Estructura:** Logo iTBA centrado, "Escuela de INNOVACIÓN", "EVOLUCIÓN CONTINUA", URL del campus al pie.
- **Variantes:** light y dark.
- **Cuándo usar:** primera slide del deck.

### 2. Section divider (slides 3 y 4)
- **Estructura:** Título grande tipo "NUEVOS LANZAMIENTOS DE PROGRAMAS 2024" centrado a la izquierda, logo arriba a la derecha, blobs iridiscentes de fondo.
- **Variantes:** light y dark.
- **Cuándo usar:** separar bloques temáticos largos dentro del deck.

### 3. Concept slide con texto top-right (slides 5, 6, 7)
- **Estructura:** Texto principal arriba a la derecha (4-6 líneas), blobs iridiscentes a la izquierda como elemento dominante.
- **Variantes:** light, dark, dark con label de programa.
- **Cuándo usar:** frases clave, citas, conceptos sin mucho cuerpo de texto.

### 4. Title + subtitle + body (slides 8 a 12)
- **Estructura:** Título grande arriba en mayúsculas, subtítulo en case mixto debajo, párrafo de cuerpo en la mitad inferior, blob iridiscente al costado.
- **Variantes:** múltiples según la posición del logo y el blob.
- **Cuándo usar:** contenido denso, slides expositivos con párrafo principal.

### 5. Two-column con bullets (slide 13)
- **Estructura:** Columna izquierda con título grande + subtítulo. Columna derecha con lista de bullets prefijados con "_".
- **Cuándo usar:** características, atributos, lista de ítems comparables.

### 6. Two-column /OBJETIVOS /TEMAS (slide 14)
- **Estructura:** Dos columnas con headers "/OBJETIVOS" y "/TEMAS". Lista de items con prefijo ".".
- **Cuándo usar:** clase teórica donde se separan objetivos de la sesión y temas a tratar.

### 7. Gracias closing simple (slide 15)
- **Estructura:** "GRACIAS" gigante con "/" debajo, blob iridiscente al costado.
- **Cuándo usar:** cierre simple sin contacto.

### 8. Gracias con contacto (slide 16)
- **Estructura:** "GRACIAS /" gigante a la derecha, bloque de contacto a la izquierda con teléfonos, email, web, redes sociales.
- **Cuándo usar:** cierre con call to action de contacto institucional.

---

## Reglas de composición

- **Margen mínimo:** 0.5" desde el borde de la slide.
- **Espaciado entre bloques:** 0.3" a 0.5".
- **Borde de la slide:** un thin outline gris muy claro alrededor de cada slide. Es parte del diseño, mantenerlo.
- **Logo iTBA:** arriba a la derecha cuando aparece, con la línea "Escuela de INNOVACIÓN" y "EVOLUCIÓN CONTINUA".
- **Footer institucional:** "innovacion.itba.edu.ar" centrado al pie en slides de portada y cierre.

---

## Antipatterns a evitar

- No agregar líneas de subrayado debajo de los títulos. La plantilla usa whitespace y el "/" como acento.
- No reemplazar los blobs iridiscentes por gradientes planos o emojis.
- No mezclar versiones light y dark dentro del deck sin razón. Si se mezcla, alternar coherentemente (ej: dark para portada y cierre, light para contenido).
- No saturar las slides con texto. La plantilla está diseñada para respiración visual.
- No reemplazar Chivo por fuentes con serif o cursivas. El sistema es 100% sans-serif geométrico.

---

## Para usar con un agente IA

Cuando le pases este sistema a un agente que va a generar slides, incluí en el contexto:

1. Este `tokens.md` completo.
2. El `templates/itba-template.pptx` original (para herencia de master slides en PowerPoint).
3. Los thumbnails en `/thumbnails/` para referencia visual rápida.
4. La instrucción clara de qué layout aplicar a cada slide del deck nuevo (ej: "Slide 1 con layout 1 light, slides 2-5 con layout 4, slide 6 con layout 5, slide final con layout 8").

Si el agente genera una slide que rompe alguna regla de este doc, pedirle que itere antes de aceptar el output.
