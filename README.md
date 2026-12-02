# Certificación C_JSD

Monitor de preparación para la certificación SAP C_JSD (Joule Studio Developer).

Sitio: https://gspizuoco.github.io/monitor-cjsd/

Un solo `index.html`, sin dependencias externas (sin CDN, frameworks ni fuentes web). Funciona en GitHub Pages y abriendo el archivo localmente. Los datos de la guía están en el bloque `<script id="cjsd-data">` (`window.CJSD_DATA`), separados del código de la app.

El progreso se guarda en el navegador (localStorage, clave `cjsd-monitor-v1`). Usa la vista **Datos** para exportar e importar respaldos.

Atajos: `/` buscar · `g m/d/k/p/f/s` cambiar de vista · `t` teleprompter · `?` ayuda · `Esc` cerrar.

## Changelog

### 2.1.0 · 2026-12-02
- Dashboard con panel principal: anillo de avance, checklist “Listo para Start” clicable y cuenta regresiva de 24 h (muestra “Vencida” al pasar el límite).
- Íconos de estado dibujados en SVG (○ ◐ ✓ ⛔ —) en pills, columnas y listas; los selectores muestran texto limpio.
- Navegación lateral agrupada (Preparación · Examen · Sistema) con contadores en badge; subtítulo de vista en la topbar.
- Checkboxes y selects con estilo propio, foco y hover consistentes; scrollbars finas; topbar y filtros con fondo translúcido.
- Monitor: fila expandida resaltada, hover en filas, barras de sección visibles al 0%.
- Tablero: contadores por sección en los filtros, tarjetas bloqueadas marcadas, columnas más altas.
- Plan 24 h: resalta el bloque actual (“Ahora”) y muestra el código de sección.
- Fichas: cada línea como tarjeta con estado (número → ✓ al completarla), encabezado de ficha fijo al hacer scroll.
- Simulacro: puntos de progreso por pregunta y atajos r / l / d / n.
- Toasts con salida animada. Todo respeta prefers-reduced-motion y el contraste AA.

### 2.0.0 · 2026-12-02

**Restricciones y arquitectura**
- Sin dependencias externas: se quitaron las fuentes web; tipografía del sistema.
- Datos separados en `window.CJSD_DATA` (bloque propio) y código de la app en otro bloque.
- Delegación de eventos con `data-action` (sin `onclick`/`onchange` en línea).
- Estado con `schema: 2` y `migrate()`: convierte el estado v1 (de este monitor y del formato de la referencia: estados en español, `subs` como objeto, `note`, `fichas` como objeto, `qa`, `plan`) sin perder tareas, subtareas, notas, fichas, bitácora ni plan. Lo que no calza con una tarea actual se conserva en `legacy`. Se guarda una copia del estado v1 original en `cjsd-monitor-v1-v1-backup`.
- Se mantienen todos los IDs de tareas; las nuevas usan IDs nuevos (2.11, 3.11, N.1–N.4).

**Contenido**
- Bloque “Reglas del examen” con una sola fuente de verdad en los datos: card superior del Dashboard y colapsable en Monitor, con la etiqueta “⚠ Confirmar en learning.sap.com”.
- Se corrigieron las menciones a “hasta 1 h” del roleplay (ahora hasta 2 h, coherente con las reglas).
- Nueva sección N8N “Workflow n8n como post-hook”, entre P3 y P4 (crear, conectar, probar y explicar).
- Nueva tarea “Grounding en contexto SAP” en P2 (2.11) y P3 (3.11).
- Campo “Plan B” en cada sección, mostrado bajo el hint.
- Prioridad (Alta / Media / Baja) en cada tarea y estado N/A.
- Simulacro con banco de 24 preguntas: Parte 1a (8), Parte 1b (8) y Parte 2 (8). En 1a/1b la respuesta guía es el texto de tu ficha.
- Plan 24 h con los bloques “Pruebas técnicas (PRE)”, “Entrar al practice system (P1)” y n8n.

