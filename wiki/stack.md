# Stack

> Última revisión: 2026-12-15

## Qué hay
- **Un solo archivo:** `index.html` (~930 líneas) con CSS en `<style>` y JavaScript plano en `<script>`. Sin frameworks, sin dependencias, sin build, sin `package.json`.
- APIs del navegador que usa: `localStorage`, `CompressionStream` / `DecompressionStream` (`deflate-raw`), `navigator.clipboard`, `Blob` + `URL.createObjectURL` para descargas, `window.print()` para PDF.
- Tema claro/oscuro con variables CSS y `prefers-color-scheme`.
- Genera **.docx y .xlsx a mano** (XML de Office empaquetado en un ZIP armado en JS), sin librerías.

## Estructura de `index.html`
| Bloque | Qué hace |
|---|---|
| `MOD` | Rúbrica del modelado de negocio (8 criterios, 100 puntos) |
| `ORAL` | Rúbrica de la exposición oral (6 criterios, 100 puntos, con niveles Insuficiente / Básico / Satisfactorio / Sobresaliente) |
| Utilidades | Formato `es-PY`, redondeo, hash `h53`, `lsGet`/`lsSet`, `encodePayload`/`decodePayload`, `downloadBlob`, `copyText` |
| Estado | `A` (organización), `J` (jurado), `role`, `UI` |
| Cálculo | `consolidate`, `ranking`, `allComplete` |
| `boot` | Lee `localStorage` y, si la URL trae `#p=…`, carga el paquete como jurado |
| Vistas organización | `adminView` con pestañas 1 Concurso · 2 Emprendimientos · 3 Jurados · 4 Resultados · 5 Acta |
| Vistas jurado | Recibir paquete, elegir nombre, evaluar, entregar |
| Exportaciones | `actaModel` → HTML imprimible y `buildDocx`; `excelSheets` → `buildXlsx` |
| Eventos | Un solo manejador por `data-act` (switch de acciones) |

## Cómo «viaja» la información
No hay requests. La organización arma un **paquete** (`cc-paquete`) y lo pasa como archivo, código o enlace; cada jurado devuelve su **evaluación** (`cc-evaluacion`) como archivo o código. Detalle en [datos.md](datos.md).
