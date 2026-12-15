# Carmen Crece – Evaluación Capital Semilla

Página autónoma (`index.html`), sin servidor ni base, publicada con GitHub Pages desde `main`. Todo el conocimiento del proyecto está en la LLM Wiki (`wiki/index.md`).

> Repo **público** y Pages publica la raíz: no subas paquetes, evaluaciones, respaldos ni datos de emprendedores.

## Memoria del proyecto: LLM Wiki (`wiki/`)
- Al empezar una sesión, leé `wiki/index.md` y las páginas del tema que vas a tocar.
- Todo cambio que altere lo que describe una página (esquema, permisos, correos, variables, integraciones, deploy) actualiza esa página **en el mismo commit**, con su «Última revisión».
- Cada cambio relevante suma una línea en `wiki/log.md` (AAAA-MM-DD — qué — por qué). Las decisiones de arquitectura van ahí o en `decisiones.md`.
- Nada de secretos en la wiki: solo nombres de variables.
- Si encontrás que la wiki contradice el código, corregila (y avisá si no sabés cuál de los dos está bien).
