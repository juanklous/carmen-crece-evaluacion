# Carmen Crece – Evaluación Capital Semilla · LLM Wiki

> Última revisión: 2026-12-15

Memoria persistente del proyecto. Es una **página autónoma (un solo `index.html`)** para evaluar los emprendimientos del concurso **Capital Semilla** de Carmen Crece (Carmen del Paraná). Sin servidor ni base de datos: los datos viven en el `localStorage` de cada navegador y viajan entre la organización y los jurados como **archivo JSON, código o enlace**. Publicada con GitHub Pages.

Antes de tocar algo, leé esta página y la del tema. Las reglas de mantenimiento están en [`CLAUDE.md`](../CLAUDE.md).

> ⚠️ Este repo es **público** y GitHub Pages publica la raíz de `main`: todo lo que escribas en `wiki/` también queda visible en el sitio. Nunca pongas datos de emprendedores, notas ni datos internos.

## Páginas

| Página | Resumen |
|---|---|
| [vision.md](vision.md) | Qué es, para quién, estado (v1, referencia de la plataforma Carmen Crece) y URL |
| [stack.md](stack.md) | HTML + CSS + JS sin dependencias; estructura interna de `index.html` |
| [datos.md](datos.md) | Sin base: modelo de datos en `localStorage`, rúbricas, cálculo y formatos de intercambio |
| [auth.md](auth.md) | Sin login: rol elegido en el navegador; clave de reapertura opcional |
| [correos.md](correos.md) | No aplica |
| [archivos.md](archivos.md) | Solo descargas e importaciones locales (paquete, evaluaciones, respaldo, acta .docx, resultados .xlsx) |
| [integraciones.md](integraciones.md) | No aplica: ninguna llamada externa |
| [segundo-plano.md](segundo-plano.md) | No aplica |
| [entornos.md](entornos.md) | GitHub Pages (producción) y archivo local; sin variables |
| [deploy.md](deploy.md) | Push a `main` → GitHub Pages; sin CI ni tests |
| [decisiones.md](decisiones.md) | Decisiones de diseño (sin servidor, intercambio por código, ponderaciones) |
| [log.md](log.md) | Bitácora |
