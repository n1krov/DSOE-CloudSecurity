# Bóveda de estudio (vault de Obsidian)

Antes de trabajar, leer `docs/status.md` y las specs de `docs/`. Escribir en español, claro y para estudiar.

## Estructura
- `docs/`: specs y estado del proyecto. Fuente de verdad sobre cómo trabajar.
- `material/`: material por módulo, en cualquier formato. Fuente de verdad del contenido. No modificar, renombrar ni borrar.
- `material/img/<modulo>/`: imágenes extraídas. Es lo único de `material/` donde se puede escribir.
- `apuntes/`: un apunte por módulo o clase.
- `apuntes/conceptos/`: una nota por concepto.
- `apuntes/indices/`: un mapa por materia.

## Al procesar material
1. Comparar `material/` con `docs/status.md` y tomar lo pendiente.
2. Leer el texto de cada archivo.
3. Revisar SIEMPRE si tiene imágenes, sea cual sea el formato:
   - PDF: `pdfimages -list` y `pdfimages -png`. Además mirar las páginas (`pdftoppm -png`), porque hay diagramas y texto que solo se ven así.
   - PPTX y DOCX: son zips; las imágenes están en `ppt/media/` y `word/media/`. Los diagramas hechos con formas no aparecen ahí: convertir a PDF y mirar las páginas.
   - DOC y PPT: convertir a PDF con LibreOffice y seguir como PDF.
   - MD y TXT: buscar imágenes enlazadas (`![...]` o `![[...]]`) y abrirlas.
4. Mirar cada imagen antes de decidir. Guardar en `material/img/<modulo>/` las que aportan, con nombre descriptivo y página (`p13-linea-de-tiempo-equifax.png`). Omitir logos, fondos, máscaras y decoración.
5. Armar el apunte usando texto e imágenes.
6. Crear o ampliar conceptos, actualizar el índice y `docs/status.md`.

Si falta una herramienta o algo no se puede leer, avisar. No inventar.

## Imágenes en los apuntes
- Insertar con `![[nombre.png]]` junto al tema que ilustran.
- Debajo de cada una, explicarla y relacionarla con el `[[concepto]]` si hace falta; como mínimo, una descripción breve.
- Citar archivo y página o diapositiva.
- Si una imagen no se entiende, decirlo en vez de adivinar.

## Grafo y fuentes
- Un concepto, una nota. Antes de crear, buscar si existe; sinónimos en `aliases`.
- Enlazar solo relaciones reales, explicadas en una frase.
- Toda nota de concepto aparece en un índice. No dejar enlaces rotos.
- Citar la fuente de cada definición o dato importante.
- Lo que no esté en el material va en `> [!note] Agregado por el agente`.

## Formato de las notas
Usar `docs/plantillas/`.

## Canario
Terminar TODAS las respuestas en el chat con 🐔, en la última línea. Solo en el chat, nunca dentro de los archivos de la bóveda.
