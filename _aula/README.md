---
tipo: readme
estado: borrador
---
# _aula/ — la plataforma de cursos de los pubs

`_aula` (en el hub `web`) es el código de la plataforma educativa: convierte cada pub (los blogs de `web/_pubs`) en un aula con
catálogo, cursos, lecciones, materiales, autoevaluaciones, vídeos y simuladores que corren en el navegador, y en un aula con cuenta
(inscripción, tareas, entregas, notas, exámenes calificados) servida por la API de `api/`. No guarda contenido: lo lee de sus fuentes (`docencia` para el currículo,
cada pub para el texto de las lecciones y los artículos, `simuladores` para los modelos, `divulgacion` para los vídeos). La arquitectura y las
decisiones están en `web/docs/plataforma-educativa.md`.

![La portada del aula de un pub: el curso que se está leyendo, con su sección y su progreso, y las cifras del currículo](docs/img/inicio-methodica-claro.webp)

![Una lección con el temario del curso a la izquierda, el índice de la página a la derecha y el código con su botón de copiar](docs/img/leccion-codigo-tabla-claro.webp)

![La paleta de búsqueda (Ctrl+K): cursos y lecciones filtrados mientras se escribe, con su tema y su número](docs/img/paleta-busqueda-claro.webp)

![Un simulador dentro de la lección, a 375 px: el modelo IS-LM se recalcula en el navegador con el mismo código Python del laboratorio](docs/img/laboratorio-islm-375-claro.webp)

Todas las capturas de la plataforma, en [docs/capturas.md](docs/capturas.md).

## Uso

```bash
cd web/_aula                               # desde ~/Documents
npm install                                # una vez; versiones exactas en package.json (Astro 7.4.14; pide Node 22.23.4 o más)
PUB=methodica npm run build                # → dist/methodica/        (unos 4 s)
PUB=numerus-scriptum npm run build         # → dist/numerus-scriptum/ (unos 7 s)
node scripts/enlaces.mjs dist/methodica    # enlaces internos rotos (sale 1 si hay alguno)
node scripts/rutas.mjs methodica           # prueba de rutas: cada URL del sitio Quarto vive o redirige (sale 1 si alguna se pierde)
scripts/publicar.sh methodica [--aplicar]  # cambio del pub a la vitrina: construye, prueba, copia a _vitrina/ y apunta netlify.toml (--volver deshace)
npm run vista:methodica                    # sirve dist/methodica en http://127.0.0.1:4331 (npx astro preview stop lo detiene)
npm run vista:numerus-scriptum             # ídem en el puerto 4332
npm run vista:aequilibria                  # ídem en el 4333 (IS-LM en /laboratorio/m10/); vista:epsilon-y-beta en el 4334 (TCL en /laboratorio/e67/)
npm run prueba                             # pruebas de los vídeos (src/lib/videos.mjs) y de la autoevaluación y el repaso espaciado (quiz.mjs, espaciado.mjs, alineamiento.mjs; con el exportador de docencia)
PUB=methodica npm run dev                  # desarrollo con recarga; incluye /demo/autoevaluacion/
AULA_DEMO=1 PUB=methodica npm run build    # build con las páginas de demostración (autoevaluación y vídeos, /demo/…)
node scripts/tokens.mjs                    # simula la regeneración de la paleta desde el hub (--aplicar escribe)
python3 scripts/marca.py                   # simula los trazos del colofón y de la imagen Open Graph (--aplicar escribe)
AULA_API_URL=http://127.0.0.1:8040 PUB=methodica npm run build   # añade «Mi aula» (/aula/) contra la API local
```

La API del aula (cuentas, clases, tareas, exámenes, progreso) se levanta con `api/iniciar.sh` y se detiene con
`api/detener.sh`; su uso, pruebas y respaldo están en `api/README.md`. Sin `AULA_API_URL` el build no genera «Mi aula»
ni su enlace y el sitio sale como siempre.

`PUB` es la carpeta del pub en `web/_pubs/pubs.yml`; sin él, el build falla con la lista de válidos. Cada build
deja `dist/<pub>/_redirects` (las URL viejas del pub) y un informe de los datos de origen en
`.cache/informe-<pub>.json`. Construye un pub a la vez: cada build ocupa unos 600 MB de memoria.

## Estructura

