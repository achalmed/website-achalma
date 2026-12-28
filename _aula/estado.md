---
tipo: estado
estado: activo
actualizado: 2026-11-24
---
# estado.md — web/_aula

## Hecho

| fecha | qué | dónde se ve |
|---|---|---|
| 2026-11-24 | Plan «aprender y enseñar», fases 5.1 y 5.2. **Retroalimentación por distractor** en la autoevaluación (`retro` del `quiz:`: el error común de la opción elegida, con la respuesta y la explicación, en una región `role="status"`); cada pregunta es `pregunta-cerrada.astro`, compartida. **La vitrina del banco deja fuera lo que la IA propuso sin verificar**, con la regla de `alineamiento.py`. **Repaso espaciado** en `/cursos/<curso>/repasar/`: las preguntas cerradas del banco, desde el exportador de docencia (`alineamiento.py exportar --formato quiz`, una llamada por sesión en el build), con cajas de 1, 3, 7, 14 y 30 días en el `localStorage` del visitante y el aviso de cuántas tocan hoy en la portada del curso. Probado: `npm run prueba` 18 de 18 (con el banco real de econometria-i), build de epsilon-y-beta (36 páginas, 0 enlaces rotos), en el navegador a 375 px y escritorio, claro y oscuro, con teclado y sin errores en la consola | `docs/decisiones.md` §1.24–§1.25 · `scripts/prueba-repaso.mjs` |
| 2026-11-18 | La página del curso muestra el estándar §10 de docencia: resultados de aprendizaje con su evidencia y su sesión, evaluación con su uso de IA, rúbricas y el repaso de cada sesión sin claves, con el enlace al mazo para Anki cuando una edición lo publicó; ediciones en borrador marcadas «En construcción». Probado con econometria-i en epsilon-y-beta (build hacia `~/.cache/aula-ensayo/`, 375 px y escritorio, 0 enlaces rotos) | `docs/decisiones.md` §1.23 |
| 2026-10-21 | Simuladores en el navegador (fase 3): `/laboratorio/<id>/` con el mismo `base.Modelo` en Pyodide 0.29.5 (Web Worker), deslizadores, escenarios, «Restablecer», ficha y figura SVG idéntica en el build y en vivo; 41 modelos con página (aequilibria 22, epsilon-y-beta 18, optimums 1), pilotos IS-LM y TCL; Lighthouse móvil 97/100/100/100. Vídeos de divulgacion por tema (fase 8), probados con datos de muestra (`npm run prueba`, `/demo/videos/`) | `docs/decisiones.md` §1.20–§1.21 · `docs/img/laboratorio-*.webp`, `docs/img/videos-demo.webp` |
| 2026-10-20 | Mejoras visuales sobre «Quiet Laboratory» (tras descartar una estética de macOS): íconos Lucide, búsqueda ⌘K, cabecera en los bloques de código, banda de cifras, tarjetas con imagen propia o índice, pie «La familia», colofón de los 12 sitios (favicon, PNG y Open Graph), lectura de tablas y figuras; fuentes más ligeras y CSS en línea; Lighthouse móvil 96–98/100/100/100 en methodica | `docs/decisiones.md` §1.16–§1.19 · `docs/img/` |
| 2026-10-20 | Alta del repo con el nombre que eligió el autor (B4) y entrada en `meta/workspace.yml` | `528a696` · `meta/workspace.yml` |
| 2026-10-20 | Pasa a `web/_aula` con su historia (`git subtree`); el repo suelto, su entrada en `meta/workspace.yml` y su remoto se retiran (decisión del autor); rutas dinámicas por `injectRoute` y componentes en kebab-case, con las URL idénticas | `web` · respaldo y `UNDO.sh` en `$RESPALDOS_DIR/renombres/2026-10-20-aula-a-web-_aula/` |
| 2026-10-20 | API del aula (fase 6, MVP) en `api/`: cuentas con consentimiento, clases con código, anuncios, tareas con rúbrica, entregas con archivo y calificación, exámenes corregidos en el servidor, progreso sincronizado, exportar y borrar los datos propios; 58 pruebas en verde en SQLite y en PostgreSQL 16; respaldo cifrado probado con una clave gpg desechable; «Mi aula» en la vitrina solo con `AULA_API_URL` | `api/README.md` · `docs/decisiones.md` §1.9–§1.14 · `api/docs/privacidad.md` |
| 2026-10-20 | Prototipo de la vitrina con Astro 7.4.1: inicio, catálogo con filtros y búsqueda, portada de curso con retícula, temario y progreso, lector de lecciones, blog, ediciones, autoevaluación (demo interna); `_redirects` por pub; builds de methodica (4 s) y numerus-scriptum (7 s) sin advertencias, 0 enlaces internos rotos | `README.md` §Uso · `docs/decisiones.md` §1.2–§1.7 · `docs/img/` |

## En curso

