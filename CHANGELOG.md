# Changelog

Todos los cambios importantes de **App Prestamos P15**.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa
[versionado semántico](https://semver.org/lang/es/). Cada versión corresponde a un tag `v*` que
disparó la CI y publicó su instalador en [Releases](https://github.com/Leoglez10/app-prestamos-p15/releases).

---

## [0.17.0]

### Añadido

- El reporte de inventario muestra las observaciones de cada equipo en la vista previa y en el PDF. Si un equipo no tiene observaciones, aparece un guion.

---

## [0.16.2] — 2026-11-04

### Añadido

- Add Guía button that opens the staff guide

### Corregido

- Include IDs in ascending report order

---

## [0.16.1] — 2026-11-03

### Añadido

- Un saludo especial opcional después de actualizar, con animación breve, botón
  de cierre y respeto por la preferencia de reducir movimiento.

### Corregido

- **Mejora en reportes:** el PDF de inventario ahora incluye la ubicación asignada
  a cada equipo, tanto en la vista previa como en el documento generado.

---

## [0.16.0] — 2026-10-16

### Añadido

- Elegir la ubicación por niveles en la toma física: entra a un lugar para ver sus
  subniveles y pulsa «Escanear aquí» cuando estés en el nivel correcto
- Buscar el lugar dentro del nivel actual, con el conteo de resultados
- Agregar un subnivel escribiendo solo su nombre, sin diagonales
- Reorganizar un lugar existente desde su menú: cambiar de padre, renombrar o
  eliminarlo trasladando sus equipos y subniveles al lugar que elijas, con vista
  previa de los equipos afectados antes de confirmar

---

## [0.15.3] — 2026-10-16

### Añadido

- Elegir antes de escanear si se busca por serie o por ID de Patrimonio

---

## [0.15.2] — 2026-09-28

### Corregido

- El aviso de "se actualizó" ya no reaparece tras pulsar Entendido

---

## [0.15.1] — 2026-09-28

### Añadido

- Corregir el lugar de un equipo ya escaneado en la toma física

---

## [0.15.0] — 2026-09-28

### Añadido

- Editar observaciones en toma física
- Mostrar el aviso de actualización y sus novedades en la pantalla principal

---

## [0.14.0] — 2026-09-14

### Añadido

- Registrar el estado durante la toma física

---

## [0.13.0] — 2026-09-14

### Añadido

- La salida a evento guarda el contacto del responsable y los datos de la presentación
- Los lugares pueden tener subniveles, como SITE 2 / Anaquel 1
- El lector también reconoce el número de serie del equipo

---

## [0.12.0] — 2026-09-13

### Añadido

- Importar el directorio de profesores desde un Excel: en Admin → Profesores →
  Importar desde Excel. El archivo lleva dos columnas, Código y Nombre completo.
  Antes de aplicar se ve quién es nuevo y a quién se le corrige el nombre; nadie
  se borra y no se tocan los permisos de administrador.

---

## [0.11.1] — 2026-09-10

**La aplicación no cambia en esta versión.** Lo que se corrigió es la documentación
que la acompaña, y el manual en PDF que trae este Release.

### Cambiado

- **El manual y el README ya coinciden con la app.** Dos cosas que decían mal:
  explicaban cómo actualizar bajando el instalador de GitHub a mano, cuando la app
  se actualiza sola desde la 0.10.0; y decían que el reporte para Patrimonio sale
  en CSV, cuando el botón que se entrega genera un **Excel** desde la 0.9.0.
- **Se documentó lo que faltaba**: el panel para **reportar un problema desde la
  app**, el aviso de novedades después de actualizar, dónde ver la versión
  instalada, y el **filtro por lugar** del inventario.

### Interno

- Cada versión publicada sella sola su número en el README, el CHANGELOG y el
  manual, y agrega al CHANGELOG los cambios de ese tag
  (`scripts/stamp-release-docs.sh`). Los números de versión de los documentos ya no
  se editan a mano.

---

## [0.11.0] — 2026-09-09

### Añadido

- **Reportar un problema desde la app.** En **Configuración** aparece el panel *Reportar un problema*:
  eliges si es una falla o una sugerencia, escribes el título y lo que pasó, y la app manda el reporte
  sola. No necesitas cuenta de GitHub ni saber programar; el reporte llega igual al mantenedor
  (`worker/`, `src-tauri/src/feedback.rs`).

### Corregido

- **El estado "Prestado" mostraba texto de más.** En el inventario la etiqueta decía
  *"Prestado (No remueve el préstamo)"*, un aviso que solo tenía sentido dentro del menú de estados.
  Ahora dice solo **Prestado** (`src/utils/estados.ts`).

---

## [0.10.2] — 2026-09-09

### Añadido

- **Aviso de que la app se actualizó.** Al abrirla después de una actualización, la app confirma la
  versión nueva y muestra las novedades de esa versión. Antes la actualización pasaba en silencio y no
  había forma de saber si había entrado (`src/components/UpdateApplied.tsx`,
  `src/utils/updateHistory.ts`).

### Cambiado

- **Las notas de cada versión se arman solas** con los cambios del tag, así que el Release de GitHub y
  el aviso dentro de la app cuentan lo mismo.

---

## [0.10.1] — 2026-09-09

### Añadido

- **La versión instalada se ve en Configuración**, para saber qué tienes sin abrir el instalador ni
  mirar la pantalla de inicio.

---

## [0.10.0] — 2026-09-09

### Añadido

- **Actualizaciones desde la app.** La app busca una versión nueva al abrir y cada 6 horas. Cuando hay
  una, te avisa y **no descarga nada hasta que aceptas**; también te advierte antes de cerrarse para
  instalar. Ya no hace falta entrar a GitHub a bajar el instalador a mano.
- **Instalador firmado.** Cada versión publicada se firma y la app solo instala actualizaciones con esa
  firma, así que nadie puede colarle un archivo falso.

---

## [0.9.0] — 2026-09-08

### Añadido

- **La ficha del equipo se llena entera desde una sola pantalla**, sin saltar entre vistas para
  completar los datos.
- **La ficha de detalle muestra arriba lo que más se busca**: la placa, el estado y la ubicación.
- **Toma física más rápida.** Escaneo continuo, deshacer fila por fila si te equivocas, y el recorrido
  completo entra en la pantalla de una laptop.
- **El reporte para Patrimonio sale en Excel**, listo para entregar.

### Cambiado

- **Kiosko más cómodo.** El botón de confirmar queda por encima del pie del catálogo y la barra de
  marca se esconde al entrar, así la pantalla no pelea con el dedo.

---

## [0.8.0] — 2026-09-02

### Añadido

- **Filtro por lugar en el inventario** y el padrón completo del área a la vista.
- **Toma física con el padrón del área** y aviso al cerrar una campaña si quedaron equipos sin escanear,
  para no cerrar un conteo a medias.

### Corregido

- **Las carpetas de respaldos y reportes se crean al abrir la app.** Si no existían, guardar un respaldo
  o un reporte fallaba sin explicación.

### Cambiado

- **El manual del personal** ahora trae índice con números de página, portada limpia y cubre toda la app.

### Interno

- Logo de 309 KB a 18.7 KB (la app abre más liviana), script de DMG para Mac y `eslint` con las Rules of
  Hooks de React para que no vuelva a entrar el error de pantalla en blanco del Kiosko.

---

## [0.7.2] — 2026-09-01

### Corregido

- **El Kiosko abría en blanco.** Entrar por **Soy Profesor** dejaba la ventana vacía y sin mensaje en
  las versiones 0.5.0 a 0.7.1. `Kiosk.tsx` tenía dos `return` tempranos —el de *Cargando Kiosko…* y el
  de *Error de Base de Datos*— por encima de la llamada a `usePistola`. El primer render salía en esos
  `return` con menos hooks de los que registraba el segundo, y React aborta con *"Rendered more hooks
  than during the previous render"*. Las dos salidas ahora van debajo de todos los hooks
  (`src/pages/Kiosk.tsx`).

  El fallo entró con `usePistola` en la 0.5.0 y no se notó porque solo golpea al Kiosko: Préstamo
  Rápido y Administrador no tienen `return` encima de sus hooks. Ninguna base de datos estuvo
  involucrada y no se perdió ningún préstamo.

### Añadido

- **Pantalla de error en lugar de ventana en blanco.** Cualquier excepción durante el render ahora
  muestra el mensaje y un botón para volver al inicio. En un build de escritorio no hay consola
  abierta, así que hasta ahora el único síntoma que llegaba era "no abre"
  (`src/components/ErrorBoundary.tsx`).

---

## [0.7.1] — 2026-08-31

### Añadido

- **Manual del personal**, con su PDF generado y adjuntado en cada release por la CI.
- **Formularios guiados de issues** y `CONTRIBUTING.md` para reportar problemas desde GitHub.

---

## [0.7.0] — 2026-08-31

### Añadido

- **Salida a evento.** Varios equipos salen juntos a un lugar y una fecha sin registrar un préstamo
  suelto por cada uno. La tabla `eventos` guarda solo el encabezado —lugar, fechas, responsable,
  expositor—; los equipos que salen son filas normales de `prestamos` ligadas al evento, así que el
  inventario y los reportes los siguen viendo como lo que son
  (`src/utils/evento.ts`, `src/components/EventoSalidaDialog.tsx`,
  `src/components/EventoDetalleModal.tsx`).

  - `CalendarioRango` para elegir el rango de días, en lugar de dos campos de fecha sueltos
    (`src/components/CalendarioRango.tsx`, `src/utils/calendario.ts`).
  - Chip violeta en Inventario para el equipo que salió con un evento.
  - Un evento se cierra aunque falte equipo: queda como **cerrado con faltantes** y sus filas siguen
    activas, porque hay material afuera de verdad.

- **Los préstamos rápidos de texto libre ya aparecen en Reportes.** Un préstamo rápido sin equipo del
  inventario nunca escribía en `prestamos`, así que no salía en ningún reporte: el historial se veía
  completo sin serlo. `getReportePrestamos` ahora une las dos fuentes y marca cada fila con una
  insignia **Préstamo rápido**, en pantalla y en el PDF.

  - Las filas de texto libre son de **solo lectura** desde Reportes: no existen en `prestamos`, así
    que editarlas o borrarlas ahí no escribiría en ningún lado. Se administran desde Préstamo Rápido.

- **Filtro por tipo de objeto en el historial de Préstamo Rápido.** Antes solo se podía acotar por
  estado o por texto, así que responder "¿qué cámaras hay afuera?" obligaba a leer la lista entera.
  Un evento se filtra por las categorías de todo lo que salió con él, para que no se esconda cuando
  sí lleva ese tipo adentro.

### Cambiado

- **Importar Patrimonio** e **Importar reporte de inventario** se mudaron a **Toma de inventario**,
  cada uno con su botón en vez del campo de archivo desnudo.
- Todos los `<select>` de la app usan el mismo chevron. Antes cada uno sin estilo propio mostraba la
  doble flecha nativa de macOS, que no combina con ningún otro control.
- Los filtros de Reportes se marcan cuando están aplicados: un filtro olvidado escondía medio
  historial sin avisar.

### Corregido

- **El id de un INSERT se lee del resultado del INSERT, nunca de `SELECT last_insert_rowid()`.**
  `tauri-plugin-sql` abre un pool de conexiones y `last_insert_rowid()` es por conexión: la lectura
  caía en otra conexión y devolvía `0` o el id de una escritura ajena. Los objetos de un evento
  podían quedar colgados del evento equivocado.
- Los filtros del historial de Préstamo Rápido califican sus columnas: `nombre_equipo` y `estado`
  existen en las dos tablas del JOIN y SQLite los rechazaba como ambiguos.

### Interno

- Índice en `prestamos_rapidos_alumnos (prestamo_app_id)`: el `EXISTS` que marca cada préstamo del
  reporte recorría la tabla espejo una vez por fila.
- Pruebas nuevas de `utils/evento.ts` y `utils/calendario.ts` — 112 en verde.
- Bloque de orientación para IAs en el README y guiones de los seis videos tutoriales versionados
  (solo la fuente; los binarios quedan fuera del repo).

## [0.6.0] — 2026-08-29

### Añadido

- **Toma física en dos computadoras.** La máquina principal sigue prestando mientras una segunda
  camina el edificio con la pistola. Al terminar, el reporte CSV de la segunda se importa en la
  principal desde **Admin ▸ Inventario ▸ "Traer la toma física de otra computadora"** y **fusiona**
  el recorrido en vez de reemplazar la base (`src/utils/reporteTomaFisica.ts`,
  `src/components/ImportarReportePanel.tsx`).

  - Gana el dato más nuevo **equipo por equipo**, no archivo por archivo: importar el mismo reporte
    dos veces no cambia nada, y un reporte viejo no puede pisar un recorrido más reciente.
  - Escribe únicamente `revisado_en`, `revisado_por`, `no_localizado_en`, `no_localizado_por` y
    `ubicacion`. Los préstamos no comparten ninguna de esas columnas, así que no se tocan.
  - Un `revisado` posterior gana sobre un "no apareció" anterior: si el equipo se vio después, está.
  - Vista previa antes de escribir y respaldo automático, igual que la importación del Excel.
  - No crea equipos: las altas al vuelo de la otra máquina salen listadas aparte, porque el reporte
    no trae la categoría.
  - No hizo falta un formato nuevo — reutiliza el mismo CSV que ya exporta la toma física.

- Documentación del relevo entre dos computadoras en
  [docs/RELEVO_TOMA_FISICA.md](docs/RELEVO_TOMA_FISICA.md).

### Interno

- El reporte se lee con un parser de CSV que respeta comillas, separadores y saltos de línea dentro
  de los campos. Las descripciones de Patrimonio los traen, y partir por separador corría la fila en
  silencio: el `Localizado` de un equipo se habría leído del campo de al lado.
- Las columnas del reporte se buscan por **nombre normalizado**, no por posición, para que un archivo
  que pasó por Excel y volvió con las columnas movidas no importe datos corridos.
- 14 pruebas nuevas (`src/utils/reporteTomaFisica.test.ts`), incluida una de ida y vuelta que exporta
  con `construirReporteCsv` y verifica que el importador reconstruye el recorrido completo.

## [0.5.1] — 2026-08-27

### Corregido

- **Kiosko**: el disparo de la pistola limpia el buscador aunque el equipo escaneado no esté disponible.
  Antes, escanear un equipo ya prestado dejaba el código pegado en el campo y el siguiente disparo se
  concatenaba con el anterior.

### Interno

- Skill de proyecto `/release` para publicar una versión con un solo comando.

## [0.5.0] — 2026-08-27

### Añadido

- **La pistola dispara sola.** El lector ya no depende de que la etiqueta mande `Enter`: la app
  distingue la ráfaga del lector de una persona tecleando por la velocidad entre teclas
  (`src/utils/pistola.ts`).
- **Escaneo global en Inventario.** Apuntar a una etiqueta abre la ficha del equipo sin tener que
  hacer clic en un campo primero. Si hay un campo enfocado, el código va al campo.
- **Alta al vuelo en la toma física.** Un código que nadie reclama se puede dar de alta ahí mismo
  (nombre + categoría), o abrir la ficha completa con **"Editarlo completo"** para capturar marca,
  modelo y serie mientras el aparato está en la mano.

### Cambiado

- El formulario de equipo salió de `Admin.tsx` a su propio componente (`EquipoFormDialog`).

## [0.4.0] — 2026-08-25

### Añadido

- **Importación del Excel oficial de Patrimonio**, con plan previo antes de tocar la base.
- **Toma de inventario físico** con lector de códigos de barras, por áreas y con reporte exportable.
- **Identificación por la etiqueta de Patrimonio de la UdeG** (Code 39).
- **Tres estados en el reporte de Patrimonio**: `S` apareció, `N` se buscó y no estaba, vacío es que
  nadie llegó todavía a esa área. Antes todo lo no revisado salía como `N`, o sea que el reporte
  afirmaba pérdidas que nadie había comprobado.
- **Restaurar un respaldo con un botón**, sin buscar el archivo a mano.

### Cambiado

- La toma de inventario es una pestaña del Admin, no una pantalla aparte.
- La acción masiva vive en la tabla de inventario, no en una segunda lista.

### Corregido

- Marcar una categoría como *solo inventario* ahora apaga sus equipos en **toda** la app; antes la UI
  del Admin leía el campo del equipo y se saltaba el de la categoría.
- La importación del Excel ya no revienta con `database is locked`.
- Equipos con el mismo nombre ya se distinguen entre sí.

## [0.3.0] — 2026-08-24

### Añadido

- **Préstamo Rápido** registra contra el inventario real, contra profesores y con varios objetos.
- **Devolución masiva** en el kiosko y lenguaje de color consistente en las acciones.

## [0.2.1] — 2026-08-21

### Añadido

- Modo administrador en el acceso por celular: ver y devolver los préstamos de todos.

### Corregido

- El QR de entrada apunta al canal seguro.

## [0.2.0] — 2026-08-21

### Añadido

- Acceso desde celular por QR (experimental, LAN) y ficha de detalle por equipo.

## [0.1.5] — 2026-08-20

### Añadido

- **Respaldos automáticos** e ícono propio de la P15.

### Cambiado

- Rediseño del panel de administración.

## [0.1.3] — 2026-08-18

### Añadido

- Botón de cerrar sesión y rediseño del carrito.

## [0.1.2] — 2026-08-17

### Añadido

- Rediseño de Home, Kiosko, Préstamo Rápido y Admin.
- Script `scripts/publish-release.sh` para liberar versiones vía tags `v*`.

### Corregido

- Filtros de inventario en una sola fila, con botón de limpiar.

## [0.1.1] — 2026-08-16

Primera versión publicada con instalador.

### Añadido

- Kiosko de préstamo a profesores, panel de Admin y Préstamo Rápido con login.
- CI que compila el instalador de Windows y publica el Release al crear un tag `v*`.

---

[0.6.0]: https://github.com/Leoglez10/app-prestamos-p15/releases/tag/v0.6.0
[0.5.1]: https://github.com/Leoglez10/app-prestamos-p15/releases/tag/v0.5.1
[0.5.0]: https://github.com/Leoglez10/app-prestamos-p15/releases/tag/v0.5.0
[0.4.0]: https://github.com/Leoglez10/app-prestamos-p15/releases/tag/v0.4.0
[0.3.0]: https://github.com/Leoglez10/app-prestamos-p15/releases/tag/v0.3.0
[0.2.1]: https://github.com/Leoglez10/app-prestamos-p15/releases/tag/v0.2.1
[0.2.0]: https://github.com/Leoglez10/app-prestamos-p15/releases/tag/v0.2.0
[0.1.5]: https://github.com/Leoglez10/app-prestamos-p15/releases/tag/v0.1.5
[0.1.3]: https://github.com/Leoglez10/app-prestamos-p15/releases/tag/v0.1.3
[0.1.2]: https://github.com/Leoglez10/app-prestamos-p15/releases/tag/v0.1.2
[0.1.1]: https://github.com/Leoglez10/app-prestamos-p15/releases/tag/v0.1.1
