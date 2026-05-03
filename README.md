# ITBA PM GenAI — Design System

Plantilla institucional y tokens de diseño para slides del curso "IA Generativa para Productos" del ITBA (Escuela de Innovación).

## Contenido

- **`tokens.md`** — sistema de diseño en texto: paleta, tipografía, layouts, reglas. Este es el archivo que un agente de IA consume directamente para generar slides nuevas.
- **`templates/itba-template.pptx`** — plantilla maestra editable.
- **`thumbnails/`** — capturas visuales de cada layout para referencia rápida.
- **`examples/`** — slides finales de cada clase del curso. Se va llenando con cada iteración.

## Cómo usarlo

### Para generar slides nuevas con un agente IA

1. Pasale al agente el contenido completo de `tokens.md`.
2. Adjuntá `templates/itba-template.pptx` para que pueda heredar masters de PowerPoint.
3. Indicale qué layout aplicar a cada slide del deck nuevo (ver lista de layouts en `tokens.md`).

### Para iterar manualmente sobre la plantilla

Abrí `templates/itba-template.pptx`, duplicá el layout que necesites y editá sobre esa copia. La plantilla original se preserva intacta.

## Mantenimiento

Cada vez que se ajuste la plantilla institucional, actualizar tanto el `.pptx` como el `tokens.md` para que reflejen los mismos cambios. Si los dos archivos se desincronizan, los outputs generados por agentes van a salir mezclados.

## Uso académico

Plantilla provista por el ITBA para el curso de posgrado "IA Generativa para Productos". El uso de los assets visuales (logo institucional, blobs iridiscentes) está restringido al contexto académico del curso. Para uso comercial o externo, consultar con la institución.

## Owner

Marina Pérez Ramirez · maperezramirez@itba.edu.ar