**Fase 4: prototipo de la vitrina** (abierta 2026-10-20, rama `main` de `web`; sin producción).
Punto exacto: prototipo funcional y verificado en el navegador (escritorio y 375 px, claro y oscuro, consola
limpia); Lighthouse móvil medido (96–98 y 100 en lo demás, 2026-10-20); siguiente paso: publicar una vista previa en Netlify de methodica, y después
el generador `curso.yml` → pub (§4.3 del plan). En paralelo, **fase 6** (API del aula): MVP hecho y probado en
local (2026-10-20), sin publicar; siguiente paso: el dictado de prueba con cuentas ficticias.

## Por hacer

- 2026-10-21 · dueño: autor · Antes de abrir el aula a estudiantes reales (`api/docs/privacidad.md` §7; lo técnico quedó hecho el 2026-10-21: edad mínima de 14 años y cuenta por tutor con `aula.cli cuenta`, `AULA_CONTACTO`, respaldos de 90 días, ley y reglamento en Calibre 10535/10536): escribir `AULA_CONTACTO` en `aula.env`; inscribir el banco de datos «Aula» en el Registro Nacional de Protección de Datos Personales (gratuito); generar la clave de respaldo (age o gpg) y guardarla fuera de la laptop.
- 2026-10-21 · dueño: autor · Publicar la API con `tailscale funnel --bg --https=8443 8040` (no en 443, que usa el enlace de Qillqa) con un nombre de equipo neutro en la tailnet, y construir los sitios con `AULA_API_URL` (`api/README.md`, «Publicarla»).
- 2026-10-20 · dueño: director · Un dictado real de prueba con cuentas ficticias (prueba de salida de la fase 6 del plan).
- 2026-10-20 · dueño: director · Lo que falta del aula: panel del docente en la vitrina (crear tareas y exámenes, calificar con rúbrica, libro de notas), rendir exámenes y entregar tareas desde la vitrina, foros, certificados verificables, liberación condicional, avisos por correo o push, Alembic.

- 2026-10-20 · dueño: director · Vista previa en Netlify (methodica), sin tocar el sitio en producción.
- 2026-10-20 · dueño: autor · Corregir en `docencia` los datos de origen que la vitrina muestra tal cual: títulos de tema sin tildes (methodica: 47; gretl y spss: 8), unidades «Unidad NN» y temas en inglés en python/stata, cursos sin unidades (geogebra, matlab, power-bi). Lista en `.cache/informe-<pub>.json` tras cada build.
- 2026-10-20 · dueño: autor · numerus-scriptum: las lecciones de Python se publican sin salidas (`web/_pubs/numerus-scriptum/python/_metadata.yml`, `execute.enabled: false`); decidir si se ejecutan con `freeze`.

- 2026-10-21 · dueño: director · Medir el laboratorio en un celular real con red móvil (la primera carga de Pyodide se midió en la laptop) y decidir si hace falta la vista ligera precalculada por escenario (`web/docs/plataforma-educativa.md` §4.8).
- 2026-10-21 · dueño: autor · Publicar los vídeos: cuando una pieza registre `publicaciones:` con url en divulgacion y se regenere su `catalogo.json`, el siguiente build de cada pub la muestra en la lección de su tema.

- 2026-11-24 · dueño: director · Llevar el `quiz:` del banco a la lección de cada tema (fase 5.1 del plan): hoy el banco es por sesión y la lección por tema; el ítem ya admite `tema`, pero ningún banco lo usa. Decidir si el build lo arma por `tema` (sin escribir en los pubs) o si la lección declara su sesión.
- 2026-11-24 · dueño: autor · Para que la retroalimentación por distractor se vea con datos reales, los bancos de `econometria-i` necesitan sus `errores` por distractor (y las numéricas, `valor`): hoy 5 de 16 preguntas entran al repaso y ninguna trae `retro` (`docencia/estado.md` § Por hacer).
- 2026-11-24 · dueño: director · Probar `/cursos/<curso>/repasar/` en un celular real con un lector de pantalla (TalkBack) y revisar, con los resultados de la prueba antes y después del curso, los intervalos 1, 3, 7, 14 y 30.

- 2026-12-27 · dueño: director · Pasar Astro de 7.4.1 a 7.4.14: cierra dos avisos menores que no alcanzan al aula (sitio estático, sin `@astrojs/node`), pero desde la 7.4.2 exige Node 22.23.4 y el `node` de la laptop es 22.23.3. Ensayado con Node 24.18: los doce pubs compilan y sus páginas salen iguales. Vite ya quedó en 8.4.6 (aviso crítico GHSA-p4f5-76q4-ffq7). Los avisos de cheerio y svgo (parse5, domutils, css-what) no tienen aún versión que los cierre: solo leen contenido propio al construir.

## Futuro

- El generador `curso.yml` → estructura del curso en cada pub (fase 4–5) y el paquete compartido por los 12 sitios (§4.7).
- La API del aula pasa de la laptop a un VPS si algún día hace falta disponibilidad continua (B1): la misma receta Docker.