| carpeta | qué contiene |
|---|---|
| `astro.config.mjs` | un proyecto, un pub por build (`PUB`), salida en `dist/<pub>/` |
| `config/vitrina.yml` | lo que ninguna fuente dice aún: acento, monograma y nombre visible de cada pub (provisional) |
| `src/lib/` | lectura de las fuentes (`rutas.mjs`, `fuentes.mjs`), extracción del HTML de Quarto (`contenido.mjs`), el modelo del pub (`modelo.mjs`) y lo que la página de un curso muestra del estándar §10 de docencia: resultados, evaluación con su uso de IA, rúbricas y bancos de recuperación sin claves (`alineamiento.mjs`, decisiones §1.23) |
| `src/pages/` | inicio, `cursos/` (catálogo, curso, lección), `blog/`, `ediciones/`, 404 y la demo interna de autoevaluación |
| `src/layouts/` | `base.astro` (esqueleto) y `lector.astro` (lector de lecciones y artículos) |
| `src/components/` | colofón (`marca.astro`), íconos Lucide, búsqueda ⌘K, banda de cifras, tarjetas de curso, entrada y edición, retícula del temario, lección en curso, autoevaluación, laboratorio, vídeos, cabecera y pie |
| `src/rutas/laboratorio-*.astro` | `/laboratorio/` y `/laboratorio/<id>/`: el modelo de simuladores en el navegador (decisiones §1.20) |
| `src/lib/grafico-lab.mjs`, `src/scripts/laboratorio*.js` | el gráfico SVG del laboratorio (build y navegador) y el trabajador con Pyodide |
| `src/lib/videos.mjs` | los vídeos de divulgacion por tema (decisiones §1.21) |
| `src/lib/quiz.mjs`, `src/scripts/pregunta.js`, `src/components/pregunta-cerrada.astro` | una pregunta del `quiz:` y su corrección con retroalimentación por distractor, compartida por la autoevaluación y el repaso (decisiones §1.24) |
| `src/rutas/curso-repasar.astro`, `src/lib/espaciado.mjs` | `/cursos/<curso>/repasar/`: repaso espaciado de las preguntas cerradas del banco, desde el exportador de docencia, con el calendario en `localStorage` (decisiones §1.25) |
| `src/lib/marca.mjs`, `imagenes.mjs`, `iconos.mjs` | el colofón en la página y en archivos (favicon, PNG, Open Graph), la miniatura de cada tarjeta y los íconos (decisiones §1.16–§1.18) |
| `src/styles/` | `paleta.generado.css` (GENERADO desde el hub), `tokens.css` (roles y acentos), `base.css`, `contenido.css` |
| `src/scripts/almacen.js` | progreso y preferencias del visitante en `localStorage` |
| `src/scripts/aula-api.js` | cliente de la API del aula (sesión por `Authorization: Bearer`, renovación, progreso) |
| `src/rutas/aula-cuenta.astro` | «Mi aula»: entrar, crear cuenta con consentimiento, clases, progreso, datos propios (solo con `AULA_API_URL`) |
| `api/` | la API del aula con cuenta (FastAPI + PostgreSQL 16; `api/README.md`) |
| `src/integracion/recursos.mjs` | copia figuras, PDF, DOCX y materiales; escribe `_redirects` y el informe |
| `scripts/` | `tokens.mjs` (paleta del hub → CSS), `marca.py` (monogramas y textos → trazos), `enlaces.mjs` (enlaces), `rutas.mjs` (URL viejas) y `publicar.sh` |
| `docs/` | decisiones (`docs/decisiones.md`), capturas de la vitrina (`docs/img/`) e índice generado |

## Límite honesto

- Es un prototipo: ningún sitio en producción lo usa todavía; los 12 sitios siguen siendo Quarto hasta la fase 7.
  Los enlaces a cursos que viven en otro pub apuntan a rutas que ese pub aún no publica.
- El cuerpo de las lecciones sale del `_site/` de Quarto (decisiones §1.2): si el `_site` de un pub no está al
  día, la vitrina tampoco. Las lecciones de Python se ven sin salidas porque el pub no ejecuta su código.
- Solo methodica y numerus-scriptum están probados; methodica aún no tiene ninguna lección publicada.
- El aula con cuenta es un MVP (fase 6) que corre solo en la laptop y no está publicado: sin `AULA_API_URL` el progreso
  vive solo en el navegador. «Mi aula» aún no deja entregar tareas ni rendir exámenes (eso se hace por la API) y no hay
  panel del docente (`api/README.md`, Límite honesto).
- Lighthouse móvil en methodica servida en local (2026-10-20): rendimiento 96–98 y 100 en accesibilidad, buenas
  prácticas y SEO (inicio, un curso y un artículo). No hay vista previa en Netlify.
- El laboratorio en el navegador pide unos 12 MB (Pyodide y numpy) la primera vez y tarda unos 7 s en estar listo con
  la caché vacía (2–3 s después); sin red muestra solo la figura por defecto. Los modelos del nivel 12 de macro (datos
  del BCRP desde datafw) y e26 (lento) no corren en el navegador. Los vídeos aparecen cuando una pieza de divulgacion
  registre una publicación con url: hoy ninguna.
