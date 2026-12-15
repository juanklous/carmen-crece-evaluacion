# Acceso (auth)

> Última revisión: 2026-12-15

No hay login ni usuarios. Cada navegador elige su **rol** en la portada («Organización» o «Soy jurado») y queda guardado en `cc_role_v1`; el botón «Cambiar» lo borra. Un enlace con `#p=` pone el rol `jurado` automáticamente.

## Matriz
| Acción | Organización | Jurado |
|---|---|---|
| Configurar concurso, cargar emprendimientos y modelado | ✅ | ❌ |
| Ver el puntaje del modelado | ✅ | ❌ (no viaja en el paquete) |
| Evaluar la exposición oral | ❌ | ✅ (solo sus notas) |
| Ver notas de otros jurados | ✅ cuando todos confirmaron esa propuesta | ❌ |
| Corregir una nota confirmada | — | Solo con la **clave de reapertura** |
| Cerrar evaluaciones, ranking, acta | ✅ | ❌ |

## Dónde se aplica
Todo en el navegador (`index.html`). La clave de reapertura viaja en el paquete como hash `h53` (no criptográfico) y se compara en el cliente.

> ⚠️ Por confirmar: es un control de buena fe, no de seguridad. Cualquiera puede elegir «Organización» en su navegador (pero solo ve sus propios datos locales) y la clave de reapertura se podría saltar editando `localStorage`. ¿Alcanza para el uso que tuvo?
