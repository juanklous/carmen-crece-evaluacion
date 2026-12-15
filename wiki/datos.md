# Datos

> Última revisión: 2026-12-15

No aplica (base de datos): no hay servidor. Todo vive en el `localStorage` del navegador de cada persona.

## Claves de `localStorage`
| Clave | Contenido |
|---|---|
| `cc_admin_v1` | Estado de la organización (`A`) |
| `cc_juez_v1` | Estado del jurado (`J`) |
| `cc_role_v1` | Rol elegido en este navegador (`admin` o `jurado`) |

Si el navegador no deja guardar, la página avisa que se pierde todo al cerrar (`persistOk`).

## Estado de la organización (`newAdmin`)
- `cfg`: nombre del concurso, lista de jurados, `pesoModelado` (60), `pesoOral` (40), `alertaPct` (20), `decimales` (2), `clave` de reapertura.
- `proposals[]`: código `CC-001`, `CC-002`…, nombre, emprendedor/equipo, rubro, estado («idea de negocio» / «emprendimiento en funcionamiento»), colegio o comunidad, monto solicitado (Gs.), documentos presentados (Canvas y propuesta de uso del capital), resumen.
- `modelado{código}`: puntajes de la rúbrica `MOD` + notas.
- `evals{jurado}{código}`: notas importadas de cada jurado.
- `cerrado`, `acta` (lugar, fecha, hora, observaciones, desempates).

## Estado del jurado
`{ pkg, me, evals, drafts }`: el paquete recibido, el índice del jurado elegido y sus evaluaciones (borradores y confirmadas).

## Rúbricas
- **Modelado de negocio (`MOD`, 100 pts):** problema, propuesta de valor, viabilidad económica, viabilidad técnica/operativa, cliente objetivo, ingresos, impacto local, claridad de la ficha. Lo carga la organización; los jurados no lo ven.
- **Exposición oral (`ORAL`, 100 pts):** solidez del modelo, viabilidad técnica y comercial, uso del capital semilla, impacto local y crecimiento, compromiso del equipo, claridad del pitch.

## Cálculo (`consolidate`, `ranking`)
- Oral = promedio de los totales de los jurados que **confirmaron**; solo se ve cuando confirmaron **todos**.
- Final = modelado × `pesoModelado`% + oral × `pesoOral`%, redondeado a `decimales`. Los pesos tienen que sumar 100.
- Alerta si la diferencia entre jurados supera `alertaPct` (total o por criterio).
- Desempate: promedios de los criterios orales `o2`, `o3`, `o4`; si persiste, empate (se resuelve en el acta).
- Si una ficha cambia después de enviada, las notas quedan marcadas como desactualizadas (hash `propVer`).

## Formatos de intercambio
| Tipo | Quién lo genera | Contenido |
|---|---|---|
| `cc-paquete` (v1) | Organización (`buildPackage`) | Id del concurso, nombre, jurados, hash de la clave, fichas **sin** puntaje de modelado |
| `cc-evaluacion` (v1) | Jurado (`evalPayload`) | Id del paquete, índice del jurado, solo evaluaciones confirmadas |
| Respaldo | Organización | Estado completo `A` en JSON |

Codificación de código/enlace: JSON → `deflate-raw` → base64url con prefijo `D.` (o `R.` sin comprimir). Enlace: `…/index.html#p=<código>`.

> ⚠️ Los paquetes, evaluaciones y respaldos contienen datos de los emprendimientos y notas: no los subas al repo (es público).