**Bugs corregidos**
- Cambiar de “Hecho” a otro estado desmarca las subtareas; marcar “Hecho” las marca todas. Nunca queda “Pendiente” con 100%.
- Fichas y notas guardan al escribir (debounce de 500 ms) con indicador “Guardado ✓” de 1,5 s, y se guardan también al cerrar u ocultar la pestaña.
- La bitácora agrupa las ediciones del mismo campo dentro de 60 s en una sola entrada.
- Tablero: una tarea N/A muestra “N/A”, no “0%”.
- Importar JSON: valida la estructura, muestra un toast de error y pide confirmación antes de reemplazar el progreso.
- Buscador con debounce de 150 ms que re-renderiza solo el `tbody`, sin perder el foco ni el cursor.
- Marcar un checkbox actualiza solo esa fila y las barras, sin re-render total (no se pierde foco ni scroll).
- Las etiquetas visualmente ocultas ya no provocan scroll horizontal en el tablero.

**Sistema visual y UX**
- Tokens de color, tipografía, espaciado, radios y sombras de la especificación, en tema claro y oscuro (sistema + toggle guardado). En oscuro, sombras reemplazadas por bordes y colores semánticos aclarados para texto.
- Contraste AA verificado en todos los pares texto/fondo (el gris `--muted` se oscureció a `#5B6B80` para cumplir 4,5:1 sobre `--surface-2`).
- Layout: sidebar de 248 px con íconos SVG y anillo de avance; topbar sticky con contador 24 h (gris / ámbar < 6 h / rojo < 3 h), chip “Listo para Start” con popover de pendientes, tema y teleprompter. Tablet: sidebar de 64 px solo con íconos y tooltip. Móvil: barra inferior de 5 íconos con menú “Más”, barra de progreso de 3 px y tabla convertida en cards.
- Componentes: botones, inputs con ring de foco, pills de estado con ícono (○ ◐ ✓ ⛔ —), prioridad con punto, barras animadas, bloques de código oscuros con “Copiado ✓”, toasts en 4 variantes, modal de confirmación propio (foco atrapado, Esc), empty states.
- Vistas: Monitor (filtros sticky, tabla con encabezado sticky, secciones colapsables, panel expandible), Dashboard (KPIs con ícono, avance por sección clicable, bloqueadas y en curso, próximo paso de prioridad Alta), Tablero (5 columnas, drag & drop y selector de estado por tarjeta, scroll con snap en móvil), Plan 24 h (timer grande, anillo de tiempo consumido, sugerido vs real con desviación, avisos del navegador a 6 h, 3 h y 1 h), Fichas (contador de palabras 15–40, lectura en voz alta en-US, “X/6 completas”), Simulacro (pestañas 1a/1b/2/Aleatorio, cronómetro con meta 45–60 s, Revelar, Escuchar, Dominada, Dominadas X/24), Teleprompter (pantalla completa, A−/A+, auto-scroll, Esc), Actividad (timeline por día con filtro por tipo), Datos (Respaldo con fecha del último export y aviso a las 24 h, Restaurar, Zona peligrosa).
- Se mantiene la vista Repaso (fichas + 10 preguntas probables) y los botones para copiar prompts EJERCICIO / REPASO al copiloto.
- Impresión A4 en blanco y negro: Reglas, Fichas y Q&A de la Parte 2, con saltos de página por sección.
- Favicon SVG inline, meta description, theme-color claro/oscuro, atajos de teclado, `prefers-reduced-motion`.

### 1.1.0 · 2026-12-02
- Barra lateral con vistas: Monitor, Dashboard, Tablero kanban, Plan 24 h, Fichas, Repaso, Simulacro, Actividad y Datos.

### 1.0.0 · 2026-11-30
- Primera versión: tareas por fase, relojes de 24 h y de examen, notas y respaldo.
