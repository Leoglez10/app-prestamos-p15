---
title: "Manual del personal"
subtitle: "App Préstamos P15 · Control de equipo audiovisual · Preparatoria 15 (UDG)"
lang: es
---

# Índice

1. [Antes de empezar](#antes-de-empezar) — para quién es, cómo leerlo, las cinco reglas de oro
2. [Qué es la app y qué no es](#qué-es-la-app-y-qué-no-es) — y qué puede hacer, de un vistazo
3. [Instalar la app](#instalar-la-app) — conseguir el instalador, instalarlo, dejarlo listo
4. [Las tres puertas de entrada](#las-tres-puertas-de-entrada) — Kiosko, Préstamo Rápido, Admin
5. [Tareas del día a día](#tareas-del-día-a-día) — prestar, devolver, eventos, altas, estados, reportes
6. [Importar el Excel de Patrimonio](#importar-el-excel-de-patrimonio)
7. [Toma de inventario físico](#toma-de-inventario-físico) — campañas, modo prueba, reporte, dos computadoras
8. [Respaldos](#respaldos) — los tres tipos, Google Drive, restaurar
9. [**Qué hago si…**](#qué-hago-si) — el capítulo de emergencias
10. [Funciones en pruebas](#funciones-en-pruebas)
11. [Calendario de mantenimiento](#calendario-de-mantenimiento) — qué toca cada semana, mes y ciclo
12. [Preguntas rápidas](#preguntas-rápidas)
13. [Glosario](#glosario)
14. [Dónde está lo demás](#dónde-está-lo-demás) — ayuda, reportar un problema, videos, documentación

> En el PDF, este índice trae el número de página de cada capítulo y de cada
> sección. En GitHub, cada línea es un enlace.

---

# Antes de empezar

## Para quién es este manual

Para la persona que **usa la app todos los días**: quien atiende el mostrador de
audiovisuales, presta y recibe equipo, cuenta el inventario y manda los reportes.

No necesitas saber programar. No necesitas saber qué es una base de datos.
Todo lo que hay que hacer está aquí, paso a paso.

> Si lo que buscas es **modificar el programa** (compilarlo, cambiarle el código,
> sacar una versión nueva), este no es tu documento. Ese es
> `docs/ENGINEERING_HANDBOOK.md`.

## Cómo leerlo

No lo leas de corrido. Está hecho para consultarse:

| Si necesitas… | Ve a… |
|---|---|
| Entender qué es la app y quién usa qué | [Qué es la app](#qué-es-la-app-y-qué-no-es) y [Las tres puertas](#las-tres-puertas-de-entrada) |
| Hacer una tarea concreta (prestar, devolver, dar de alta) | [Tareas del día a día](#tareas-del-día-a-día) |
| **Resolver un problema** | [Qué hago si algo falla](#qué-hago-si) |
| Saber qué toca hacer esta semana | [Calendario de mantenimiento](#calendario-de-mantenimiento) |
| Entender una palabra rara | [Glosario](#glosario) |

## Las cinco reglas de oro

Si solo te acuerdas de cinco cosas, que sean estas:

1. **Respalda antes de cualquier cosa grande.** Importar un Excel, actualizar la
   app, cerrar el ciclo escolar. Siempre.
2. **Restaurar reemplaza TODO.** No mezcla, no fusiona. Lo capturado después de
   la fecha de ese respaldo se pierde.
3. **Una sola computadora para préstamos y cambios de inventario.** La única
   excepción segura es una segunda computadora dedicada a toma física que
   devuelve su trabajo como CSV para fusionarlo, nunca como base `.db`.
4. **Lo importado del Excel NO se presta.** Entra como *solo inventario* a
   propósito. La escuela decide qué se presta, no el Excel.
5. **Cierra sesión antes de irte.** Es una computadora compartida.

---

# Qué es la app y qué no es

## Qué es

Un programa de escritorio que se instala en **una computadora con Windows** y
sirve como la libreta de préstamos de audiovisuales, pero digital.

Responde tres preguntas:

1. ¿Qué equipo prestamos?
2. ¿A quién se lo prestamos?
3. ¿Cuándo nos lo devolvieron?

Y guarda el historial completo: si un equipo está disponible, prestado,
extraviado o en mantenimiento.

## Qué NO es

| No es… | Por qué importa |
|---|---|
| **Una página web** | No se abre en Chrome escribiendo una dirección. Es un ícono en el escritorio. |
| **Un sistema en la nube** | Los datos viven **dentro de esa computadora**. Si se borra la carpeta, se pierden. |
| **Un sistema sincronizado** | Dos computadoras con la app tienen **dos bases separadas**. No se hablan entre ellas. |
| **Un sistema que necesite internet** | Funciona apagada de la red. Solo los respaldos suben a Drive, y eso lo hace Drive, no la app. |

> **La consecuencia práctica de todo lo anterior es una sola:** el respaldo no es
> opcional. Es lo único que separa un accidente de una pérdida total.

## Qué necesita para funcionar

- Windows 10 u 11.
- El componente **WebView2** (Windows 11 ya lo trae; Windows 10 a veces hay que
  instalarlo).
- Una pistola lectora de código de barras USB - opcional, pero hace la toma
  física diez veces más rápida.

## Qué puede hacer, de un vistazo

| Función | Qué resuelve |
|---|---|
| **Catálogo de equipos** | Organizado por categorías, con equipos únicos y a granel |
| **Préstamo a profesor** | Autoservicio en el kiosko, con solo el código UDG |
| **Préstamo a alumno** | Con registro de qué administrador lo autorizó |
| **Salida a evento** | Varios equipos salen juntos a un lugar y unas fechas |
| **Códigos de barras** | La pistola dispara sola, sin configurar nada |
| **Importar Patrimonio** | El Excel oficial se carga con plan previo y respaldo automático |
| **Importar profesores** | Todo el directorio desde un Excel de dos columnas, sin borrar a nadie |
| **Toma de inventario físico** | Campañas por área, modo prueba y reporte en Excel para Patrimonio |
| **Dos computadoras a la vez** | Una presta mientras otra cuenta; el trabajo se fusiona |
| **Reportes en PDF** | Filtrados por fecha, estado o categoría |
| **Respaldo automático** | Cada 12 horas, con subida a Google Drive si la conectas |
| **Se actualiza sola** | La app avisa cuando hay versión nueva y la instala con un clic |
| **Reportar un problema** | Desde la app, sin cuenta de GitHub |
| **Sin internet** | Todo funciona con la red apagada |

---

# Instalar la app

Este capítulo se usa una vez por computadora. Si la app ya está instalada y
funcionando, salta al siguiente.

## Paso 1: conseguir el instalador

Es un archivo que termina en `.exe` o `.msi`, por ejemplo
`App.Prestamos.P15_0.17.0_x64-setup.exe`. Hay dos formas de conseguirlo:

- **Desde GitHub (lo recomendado).** Entra a
  <https://github.com/Leoglez10/app-prestamos-p15/releases>, busca la versión más
  reciente y, en la sección **Assets**, descarga el `.exe`.
- **Copia manual.** Alguien que ya lo tenga te lo pasa por USB o carpeta
  compartida.

> En esa misma página de Releases está **este manual en PDF**. Descarga el de la
> misma versión que vayas a instalar.

## Paso 2: instalar

1. Copia el instalador a la computadora destino si lo bajaste en otra.
2. Doble clic sobre el archivo.
3. **Windows va a mostrar una pantalla azul** que dice *"Windows protegió su
   PC"*. Es normal y esperado: la app no tiene certificado comercial de firma
   porque es de distribución interna.
   - **"Más información"** → **"Ejecutar de todas formas"**.
4. Sigue el asistente: Siguiente → Siguiente → Instalar.
5. Al terminar aparece el ícono **"App Prestamos P15"** en el escritorio o en el
   menú Inicio.
6. Ábrela. La primera vez crea la base de datos.

> **Si la app abre en blanco**, falta el componente **WebView2**. Instálalo desde
> <https://developer.microsoft.com/microsoft-edge/webview2/> y vuelve a abrirla.

## Paso 3: dejarla lista para trabajar

Esta lista es lo que separa una instalación que sirve de una que va a dar
problemas en tres meses:

- [ ] Entra al Admin con el código y PIN de fábrica.
- [ ] **Cambia el PIN.**
- [ ] Da de alta a los administradores reales, cada uno con su código y PIN.
- [ ] Da de alta a los profesores que van a usar el kiosko.
- [ ] Revisa las categorías: decide cuáles son **Prestables** y cuáles **solo
      inventario**.
- [ ] Instala **Google Drive para Escritorio** con el correo de la escuela.
- [ ] Conecta la carpeta `backups` a Drive.
- [ ] Conecta la carpeta `reportes` a Drive, **por separado**.
- [ ] Verifica en Configuración que el respaldo automático esté activado.
- [ ] Conecta la pistola y pruébala en el **modo prueba** de la toma física.

> No dejes la lista a medias. Una app instalada sin respaldos conectados
> funciona perfectamente… hasta el día que no.

---

# Las tres puertas de entrada

Al abrir la app aparecen tres tarjetas grandes. Cada una es un modo distinto,
con distinto nivel de acceso.

| Puerta | Quién entra | Qué necesita | Para qué |
|---|---|---|---|
| **Soy Profesor** (Kiosko) | Cualquier profesor | Solo su **código UDG**. Sin contraseña. | Pedir equipo y devolverlo él mismo |
| **Préstamo Rápido** | Un administrador | Solo su **código**. Sin PIN. | Prestar a **alumnos**, y sacar equipo a **eventos** |
| **Administrador** | Un administrador | **Código + PIN** | Todo lo demás: inventario, categorías, profesores, reportes, respaldos, toma física |

![Pantalla de inicio con las tarjetas Soy Profesor y Préstamo Rápido, y el botón Administrador](img/inicio.png)

*Pantalla de inicio. "Soy Profesor" y "Préstamo Rápido" son las tarjetas grandes; "Administrador" es el botón de arriba a la derecha. Abajo, el conteo de equipos disponibles, en préstamo y fuera de servicio.*

## Por qué el Préstamo Rápido no pide PIN

Es a propósito. Un préstamo a alumno suele ser una urgencia de pasillo, y pedir
un PIN ahí garantiza que alguien deje la sesión abierta. En cambio, el sistema
**guarda quién autorizó** cada préstamo con nombre y código. La trazabilidad
está, aunque el candado no.

## Cuándo termina cada sesión

| Modo | Se cierra… |
|---|---|
| Kiosko (profesor) | A los **3 segundos** de confirmar correctamente un préstamo |
| Préstamo Rápido | La autorización guardada vence a las **8 horas** y se comprueba al volver a cargar la pantalla. No es un cierre por inactividad |
| Admin | Al pulsar **Cerrar sesión admin** o al cerrar la ventana/pestaña. No tiene temporizador de inactividad |

De todas formas, **usa el botón de Cerrar sesión antes de levantarte.**

## Credenciales de fábrica

La app viene con un administrador precargado para poder entrar la primera vez:

| Campo | Valor |
|---|---|
| Código | `223992647` |
| PIN | `#admin*p15#` |

> **Cambia el PIN el primer día.**
>
> Ten presente una cosa: en la versión actual, esa combinación de fábrica sigue
> funcionando como acceso de recuperación **aunque cambies el PIN**. Es útil si
> alguien lo olvida, y es un riesgo si la computadora queda al alcance de
> cualquiera. Úsala solo en la computadora interna de la oficina.

---

# Tareas del día a día

Cada tarea es una receta. Sigue los pasos en orden.

## Inicio y cierre del turno

**Al empezar:**

- [ ] Abre la app y confirma que carga el inicio sin errores.
- [ ] Revisa los préstamos activos o vencidos que necesitan seguimiento.
- [ ] Comprueba que la fecha y hora de Windows sean correctas.

**Antes de irte:**

- [ ] Registra todas las devoluciones que ya están físicamente en la oficina.
- [ ] Cierra cualquier sesión de Kiosko, Préstamo Rápido o Admin.
- [ ] Si hiciste una importación, actualización o captura grande, crea un respaldo manual.

## Prestar equipo a un profesor (Kiosko)

1. Abre la app → **"Soy Profesor"**.
2. El profesor escribe su **código UDG** → Enter.
3. Aparece el catálogo. Para encontrar el equipo:
   - Filtra con los **chips de categoría** de arriba, o
   - Busca por nombre, marca, modelo o ID patrimonial, o
   - **Escanea la etiqueta con la pistola.** El equipo aparece primero y se
     agrega solo. No hay que apretar Enter.
4. Toca el equipo para meterlo al **carrito**. Se pueden pedir varios.
   - Los equipos **a granel** (por ejemplo, 10 adaptadores en una sola fila)
     muestran cuántos quedan.
   - Si pides una **laptop**, la app sugiere agregar un **HDMI** disponible con
     un clic. Acéptalo: es el olvido más común.
5. Opcional: escribe **notas de entrega** ("se lleva el cargador", "cable
   maltratado").
6. **Confirmar.** El equipo queda marcado como prestado con fecha y hora, y la
   sesión se cierra sola en 3 segundos.

![Kiosko: pantalla donde el profesor escribe su código](img/kiosko-codigo.png)

*Paso 2: el profesor escribe su código en el recuadro y toca **Identificarse**.*

![Kiosko: catálogo por categorías, carrito y lista Por devolver](img/kiosko.png)

*Pasos 3 a 6: a la izquierda, **Por devolver** (lo que ya tiene prestado); en el centro, las categorías; a la derecha, el buscador, el **Carrito** y el botón **Confirmar y llevar**.*

## Recibir una devolución (Kiosko)

1. El profesor entra otra vez con su código.
2. Ve sus **préstamos activos**.
3. Devuelve uno por uno, o toca **"Devolver todo"**.

> Si el equipo volvió pero **nadie lo registró**, no lo dejes prestado para
> siempre: usa **Forzar devolución** (ver capítulo 8).

## Prestar equipo a un alumno (Préstamo Rápido)

1. Inicio → **"Préstamo Rápido"**.
2. El administrador entra con su **código**.
3. Llena el formulario:
   - **Tipo**: alumno o profesor.
   - **Nombre y código** de quien se lleva el equipo.
   - **Equipo**: elígelo del inventario, o escríbelo como **texto libre** si es
     algo que no está capturado.
   - **Notas**.
4. El sistema guarda solo **quién autorizó** (tu nombre y código).
5. Cuando el alumno regresa el equipo, márcalo como **devuelto** en el historial
   de abajo.

![Préstamo Rápido: pantalla de acceso con el código administrativo](img/prestamo-rapido-acceso.png)

*Paso 2: el administrador escribe solo su código y toca **Acceder a préstamos**. No pide PIN.*

![Préstamo Rápido: formulario a la izquierda e historial a la derecha](img/prestamo-rapido.png)

*A la izquierda, el formulario (con el selector **Alumno / Profesor** y la pestaña **Salida a evento**). A la derecha, el historial: las pestañas **En préstamo**, **Más de 1 día** y **Devueltos**, y el botón verde **Devolver** en cada fila.*

### Los tres estados del historial

| Estado | Significa |
|---|---|
| `activo` | Aún no se devuelve |
| `vencido` | Lleva **más de 24 horas** sin devolverse |
| `devuelto` | Cerrado |

> **Inventario vs texto libre - la diferencia importa.**
>
> Si eliges el equipo **del inventario**, ese equipo se marca como prestado y
> deja de aparecer disponible. Si lo escribes como **texto libre**, queda el
> registro de que alguien se llevó algo, pero el inventario no se entera -
> porque ese "algo" no existe en el inventario.
>
> Ambos salen en Reportes, marcados con una insignia **Préstamo rápido**. Pero
> las filas de texto libre son de **solo lectura** desde Reportes: se
> administran desde Préstamo Rápido.

## Sacar equipo a un evento

Cuando varios equipos salen juntos al mismo lugar y las mismas fechas -una
ceremonia, un congreso, una feria- no registres un préstamo suelto por cada uno.

1. **Préstamo Rápido** → **"Crear salida a evento"**.
2. Llena el encabezado del evento:
   - **Lugar**.
   - **Rango de fechas** - se elige en un calendario, arrastrando del día de
     salida al día de regreso.
   - **Horas**.
   - **Responsable**: nombre y código. También puedes anotar su **Teléfono** y
     su **Correo** (los dos son opcionales).
   - **Expositor**: marca **"Habrá expositor"** y escribe quién es y su
     contacto. Además puedes anotar:
     - **Tipo de archivo de la presentación** - se escribe libremente; la app
       sugiere PowerPoint, PDF, Canva o Video.
     - **Liga del expositor** - por ejemplo, el enlace a su presentación.
     - **Trae USB** - márcalo si el expositor llevará su memoria USB.
   - **Notas**.
3. Agrega los equipos que salen.
4. Guarda.

> **Los datos del expositor necesitan su nombre.** Si llenas el contacto, el
> tipo de presentación, la liga o marcas "Trae USB" pero dejas vacío el nombre,
> la app no guarda y avisa: *"Escribe el nombre del expositor o borra sus
> datos."* Escribe el nombre o borra esos datos para continuar.

Cada equipo del evento queda como un préstamo normal, así que el inventario y
los reportes los siguen viendo correctamente. En **Inventario** aparecen con un
**chip violeta** que dice que salieron con un evento.

El teléfono y correo del responsable, y los datos de la presentación del
expositor, aparecen en el **detalle del evento** y en el **acta impresa**.

## Cerrar un evento

1. Abre el evento desde Préstamo Rápido.
2. Marca lo que regresó.
3. Cierra el evento.

> **¿Y si falta equipo?** El evento se cierra igual: queda como **cerrado con
> faltantes**, y las filas del equipo que no volvió **siguen activas**. Es lo
> correcto: hay material afuera de verdad, y el sistema no debe fingir que
> regresó. Después decides si se recupera o se marca extraviado.

## Encontrar un equipo en el inventario

**Admin** → pestaña **Inventario**. Arriba de la lista hay un buscador y **tres
filtros que se combinan entre sí**:

| Filtro | Para qué |
|---|---|
| **Todas las categorías** | Ver solo laptops, solo proyectores, solo adaptadores |
| **Todos los estados** | Solo prestables, solo inventario, o un estado concreto |
| **Todos los lugares** | Ver el padrón de **un salón o un área**: qué debería estar ahí |

La lista de lugares se arma sola con las ubicaciones que ya existen en tu
inventario: no hay que escribirlas. El buscador también entiende el lugar, además
del nombre y el ID patrimonial.

![Admin: pestaña Inventario con buscador, filtros y conteos por estado](img/admin.png)

*Arriba, el buscador y los tres filtros; debajo, los conteos por estado (Prestables, Disponible, Prestado…). Cada fila muestra si el equipo es **Prestable** o **Solo inventario** y su estado.*

Si un lugar tiene subniveles (por ejemplo **SITE 2 / Anaquel 1**), al elegir
**SITE 2** en el filtro también aparece todo lo que está en sus anaqueles y
niveles. Ver [Lugares con subniveles](#lugares-con-subniveles).

> **Un filtro olvidado se ve igual que un inventario vacío.** Por eso los filtros
> puestos se **marcan en color** y aparece un botón para limpiarlos todos de una
> vez. Si alguien dice que "falta equipo", revisa eso antes que nada.

Toca un equipo para abrir su ficha: arriba salen las tres cosas que uno busca
—**placa, estado y ubicación**— y desde esa misma pantalla se completa toda la
información, sin saltar entre vistas.

## Dar de alta un equipo

1. **Admin** → pestaña **Inventario** → **Nuevo**.
2. Llena la ficha. Los campos que de verdad importan:
   - **Nombre / descripción** - qué es.
   - **Categoría**.
   - **ID patrimonial** - el código de la etiqueta de la UdeG. Es el que lee la
     pistola.
   - **Marca, modelo, número de serie** - cápturalos **con el aparato en la
     mano**. Se leen del chasis. Si no se capturan en ese momento, no los
     captura nadie nunca.
   - **Ubicación**. Si el equipo está en un anaquel o nivel concreto, sepáralo
     con una diagonal: **SITE 2 / Anaquel 1 / Nivel 3**.
   - **Prestable** o **solo inventario**.
   - **A granel** - actívalo si son varias piezas idénticas en una sola fila
     (adaptadores, cables) y pon el **stock**.

## Dar de alta un profesor o un administrador

1. **Admin** → pestaña **Profesores** → **Nuevo**.
2. Nombre y **código UDG**.
3. Si también será administrador: marca la casilla y **define su PIN**.

> Un profesor sin dar de alta **no puede usar el kiosko**. Es la causa número uno
> de "mi código no funciona".

![Admin: pestaña Profesores con el formulario Agregar Profesor y el directorio](img/profesores.png)

***Agregar Profesor** arriba (con la casilla **Hacer administrador**), el buscador y la lista. El botón **Importar desde Excel** está arriba a la derecha.*

## Dar de alta muchos profesores con un Excel

Sirve para cargar o poner al día todo el directorio de un golpe, sin capturar
profesor por profesor.

1. Prepara el Excel con **dos columnas** y los encabezados en la **fila 1**:

   | Código | Nombre completo |
   |---|---|
   | 2958101 | Edgar Iván Aguilar Durán |
   | 2104455 | María López Hernández |

   - Se lee solo la **primera hoja**. Las columnas pueden ir en cualquier orden
     y las demás columnas se ignoran.
   - Da formato de **Texto** a la columna Código antes de pegar los códigos: si
     Excel la trata como número, borra los ceros de adelante.
2. **Admin** → pestaña **Profesores** → **Importar desde Excel**.
3. Elige el archivo. La app muestra un **plan previo ANTES de tocar nada**:
   cuántos profesores son nuevos, a quiénes se les corregiría el nombre (antes →
   después), cuántos no cambian y los avisos (filas sin código o sin nombre,
   códigos repetidos).
4. Si el plan te convence, presiona **Aplicar importación**. Antes de escribir,
   la app crea un **respaldo automático**.

| Regla | Detalle |
|---|---|
| **El código manda** | Un profesor que ya existe se reconoce por su código; solo se actualiza su nombre |
| **Nadie se borra** | Quien no venga en el Excel se queda como está |
| **Los permisos no se tocan** | El Excel no hace a nadie administrador ni le quita el PIN a nadie |
| **Mayúsculas y acentos no cuentan como cambio** | "MARIA LOPEZ" no reemplaza a "María López". La **ñ** sí cuenta: "Peña" corrige a "Pena" |
| **Se puede deshacer** | Configuración → Respaldos → restaurar el respaldo que se creó al aplicar |

## Categorías: prestable vs solo inventario

Este es el concepto que más confusión genera, así que va directo:

| Tipo | Qué pasa |
|---|---|
| **Prestable** | Aparece en el kiosko. Un profesor lo puede pedir. |
| **Solo inventario** | **No** aparece en el kiosko. Existe para llevar el conteo y nada más. |

![Admin: pestaña Categorías con la columna Préstamo](img/categorias.png)

*La columna **Préstamo** dice si la categoría es **Prestable** o **Solo inventario**; tócala para cambiarla.*

Un proyector fijo del salón 12 debe ser *solo inventario*: es de la escuela, se
cuenta en la toma física, pero nadie se lo lleva.

Se decide **por categoría** (todos los de esa categoría) o **por equipo**
(uno solo, como excepción).

- **Por categoría:** Admin → **Categorías** → interruptor **Prestable**.
- **Por equipo:** Admin → Inventario → editar el equipo → casilla **Prestable**.

## Los cuatro estados de un equipo

Todo equipo está siempre en uno de estos cuatro estados. Cambiarlo bien es lo
que mantiene el inventario confiable:

| Estado | Significa | ¿Aparece en el kiosko? | Quién lo pone |
|---|---|---|---|
| `disponible` | Está en el estante, listo para prestarse | Sí, si además es prestable | La app, al devolverse |
| `prestado` | Alguien se lo llevó | No | La app, al confirmar el préstamo |
| `extraviado` | Se buscó y no apareció | No | Tú, a mano |
| `mantenimiento` | Está dañado o en reparación | No | Tú, a mano |

> **`extraviado` y `mantenimiento` los pone una persona, no el sistema.** La app
> nunca va a decidir sola que un equipo se perdió. Si nadie lo marca, el equipo
> se queda `prestado` para siempre y el inventario miente.

## Equipos únicos y equipos a granel

Hay dos formas de tener equipo capturado, y conviene entender la diferencia
antes de dar de alta nada:

| Aspecto | Equipo único | A granel |
|---|---|---|
| **Qué es** | Una laptop, un proyector | 10 adaptadores HDMI idénticos |
| **Cómo se guarda** | Una fila por aparato | **Una sola fila** con un número de stock |
| **Tiene ID patrimonial propio** | Sí | No individualmente |
| **Al prestar** | Cambia de estado a `prestado` | Baja el stock disponible en uno |
| **Se puede rastrear quién tiene cuál** | Sí | No: solo cuántos hay afuera |

**Úsalo a granel cuando las piezas sean intercambiables y no valga la pena
etiquetarlas una por una.** Un cable HDMI no necesita expediente propio.

**No lo uses para nada que Patrimonio etiquete individualmente.** Si tiene su
etiqueta con ID patrimonial, va como equipo único: si no, la toma física no lo
puede escanear.

> Si el stock a granel deja de cuadrar con lo que hay en el estante, cuéntalos a
> mano y corrige el número en la ficha del equipo. Ver
> [el caso completo](#el-equipo-a-granel-dice-que-quedan-menos-de-los-que-hay).

## Ajustes del kiosko

**Admin** → pestaña **Configuración**.

![Admin: pestaña Configuración con Actualizaciones, Reportar un problema, Kiosko y Respaldos](img/configuracion.png)

*De arriba abajo: **Actualizaciones**, **Reportar un problema**, **Kiosko** (las casillas que deciden qué ve el profesor) y **Respaldos**.*

Ahí se decide **qué ve un profesor** cuando entra al kiosko: si se muestra el
catálogo completo, y el resto de ajustes de esa pantalla.

> Si un profesor dice que "no le aparece nada para pedir", revisa esta pantalla
> antes de buscar el problema en el inventario. Un catálogo oculto se ve
> exactamente igual que un inventario vacío.

En esa misma pestaña están los **respaldos** —automáticos y manuales— y la
**restauración**. Ver el capítulo [Respaldos](#respaldos).

Arriba de todo, esa pestaña tiene dos paneles más:

- **Actualizaciones** — la versión instalada y el botón para buscar una nueva. Ver
  [Actualizaciones](#actualizaciones).
- **Reportar un problema** — para contarle al mantenedor qué salió mal, desde la
  app. Ver [Reportar un problema desde la app](#reportar-un-problema-desde-la-app).

## Sacar reportes y guardarlos como PDF

La app prepara el documento y abre el diálogo de impresión de Windows. **No
guarda un PDF por sí sola**: en ese diálogo elige **Microsoft Print to PDF** y
decide el nombre y la carpeta.

### Reporte de préstamos

![Admin: pestaña Reportes con el historial de préstamos y sus filtros](img/reportes.png)

*Filtros de texto, estado, categoría y fechas arriba; el botón **Generar PDF de reportes** prepara el documento para imprimir.*

1. **Admin** → pestaña **Reportes**.
2. Filtra por **fecha**, **estado** o **categoría** y ajusta título, subtítulo,
   columnas y notas.
   - Los filtros aplicados se **marcan visualmente**. Un filtro olvidado esconde
     medio historial sin avisar: si el reporte se ve vacío o corto, revisa los
     filtros antes que nada.
3. Revisa la vista previa → **Generar PDF de reportes** → **Microsoft Print to
   PDF**.

En el reporte verás observaciones de entrega y devolución, y una insignia
**Préstamo rápido** en las filas que vinieron de ahí.

### Inventario completo

1. **Admin** → **Inventario**.
2. Aplica los filtros que quieras y ajusta el bloque **Diseño del PDF de
   inventario**.
3. Revisa la vista previa → **Generar PDF de inventario** → **Microsoft Print to
   PDF**.

El PDF incluye todos los resultados filtrados aunque la vista previa en pantalla
muestre solo las primeras filas. La columna **Ubicación** muestra el lugar asignado
a cada equipo (por ejemplo, **SITE 2 / Anaquel 1**). Si no tiene ubicación asignada,
aparece **-**. La columna **Observaciones** muestra la nota de cada equipo
tanto en la vista previa como en el PDF. Si el equipo no tiene nota, aparece **-**.
Los equipos se ordenan por ID, de menor a mayor.

---

# Importar el Excel de Patrimonio

Sirve para cargar el inventario oficial de la UdeG sin capturar equipo por
equipo.

## Dónde está

**Admin** → pestaña **Toma de inventario** → botón **Importar Patrimonio**.

## Cómo funciona

1. Elige el archivo `.xlsx` oficial.
2. La app muestra un **plan previo ANTES de tocar nada**:
   - cuántos equipos son nuevos,
   - cuántos se actualizarían,
   - cuántos no cambian,
   - qué categorías nuevas aparecerían,
   - avisos importantes.
3. Si el plan te convence, presiona **Aplicar**.
4. Antes de escribir un solo dato, la app crea un **respaldo previo**.

## Las cuatro reglas de la importación

| Regla | Detalle |
|---|---|
| **Nada se sobreescribe a ciegas** | Los equipos que ya existen conservan su nombre, categoría y ubicación |
| **Lo importado NO es prestable** | Todo equipo y categoría nueva entra como *solo inventario* |
| **Activar préstamo es un paso aparte** | Categorías → marcar **Prestable** en lo que sí se presta |
| **Se puede deshacer** | Configuración → Respaldos → restaurar el respaldo manual que se creó al aplicar |

> **"Importé y ahora nadie puede pedir nada."**
>
> No es un error. Es el diseño. El Excel **organiza**; la escuela **decide** qué
> se presta. Ve a Categorías y activa lo que corresponda.

---

# Toma de inventario físico

Sirve para cuadrar **lo que hay en los estantes** contra **lo que dice la app**.

Está en **Admin** → pestaña **Toma de inventario**.

![Toma de inventario: avance de la campaña, área actual y descargas para Patrimonio](img/toma-fisica.png)

*Arriba, el avance de la campaña (revisados, faltan por ver, sin etiqueta). En el centro eliges el área y tocas **Empezar a escanear**; a la derecha, las descargas del Excel para Patrimonio y del CSV para otra computadora.*

## Primero: la pistola dispara sola

No todas las pistolas vienen configuradas de fábrica para mandar `Enter` al
final del disparo. Sin ese `Enter`, el código se queda parado en el campo
esperando a que alguien lo teclee - justo lo que un recorrido con pistola quiere
evitar.

La app lo resuelve **por velocidad**: la pistola escribe el código entero en
milisegundos, una persona no. Si detecta la ráfaga, dispara sola. Si estás
tecleando a mano, sigue esperando tu `Enter`.

> **Traducción:** funciona con la pistola que tengas, salga como salga
> configurada. No hay nada que ajustar en el hardware.

## El recorrido, paso a paso

1. Elige el **área** a contar: entra a un lugar para ver sus subniveles y pulsa
   **"Escanear aquí: …"** cuando estés en el nivel correcto. Puede ser un lugar
   completo (**SITE 2**) o solo una parte (**SITE 2 / Anaquel 1**).
   Ver [Lugares con subniveles](#lugares-con-subniveles).
2. Si es la primera vez o estás entrenando a alguien, activa **"Modo prueba ·
   no guarda nada"**.
3. **"Iniciar campaña nueva"** - esto **reinicia toda el área a pendiente** y
   pide doble confirmación. Hazlo en un momento tranquilo.
4. Antes del primer escaneo, elige **"Buscar código por"**: **"Serie"** busca solo por número de serie y **"ID de Patrimonio"** solo por ID, sin intentar el otro campo. **"Automático"**, seleccionado al abrir el panel, conserva la búsqueda descrita abajo. Puedes cambiarlo durante el recorrido; al elegir, el foco vuelve al campo de escaneo. Los códigos desconocidos conservan el tipo elegido para ligarlos o darlos de alta.
   En **"Estado al capturar"** deja **"Conservar estado actual"** o elige la condición que observas. Ahí aparecen los estados fijos y los personalizados de la escuela.
5. **Escanea equipo por equipo.** Cada disparo da sonido y tarjeta de color:

   | Color | Significa |
   |---|---|
   | Verde - **Nuevo aquí** | Estaba pendiente, ya quedó contado |
   | Azul - **Movido** | Existe, pero su ubicación registrada era otra |
   | Amarillo - **Repetido** | Ya lo escaneaste en esta campaña |

   Puedes escanear (o teclear y dar `Enter`) **la etiqueta de Patrimonio o el
   número de serie** del fabricante. En modo **"Automático"**, la app busca así:

   | Si el código... | La app lo busca como |
   |---|---|
   | Tiene letras | Número de serie |
   | Es solo de números | Primero como ID de Patrimonio y, si no aparece, como número de serie |

   Si lo encontró por el número de serie, la tarjeta dice **"por serie"**.

   > **Si varios equipos tienen el mismo número de serie**, la app avisa y **no
   > marca ninguno**. Escanea la etiqueta de Patrimonio o búscalo a mano.

6. Cada escaneo guarda la revisión, la ubicación y, si lo elegiste, el **estado**. El botón **"Sí está"** hace lo mismo cuando la etiqueta está rota o ilegible.
7. ¿Te equivocaste? Botón **deshacer último escaneo**: restaura la revisión, ubicación y estado anteriores.
8. La columna **"Deberían estar aquí"** lista lo que falta. Cada fila tiene dos
   botones:

   | Botón | Cuándo |
   |---|---|
   | **"Sí está"** | Lo encontraste, pero no se pudo escanear (etiqueta rota o ilegible) |
   | **"No localizada"** | Lo buscaste y **no aparece** |

9. Cuando la columna se vacía, terminaste el área. Exporta el **reporte**.

### Ver o editar observaciones durante la toma

En **"Leídos aquí"** o en la lista de equipos del área, pulsa **"Ver / editar observaciones"** para leer la nota del equipo. Si necesitas cambiarla, escribe la nueva nota y pulsa **"Guardar observaciones"**. Queda guardada de forma permanente en el equipo. Si no quieres cambiarla, pulsa **"Cancelar"**. El escaneo se pausa mientras editas y continúa cuando guardas o cancelas. En **modo prueba** puedes consultar y escribir, pero no guardar observaciones; apágalo antes de guardar la nota.

### Corregir el lugar de un equipo ya escaneado

Si un equipo quedó con el lugar equivocado, en **"Leídos aquí"** pulsa **"Corregir lugar"**, escribe el lugar correcto (los niveles se separan con `/`, por ejemplo `SITE 2 / Anaquel 1`) y pulsa **"Guardar lugar"**. Cambia solo el lugar: la revisión, el estado y las observaciones quedan como estaban. Si no quieres cambiarlo, pulsa **"Cancelar"**. El escaneo se pausa mientras editas y continúa cuando guardas o cancelas. El lugar no puede quedar vacío. En **modo prueba** no se puede guardar el lugar; apágalo antes de corregirlo.

### Lugares con subniveles

El selector muestra **un nivel a la vez**. Pulsa **SITE 2** para entrar, luego
**Anaquel 1** para ver sus niveles. Entrar a un lugar **no inicia el escaneo**.
La ruta de arriba permite volver a cualquier nivel anterior; **"Todos los
lugares"** vuelve al inicio. Para comenzar el recorrido, pulsa
**"Escanear aquí: …"**. También puedes escanear en un nivel que tenga subniveles.

Si hay muchos lugares, usa **"Buscar en este nivel"**. El conteo muestra cuántos
coinciden; la lista tiene desplazamiento propio para no alargar toda la pantalla.
Buscar no cambia la ruta ni inicia un recorrido.

Los lugares guardados tienen un menú **⋯** junto al nombre: **Renombrar**,
**Cambiar de padre…** y **Eliminar lugar…**. El nombre sigue sirviendo solo para
entrar. Puedes abrir el menú con el teclado; **Escape** lo cierra.

**Para cambiar el padre de un lugar existente:**

1. Abre **⋯ → Cambiar de padre…** junto al lugar.
2. En **"Es subnivel de…"**, elige otro lugar existente o **"Sin padre"** para
   dejarlo en el nivel principal.
3. Pulsa **"Ver equipos afectados"**. Revisa la ruta anterior, la nueva y la lista
   de equipos; también se moverán todos los subniveles, conservando sus nombres.
4. Solo **"Confirmar y guardar cambio de padre"** actualiza el inventario.
   **"Cancelar"** no guarda nada. Después de guardar, la selección y los borradores
   de esta sesión siguen la nueva ruta.

Por ejemplo, **Anaquel 1** puede pasar a **SITE 2 / Anaquel 1**. No se combinan
lugares con el mismo nombre en el destino ni se permite poner un lugar dentro de
sí mismo o de sus subniveles.

**Para renombrar:**

1. Abre **⋯ → Renombrar** y escribe **solo el nuevo nombre**, sin `/`.
   El padre se conserva. También puedes corregir únicamente las mayúsculas.
2. Pulsa **"Ver equipos afectados"**: el nombre cambiará en sus rutas y en las de
   todos sus subniveles, sin alterar el resto de los datos.
3. Revisa y pulsa **"Confirmar y guardar nuevo nombre"**. No se aceptan nombres
   vacíos, el mismo nombre sin cambios ni un hermano que ya exista.

**Para eliminar un lugar sin borrar equipos:**

1. Abre **⋯ → Eliminar lugar…** y elige en **"Trasladar equipos y subniveles a…"**
   un destino existente fuera del lugar que vas a quitar. Puede ser su padre.
2. Pulsa **"Ver equipos afectados"**. Los equipos directos pasarán al destino y
   los subniveles conservarán sus nombres debajo de él.
3. Revisa y pulsa **"Confirmar traslado y eliminar lugar"**. **No se elimina
   ningún equipo**, ni sus revisiones, estado u observaciones.

Ejemplo: quitar **SITE 1 / Almacén** y trasladar a **SITE 2** convierte
**SITE 1 / Almacén / Cajón A** en **SITE 2 / Cajón A**. SITE 2 puede tener equipos
propios; si ya existe allí una rama **Cajón A**, el cambio se rechaza para no
combinar lugares. También se rechaza un traslado al padre si un subnivel volvería
a crear la ruta que quieres eliminar: elige otro destino.

En las tres operaciones, **Cancelar** no guarda nada. Los borradores siguen la
nueva ruta; al eliminar un lugar, se descartan los borradores que lo volverían a
crear. Si el inventario cambia desde la vista previa,
vuelve a pulsar **"Ver equipos afectados"** y revisa antes de confirmar otra vez.
La reorganización está desactivada en **modo prueba**. Los lugares que solo son
borradores no se pueden reorganizar: primero deben tener un equipo asignado.

**Para agregar un lugar:**

1. Entra al lugar que lo contiene y pulsa **"+ Agregar subnivel"**. En el inicio,
   usa **"+ Agregar ubicación"** para crear un lugar principal.
2. Escribe **solo el nombre**, por ejemplo **Anaquel 2**, sin diagonales, y pulsa
   **"Agregar"**. La app abre ese nuevo nivel; aún no empieza a escanear.
3. Pulsa **"Escanear aquí: Anaquel 2"** cuando estés listo.

Los lugares nuevos son **borradores mientras este panel siga abierto**. Navegar o
agregarlos no cambia el inventario: el lugar queda guardado al asignárselo a un
equipo durante la toma. En modo prueba no se guarda. Si sales del panel sin
asignarlo, tendrás que agregarlo de nuevo.

Los niveles se guardan separados por una **diagonal** (`/`). Agregar un borrador
no cambia los lugares que ya tenías; renombrar, cambiar el padre o eliminar un
lugar sí actualiza las rutas de sus equipos, únicamente después de confirmar:

- **SITE 2**
- **SITE 2 / Anaquel 1**
- **SITE 2 / Anaquel 1 / Nivel 3**

Qué cubre cada recorrido:

| Si eliges el área... | Cuenta |
|---|---|
| **SITE 2** | Todo SITE 2, **incluidos sus anaqueles y niveles**: la lista, el conteo y lo que queda pendiente al terminar el área |
| **SITE 2 / Anaquel 1** | Solo ese anaquel |

Qué pasa al escanear:

| Situación | Resultado |
|---|---|
| Estás en **SITE 2 / Anaquel 1** y el equipo estaba guardado solo como **SITE 2** | Se actualiza al lugar más preciso. **No** cuenta como movido |
| Estás en **SITE 2** y el equipo estaba guardado en **SITE 2 / Anaquel 1** | Conserva su anaquel. **No** cuenta como movido |
| El equipo estaba en **SITE 2 / Anaquel 1** y lo escaneas en **SITE 2 / Anaquel 2** | Cuenta como **movido** |

No importa si dejas espacios antes o después de la diagonal: la app lo escribe
siempre igual.

> **Solo la diagonal crea subniveles.** Un lugar escrito como **SITE 2 R2 N1**
> no tiene relación con **SITE 2**. Si quieres que cuente dentro de SITE 2,
> corrige la ubicación del equipo a **SITE 2 / R2 / N1** desde su ficha; el menú
> **Renombrar** solo acepta un nombre, no una ruta completa.

## Modo prueba: entrenar sin miedo

El botón **"Modo prueba · no guarda nada"** corre **el recorrido completo**: la
pistola, los tonos, el destello, las tarjetas de color, la detección de
repetidos, el botón de deshacer. Se ve y suena exactamente igual.

La diferencia es que **ninguna escritura llega a la base de datos**, incluido el
estado que elijas al capturar. Mientras está activo aparece un distintivo `Prueba · no se guarda` en la barra superior, y los botones que sí escriben quedan bloqueados con un aviso.

> Es la forma de enseñarle el recorrido a alguien nuevo sin arriesgar el conteo
> real. **Apágalo antes de la campaña de verdad.**

## Alta al vuelo: un código que nadie reclama

Escaneas una etiqueta y la app no reconoce el código. Tienes tres salidas ahí
mismo, sin salir de la toma física:

| Opción | Cuándo usarla |
|---|---|
| **"Es este"** (buscar y ligar) | El equipo **ya está** en la app pero sin etiqueta asignada. Lo buscas por nombre, marca o serie y lo ligas. **Queda ligado para siempre.** |
| **"Agregarlo al inventario"** | Es un equipo nuevo que nunca se capturó. Pide lo mínimo: qué es y su categoría. La etiqueta y la ubicación ya van puestas. |
| **"Editarlo completo"** | Igual que el anterior, pero abre la ficha completa de doce campos con lo que ya escribiste adentro. |

> **Usa "Editarlo completo" cuando el aparato esté en la mano.** La marca, el
> modelo y el número de serie se leen del chasis AHORA.

Junto a estas opciones aparece **"Se guarda como"**, con dos valores: **ID de
Patrimonio** o **Número de serie**. La app ya trae uno elegido según el código
que escaneaste. Revísalo: si se equivocó (por ejemplo, un número de serie hecho
solo de números), cámbialo antes de continuar. Al ligar el código a un equipo o
al darlo de alta, se guarda en el campo que elegiste.

Todo lo que se da de alta así entra como **solo inventario**. La toma física
nunca activa préstamos por su cuenta.

## El reporte que va a Patrimonio

Hay **dos botones y dos archivos**, con los mismos datos y destinos distintos. El
botón dice para quién es cada uno:

| Botón | Archivo | Para qué |
|---|---|---|
| **Descargar Excel para Patrimonio** | `reporte-inventario-<fecha>.xlsx` | **El que se entrega.** Abre directo en Excel |
| **Descargar CSV para otra computadora** | `reporte-inventario-<fecha>.csv` | Solo para juntar el trabajo de dos computadoras |

> **El único error caro acá es entregar el archivo equivocado.** A Patrimonio va el
> **Excel**. El CSV es el que la app usa para sí misma: se sube en *Traer la toma
> física de otra computadora*.

- **Dónde quedan:** `%AppData%\com.p15.prestamos\reportes`
  Es una carpeta **hermana** de `backups`, no está adentro.
- **Columnas:** Id · Descripción · Marca · Modelo · Num Serie · Resguardante ·
  Ubicación · Localizado · Revisado · Revisó · Estado
- **Estado:** muestra la condición guardada para cada equipo con el mismo nombre
  legible que aparece en Inventario, incluso si es un estado personalizado.
- El CSV va con punto y coma y BOM UTF-8 a propósito: así Excel en español lo abre
  en columnas y con los acentos bien.

### La columna "Localizado" tiene TRES estados, no dos

| Valor | Significa |
|---|---|
| `S` | Apareció. Alguien lo escaneó o marcó "Sí está" |
| `N` | Se buscó y **no estaba**. Alguien pulsó "No localizada" |
| *(vacío)* | **Nadie llegó todavía a esa área.** No es una pérdida: es trabajo pendiente |

> **Por qué importa tanto:** una celda vacía y una `N` son cosas distintas. Si se
> confunden, el reporte le afirma a Patrimonio pérdidas que nadie comprobó.
>
> Antes de mandar el reporte, revisa que no queden celdas vacías **de un área que
> sí terminaste**.

## Toma física en dos computadoras

La computadora principal **sigue prestando** mientras una segunda camina el
edificio con la pistola. Al final los dos trabajos se juntan sin que ninguno
pierda nada.

**El punto clave:** el respaldo `.db` NO sirve para devolver el trabajo.

| Qué se pasa | Qué es | Qué hace al entrar | Cuándo se usa |
|---|---|---|---|
| **Respaldo `.db`** | La base completa | **Reemplaza todo** | Una sola vez, al montar la segunda computadora |
| **Reporte `.csv`** | El resultado del recorrido | **Fusiona** | Cada vez que la segunda termina |

Mandar de vuelta la **base** de la segunda computadora borraría todos los
préstamos que la principal registró mientras tanto. Lo que vuelve es el **CSV**,
y ese fusiona.

**Cómo se usa:**

1. **Al montar la segunda computadora:** instala la app y restaura el respaldo
   más nuevo. Queda con el inventario completo.
2. **Durante la campaña:** la segunda recorre, la principal presta.
   **Ninguna de las dos restaura nada.**
3. **Al terminar:** la segunda exporta el reporte. En la principal entras a
   **Admin → Toma de inventario → "Traer la toma física de otra computadora"** y
   eliges el CSV. Ves la vista previa antes de que se escriba nada.

**Qué escribe la fusión:** solo `revisado`, `quién revisó`, `no localizado` y
`ubicación`. La columna `Estado` queda como información del reporte para Patrimonio;
los CSV anteriores sin esa columna siguen funcionando. Los préstamos no comparten
ninguna de esas columnas - por eso las dos computadoras pueden trabajar al mismo
tiempo sin pisarse.

> **Gana el dato más nuevo equipo por equipo**, no archivo por archivo. Traer el
> mismo reporte dos veces no cambia nada, y un reporte viejo no puede pisar un
> recorrido más reciente.

> Los equipos que la segunda computadora dio de **alta al vuelo** no se fusionan
> solos: salen listados aparte para darlos de alta a mano. El reporte no trae la
> categoría, y elegirla automáticamente sería adivinar.

---

# Respaldos

Este es el capítulo que hay que leer aunque no se lea ningún otro.

## En diez segundos

La app se respalda sola cada 12 horas mientras esté abierta, guarda los
respaldos en una carpeta de la computadora, y si conectas esa carpeta a Google
Drive con el correo de la escuela, cada respaldo sube solo. No hay que acordarse
de nada.

## Los tres tipos de respaldo

Todos viven en `%AppData%\com.p15.prestamos\backups\`. Se distinguen por el
nombre del archivo.

| Tipo | Nombre | Quién lo crea | ¿Se borra solo? |
|---|---|---|---|
| **Automático** | `prestamos-auto-<fecha>.db` | La app, cada 12 horas | **Sí.** Se conservan los 20 más recientes |
| **Manual** | `prestamos-backup-<fecha>.db` | Tú, con el botón "Crear respaldo" | **No.** Se quedan hasta que los borres |
| **Pre-restauración** | `prestamos-pre-restore-<fecha>.db` | La app, justo **antes** de restaurar otro encima | **No.** Es la red de seguridad |

La fecha del nombre va en formato `AÑO-MES-DÍA_HORA-MINUTO-SEGUNDO`, así que al
ordenar la carpeta por nombre quedan del más viejo al más nuevo.

> **El pre-restauración es el que salva.** Si alguien restaura un respaldo viejo
> por equivocación y borra el trabajo del día, ese archivo tiene la base tal como
> estaba un segundo antes.

## El respaldo automático

- **Cada 12 horas** de forma predeterminada. Se cambia en **Admin →
  Configuración → Respaldos**: cada 6 horas, cada 12, una vez al día, una vez por
  semana.
- Mientras la app está abierta, revisa **cada 15 minutos** si ya toca. Si toca,
  lo hace en silencio.
- Se conservan los **20 automáticos más recientes**.
- Se puede apagar, pero **no lo apagues**.

> **La app tiene que estar abierta.** No hay ningún servicio corriendo por detrás
> en Windows. Si la computadora está apagada o la app cerrada, no se genera
> respaldo. Si solo abren la app un rato al día, tendrán **un** respaldo al día,
> no dos.

Además de la calendarizada, **cualquier importación del Excel de Patrimonio crea
un respaldo justo antes de aplicar cambios.**

## Conectar los respaldos a Google Drive

Se hace **una sola vez por computadora**, con la cuenta de correo de la escuela.

1. Instala **Google Drive para Escritorio**
   (<https://www.google.com/drive/download/>).
2. Inicia sesión con la **cuenta institucional**, no con una personal.
3. Drive para Escritorio → **Preferencias** → **Mi computadora** → **Agregar
   carpeta**.
4. Elige la carpeta de respaldos: pega `%AppData%\com.p15.prestamos\backups` en
   la barra de dirección del explorador y selecciónala.
5. Marca **sincronizar con Google Drive** y guarda.
6. **Repite el paso 3 con la carpeta de reportes**:
   `%AppData%\com.p15.prestamos\reportes`. Es una carpeta **hermana** de
   `backups`, no está adentro, así que hay que agregarla por separado. Ahí caen
   los reportes de la toma física.

> **Agrega las dos carpetas por separado. NUNCA agregues la carpeta padre
> `%AppData%\com.p15.prestamos`.**
>
> Ahí vive la base de datos viva (`prestamos.db` y sus archivos `-wal` y `-shm`).
> Drive sube archivos enteros sin saber si la app está a la mitad de una
> escritura, y eso **corrompe la base**.

### Dónde encontrar los respaldos en Drive

[drive.google.com](https://drive.google.com) con el correo de la escuela →
sección **Computadoras** en el menú de la izquierda → nombre de la computadora →
carpeta `backups`.

> **Drive es un espejo, no un archivo histórico.** Cuando la app borra un
> respaldo automático viejo (porque ya hay más de 20), Drive también lo borra de
> la nube. Si un respaldo te importa de verdad, créalo **manual** o muévelo a
> otra carpeta de Drive.

> **Sin internet no hay subida.** Drive espera y sube todo cuando vuelve la
> conexión. El respaldo en el disco sí se crea igual.

## Crear un respaldo a mano

1. **Admin** → **Configuración** → sección Respaldos.
2. Botón **"Crear respaldo"**.
3. Con **"Abrir carpeta"** llegas al archivo y lo puedes copiar a una USB.

Hazlo antes de: importar el Excel, actualizar la app, cerrar el ciclo escolar, o
cualquier cosa que te dé nervios.

## Copiar la base a mano, sin la app

1. **Cierra la app.**
2. Win + R → pega `%AppData%\com.p15.prestamos` → Enter.
3. Copia `prestamos.db` a un lugar seguro.

## Restaurar

1. **Admin** → **Configuración** → sección Respaldos.
2. En la tabla, cada respaldo tiene su botón **"Restaurar"**. También está
   **"Importar respaldo"** para traer un `.db` externo (de una USB o descargado
   de Drive).
3. La app revisa el archivo, crea el respaldo de **pre-restauración**,
   sobreescribe la base actual y limpia los archivos auxiliares.
4. **Reinicia la app.**

> **Restaurar reemplaza TODA la base, no la mezcla.** Lo capturado después de la
> fecha de ese respaldo se pierde. Por eso existe el pre-restauración: si te
> equivocaste de archivo, restaura el `prestamos-pre-restore-...` más reciente.

Si eliges un archivo que no es una base de datos, la app lo rechaza limpiamente:
revisa los primeros bytes del archivo antes de tocar nada.

## Dónde vive todo

Todo vive dentro de una sola carpeta de Windows:

`C:\Users\<TUSUARIO>\AppData\Roaming\com.p15.prestamos\`

Donde `<TUSUARIO>` es el nombre de usuario de Windows. Adentro hay esto:

| Archivo o carpeta | Qué es | ¿Se puede borrar? |
|---|---|---|
| `prestamos.db` | **La base de datos.** Todo el historial de préstamos, equipos y profesores | **Nunca** |
| `prestamos.db-wal` | Cache de escritura de la base | **Nunca** |
| `prestamos.db-shm` | Memoria compartida de la base | **Nunca** |
| `backups\` | Todos los respaldos, automáticos y manuales | Solo respaldos viejos que ya no necesites |
| `reportes\` | Los reportes de la toma física, en Excel y en CSV | Sí, una vez entregados a Patrimonio |

**Atajo para llegar:** Win + R → escribe `%AppData%\com.p15.prestamos` → Enter.

> Si borras esa carpeta, **pierdes todo el historial de préstamos.**

---

# Qué hago si…

Este es el capítulo de consulta. Busca tu caso.

## Problemas con personas y códigos

### Un profesor dice que su código no funciona

**Causa casi siempre:** no está dado de alta.

1. Admin → **Profesores** → búscalo por nombre.
2. Si no aparece, dalo de alta: nombre + código UDG.
3. Si sí aparece, verifica que el código esté escrito **exactamente igual** que
   el de su credencial. Un dígito de más o de menos y no entra.

### Olvidé el PIN del administrador

Entra con el código de fábrica `223992647` y el PIN `#admin*p15#`. Ese acceso de
recuperación sigue activo aunque se haya cambiado el PIN. Una vez adentro,
define uno nuevo en Profesores.

### Alguien dejó la sesión de Admin abierta

**No se cierra sola.** La sesión de Admin no tiene temporizador: dura hasta que
alguien pulse **Cerrar sesión admin** o hasta que se cierre la ventana de la app.
Si la computadora se queda encendida con la app abierta, la sesión sigue viva el
fin de semana entero.

Mientras tanto, cualquiera con acceso físico a esa computadora puede administrar
todo: borrar equipos, cambiar PINes, restaurar respaldos.

**Qué hacer:**

1. Cierra la sesión tú, ahora.
2. Si pasa seguido, cierra la **app** completa al terminar el turno, no solo la
   sesión. Es lo único que garantiza que quede cerrada.

> No confundas esto con Préstamo Rápido, que sí vence: su autorización caduca a
> las **8 horas**, y se comprueba al volver a cargar la pantalla.

## Problemas con equipos

### Un equipo no aparece en el kiosko

Tres causas, en orden de frecuencia:

1. **Su categoría (o el equipo) está en modo *solo inventario*.** Ve a
   Categorías y actívalo como **Prestable**. Esta es la causa en 8 de cada 10
   casos, sobre todo después de importar el Excel.
2. **Está prestado, extraviado o en mantenimiento.** Revisa su estado en
   Inventario.
3. **El kiosko tiene oculto el catálogo.** Revisa Admin → Configuración.

### Un equipo volvió pero nadie lo registró

**Admin** → **Inventario** → menú de la fila (los tres puntitos) → **"Forzar devolución"**.

Úsalo cuando el equipo está físicamente ahí pero el sistema lo cree prestado.
Es el caso del profesor que devolvió el HDMI en el mostrador sin pasar por el
kiosko.

### Un equipo no vuelve / se perdió

1. Primero agota la búsqueda real. Un equipo marcado extraviado deja de aparecer
   para préstamo.
2. **Admin** → **Inventario** → menú de la fila (los tres puntitos) → **"Marcar perdido"**.
   También puedes editar el equipo y cambiar su estado a `extraviado`.
3. Anota en las notas del equipo **qué pasó y quién lo tenía**. Dentro de seis
   meses nadie se va a acordar.

### Un equipo se dañó

Edita el equipo y cambia su estado a `mantenimiento`. Deja de aparecer para
préstamo, pero sigue contando en el inventario - que es exactamente lo correcto:
el equipo existe, solo que no se presta.

Cuando vuelva de reparación, regrésalo a `disponible`.

### Se prestó el equipo equivocado

Fuerza la devolución del equipo mal prestado (Inventario → menú de la fila → Forzar
devolución) y registra el préstamo correcto. Deja nota de qué pasó.

### El equipo a granel dice que quedan menos de los que hay

El stock a granel se descuenta al prestar y se suma al devolver. Si el número no
cuadra, casi siempre es porque alguien devolvió sin registrar. Fuerza las
devoluciones pendientes; si aun así no cuadra, edita el equipo y **corrige el
stock a mano** después de contarlos físicamente.

## Problemas con préstamos a alumnos y eventos

### Un préstamo rápido lleva días como "vencido"

`vencido` significa activo por más de 24 horas. No es una alarma automática:
alguien tiene que actuar.

1. Busca el registro en el historial de Préstamo Rápido - ahí está el nombre y
   el código del alumno.
2. Contáctalo.
3. Si el equipo regresa, márcalo **devuelto**. Si no va a regresar, márcalo
   devuelto y marca el equipo como **extraviado** en Inventario, con nota.

### Registré un préstamo rápido por error

Elimínalo desde el historial de Préstamo Rápido. Solo hazlo si de verdad fue un
error de captura; si el préstamo existió y ya se devolvió, márcalo como
**devuelto** en lugar de borrarlo. El historial vale más que la limpieza.

### En Reportes no puedo editar ni borrar una fila de préstamo rápido

Es correcto. Las filas de **texto libre** (equipo escrito a mano, no elegido del
inventario) son de solo lectura desde Reportes, porque no existen en la tabla de
préstamos normales. Se administran desde **Préstamo Rápido**.

### Cerré el evento y faltó equipo

El evento queda como **cerrado con faltantes** y las filas de ese equipo siguen
activas. Es a propósito: hay material afuera.

Desde ahí tienes dos caminos:

- El equipo aparece después → devuélvelo normalmente.
- El equipo no aparece → márcalo **extraviado** en Inventario, con nota de a qué
  evento salió y quién era el responsable.

### No encuentro un evento en el historial

El historial de Préstamo Rápido tiene **filtro por tipo de objeto**. Un evento se
filtra por las categorías de **todo** lo que salió con él, así que sí debería
aparecer al filtrar por cualquiera de esos tipos. Si no aparece, revisa que no
tengas también un filtro de estado activo (por ejemplo, viendo solo `activo`
cuando el evento ya está cerrado).

## Problemas con la pistola y las etiquetas

### La pistola no lee nada

1. Prueba la pistola en el Bloc de notas. ¿Escribe el código ahí? Si no, es la
   pistola o el cable USB, no la app.
2. Si escribe en el Bloc de notas pero no en la app, asegúrate de que la ventana
   de la app esté **enfocada** (haz clic en ella una vez).

### La pistola lee pero no se dispara sola

La app detecta el disparo por **velocidad**. Si estás en un campo de texto y
escribes despacio, espera tu `Enter`. Vuelve a disparar sin tocar el teclado.

### El código se pega al anterior

En el buscador, un código nuevo **reemplaza** al anterior, no lo concatena. Si
ves códigos pegados, es que estás en otro campo: limpia el campo y vuelve a
disparar.

### La etiqueta está rota o ilegible

En la toma física, usa el botón **"Sí está"** en la fila del equipo. Queda
contado como localizado sin necesidad de escanear. Después manda a reetiquetar.

### Escaneé un código que la app no reconoce

Ver *Alta al vuelo* en el capítulo 6. Tienes tres salidas ahí mismo: ligarlo a
un equipo existente, darlo de alta rápido, o abrir la ficha completa. **Si el
aparato está en la mano, usa la ficha completa** y captura marca, modelo y serie.

## Problemas con la importación

### Importé el Excel y ahora nada se puede prestar

Es intencional. Ve a Categorías y marca **Prestable** en lo que corresponda.

### Importé el Excel equivocado

**Admin** → **Configuración** → **Respaldos** → restaura el respaldo manual
que la app creó **justo antes** de aplicar la importación. Reconócelo por su
fecha y hora: es el más cercano al momento en que importaste.

### El plan previo muestra números que no esperaba

**No apliques.** El plan existe precisamente para eso. Revisa que el archivo sea
el correcto y de la fecha correcta. Si el plan dice que va a crear 400
categorías nuevas, algo está mal con el archivo, no con la app.

## Problemas con la app misma

### Windows muestra una pantalla azul "Windows protegió su PC"

Normal. La app no tiene certificado comercial de firma.
**"Más información"** → **"Ejecutar de todas formas"**.

### La app abre en blanco

Una causa posible es que falte o esté dañado **WebView2**. Instálalo o repáralo
desde <https://developer.microsoft.com/microsoft-edge/webview2/> y vuelve a
abrir. Si sigue en blanco, anota la versión y pide soporte: una pantalla en
blanco, por sí sola, no demuestra que la base esté dañada.

### La app se cierra sola al arrancar

No asumas la causa sin revisar el mensaje. Si la app alcanza a abrir, restaura
desde Configuración. Si no abre y necesitas recuperación manual:

1. Cierra la app.
2. Copia **toda** la carpeta `%AppData%\\com.p15.prestamos` a una USB antes de
   tocarla.
3. Conserva el `prestamos.db` actual con otro nombre.
4. Copia un respaldo conocido de `backups\\` y nómbralo `prestamos.db`.
5. Solo después de tener esas copias, retira los archivos `-wal` y `-shm` y
   vuelve a abrir.

### Se apagó la computadora a media captura

Abre la app y verifica el último registro que hiciste. SQLite es resistente a
apagones, pero lo que no se alcanzó a confirmar no está. Vuelve a capturarlo.

### Se borró la carpeta de datos

Si tienes respaldo en `backups\`, en una USB, en otra computadora o en Drive:
restáuralo. Si no hay respaldo en ningún lado, **se perdió**.

## Problemas de dos computadoras

### Trabajé en dos computadoras y perdí datos

Esto pasa cuando las dos capturan y una restaura la base de la otra encima.
Restaurar **reemplaza**.

- Para **relevo completo** (una trabaja, luego la otra): pásate el `.db` y
  respeta *una sola computadora activa a la vez*.
- Para **toma física en paralelo** (las dos trabajan a la vez): la segunda
  devuelve el **CSV**, no el `.db`. El CSV fusiona.

Si ya perdiste datos: restaura el `prestamos-pre-restore-...` más reciente de la
computadora afectada.

### Necesito trabajar en otra computadora unos días (relevo por USB)

Si la computadora de siempre está ocupada o se fue a reparación, puedes trabajar
en otra y luego traerte todo. El método es un **relevo**, como pasarse una
estafeta: la base viaja entera, de ida y de vuelta.

> **Regla no negociable: una sola computadora activa a la vez.** Si las dos
> capturan el mismo día, la última en restaurar borra el trabajo de la otra, y no
> hay forma de recuperarlo salvo el respaldo previo.
>
> Esto **no** aplica a la toma física en paralelo, que es otro procedimiento y sí
> es seguro. Ver [Toma física en dos
> computadoras](#toma-física-en-dos-computadoras).

**Ida — de la computadora de siempre a la prestada:**

1. Instala la app en la otra computadora.
2. En la de siempre: **Admin** → Configuración → **"Crear respaldo"** →
   **"Abrir carpeta"**.
3. Copia el `.db` recién creado a una USB.
4. En la prestada: **Admin** → Configuración → **"Importar respaldo"** y elige
   ese `.db`.
5. Reinicia la app. Ya tiene todo el inventario; trabaja normal.
6. **A partir de aquí, no captures nada en la de siempre.**

**Vuelta — de la prestada a la de siempre:**

7. En la prestada: **"Crear respaldo"** → **"Abrir carpeta"** → copia el `.db` a
   la USB.
8. En la de siempre: **"Importar respaldo"** con ese archivo. Reinicia.
9. La de siempre vuelve a ser la computadora activa. La prestada queda
   desactualizada: **no captures nada más ahí** hasta el siguiente relevo.

> Si las dos computadoras tienen Drive con el correo de la escuela, te saltas la
> USB: el respaldo aparece solo en Drive y lo descargas del otro lado. La regla
> de una sola computadora activa sigue siendo igual de obligatoria.

### Me voy a cambiar de computadora definitivamente

Es el relevo de ida, sin vuelta:

1. En la vieja: **Crear respaldo** → **Abrir carpeta** → copia el `.db` a una
   USB o bájalo de Drive.
2. En la nueva: instala la app, **Importar respaldo**, elige el `.db`, reinicia.
3. Repite la lista de [Dejarla lista para
   trabajar](#paso-3-dejarla-lista-para-trabajar): los respaldos a Drive se
   conectan **por computadora**, no viajan con la base.
4. Desinstala la app de la vieja o déjala claramente marcada como fuera de uso.
   Una segunda computadora con la app "por si acaso" es como termina alguien
   capturando en la equivocada.

## Actualizaciones

**La app se actualiza sola. Ya no hay que bajar el instalador de GitHub.**

Busca una versión nueva al abrir y cada 6 horas mientras está abierta. Cuando
encuentra una, aparece una **tarjeta azul en la pantalla principal**, arriba de
*¿Qué necesitas hacer?*, con la lista de novedades a la vista. En el kiosko,
Préstamo Rápido y Admin no aparece, para no interrumpir un préstamo.

### Cómo actualizo la app

1. **Crea un respaldo manual** y copia ese `.db` fuera de la computadora. Esto no
   cambió: es tu vuelta atrás si algo sale raro.
2. Termina lo que estés haciendo y **cierra los préstamos a medias**. Al final la
   app se cierra para instalar.
3. En la tarjeta de la pantalla principal vas a leer:
   *"Versión X disponible. No se descarga nada hasta que confirmes."*
   Debajo están las novedades que trae, cada una en su etiqueta.
4. Toca **Actualizar ahora…**. La app pide confirmación una vez más y solo
   entonces empieza a descargar; vas viendo los KB que bajan.
5. Cuando termina la descarga avisa que **Windows va a cerrar la aplicación**
   para instalar. Déjala trabajar.
6. Abre la app de nuevo. En la pantalla principal aparece una **tarjeta**
   con la versión anterior, la nueva y lo que cambió; toca **Entendido**.
7. Prueba un inicio de sesión, abre Inventario y confirma que los préstamos
   activos siguen presentes antes de volver a operar.

> **No estás obligado a actualizar en ese momento.** El botón **Más tarde** guarda
> el aviso por lo que queda de la sesión y **no descarga nada**. Actualiza cuando
> no tengas gente esperando en el mostrador.

La base de datos se conserva y las migraciones corren solas.

### Qué versión tengo, y buscar una a mano

Admin → **Configuración** → panel **Actualizaciones**. Ahí dice
**Versión instalada** y hay un botón **Buscar actualizaciones**.

Buscar **no descarga ni instala nada**: solo pregunta si hay algo nuevo. Si no
hay internet o el servidor no responde, el panel lo dice y no pasa nada más; la
app sigue funcionando normal, no necesita red para operar.

### ¿Y si me pasan un instalador por USB?

La app **solo instala actualizaciones firmadas** por el repositorio oficial, así
que nadie puede colarle un archivo falso por el aviso de actualización. Instalar a
mano un `.exe` que te pasaron sigue siendo posible (es lo del capítulo
*Instalar la app*), pero pídele a la persona responsable del sistema que lo baje
de la página oficial de Releases.

### Actualicé y algo se ve raro

Restaura el respaldo que creaste en el paso 1 e informa qué pasó. No sigas
capturando sobre un estado que no entiendes.

---

# Funciones en pruebas

Estas funciones existen en la app pero **todavía no están terminadas**. No las
uses como parte del procedimiento diario.

| Función | Dónde | Estado |
|---|---|---|
| **Acceso desde celular con QR** | Admin → Configuración | Experimento. El panel funciona, pero depende de la red de la escuela y no está garantizado. |
| **Fotos de devolución** | Admin | Experimento. |

Si algo de esto se comporta raro, **no es tu culpa y no rompe nada más**.
Simplemente no lo uses todavía.

---

# Calendario de mantenimiento

| Cada… | Tarea |
|---|---|
| **Diario** | Nada especial. Solo **abre la app**: el respaldo automático necesita que esté abierta para correr. |
| **Semanal** | Revisar préstamos activos muy antiguos. ¿Un equipo prestado hace tres semanas? Persíguelo. |
| **Semanal** | Revisar los `vencido` de Préstamo Rápido. |
| **Mensual** | Exportar el reporte del mes (Reportes → filtrar por mes → Imprimir). |
| **Mensual** | Correr una campaña de toma física **por área**. No intentes todo de una vez. |
| **Antes de importar Excel** | Verificar que haya respaldo reciente. |
| **Trimestral** | Con la app cerrada, copiar la carpeta `%AppData%\com.p15.prestamos\` completa a un USB y guardarla **fuera de la oficina**. |
| **Anual** | Archivar el historial del año. Crear un respaldo manual del cierre - esos nunca se borran solos. |

## Checklist del cierre de ciclo escolar

- [ ] Revisar que no queden préstamos activos de meses anteriores.
- [ ] Perseguir o marcar como `extraviado` lo que no volvió.
- [ ] Cerrar los eventos que sigan abiertos.
- [ ] Exportar el reporte del ciclo completo a PDF y archivarlo.
- [ ] Correr una campaña de toma física de todas las áreas.
- [ ] Crear un **respaldo manual** — esos nunca se borran solos.
- [ ] Copiar ese respaldo a un USB y guardarlo fuera de la oficina.

> El checklist de una computadora nueva está en [Dejarla lista para
> trabajar](#paso-3-dejarla-lista-para-trabajar).

---

# Preguntas rápidas

Las que se responden en una línea, para cuando alguien pregunta de pasada.

**¿Necesito internet?**
No. Todo es local. Solo los respaldos suben a Drive, y eso lo hace Drive.

**¿La app manda datos a algún servidor?**
No. No tiene telemetría ni manda nada a ningún lado. Lo único que puede salir de
la computadora son los respaldos, y solo si tú conectas esa carpeta a Drive.

**¿Sirve en Mac o Linux?**
No hay instalador oficial. Solo Windows 10 y 11.

**¿Puedo tener la app en varias computadoras?**
Sí, pero **cada una tiene su base independiente**. No se sincronizan, ni siquiera
con Drive: Drive sincroniza *archivos de respaldo*, no la base viva.

**¿Se puede usar en una tablet o celular?**
No. Es un programa de escritorio para Windows.

**¿Cuántas personas pueden usarla a la vez?**
Una computadora, una persona a la vez. Varias personas comparten esa
computadora, por turnos.

**¿Se puede recuperar algo borrado por error?**
Si hay un respaldo posterior al dato pero anterior al borrado, sí: restaurándolo.
Si no, no. Por eso el respaldo automático viene activado.

**¿El PIN de fábrica es seguro?**
No. Cámbialo el primer día — y ten presente que la combinación de fábrica sigue
funcionando como acceso de recuperación aunque lo cambies.

**¿Qué pasa si dos personas escanean el mismo equipo en la toma física?**
Nada malo. El segundo disparo sale como **Repetido** en amarillo y no cuenta
doble.

**¿Puedo practicar sin arruinar nada?**
Sí: **"Modo prueba · no guarda nada"** en la toma física corre el recorrido
completo sin escribir en la base.

---

# Glosario

| Palabra | Qué significa aquí |
|---|---|
| **A granel** | Varias piezas idénticas en una sola fila del inventario (10 adaptadores HDMI). Tiene un número de stock. |
| **Campaña** | Una pasada de conteo físico sobre un área. Iniciarla reinicia el área a *pendiente*. |
| **Categoría** | Grupo de equipos (Laptops, Proyectores). Decide de golpe si sus equipos son prestables. |
| **Código UDG** | El número de empleado del profesor. Es su llave para el kiosko. |
| **Extraviado** | Estado de un equipo que se buscó y no apareció. Deja de ofrecerse para préstamo. |
| **Fusionar** | Juntar dos trabajos sin que ninguno borre al otro. Solo el CSV de la toma física fusiona. |
| **ID patrimonial** | El código de la etiqueta oficial de la UdeG. Es el que lee la pistola. |
| **Kiosko** | El modo en el que entra un profesor con solo su código. |
| **PIN** | La contraseña de un administrador. Solo se pide en el modo Admin. |
| **Prestable** | Que aparece en el kiosko y se puede pedir. |
| **Reemplazar** | Poner una base completa encima de otra. Lo que hace *restaurar*. Lo anterior se pierde. |
| **Respaldo** | Una copia congelada de toda la base en un momento dado. Archivo `.db`. |
| **Solo inventario** | Que se cuenta pero no se presta. |
| **Toma física** | El recorrido con pistola para cuadrar estantes contra base de datos. |
| **Vencido** | Préstamo rápido activo por más de 24 horas. |

---

# Dónde está lo demás

## Si necesitas ayuda

Antes de pedir soporte, anota estas cinco cosas. Con eso otra persona puede
ayudarte sin adivinar:

1. La **versión** instalada (Configuración → Actualizaciones).
2. La pantalla y el botón exactos donde ocurrió.
3. El mensaje completo del error; toma una foto si hace falta.
4. Lo último que funcionó y lo último que cambió.
5. La fecha del respaldo más reciente. **No borres ni reemplaces archivos**
   mientras esperas ayuda.

### Reportar un problema desde la app

No hace falta cuenta de GitHub ni saber programar. Admin → **Configuración** →
panel **Reportar un problema** → botón **Escribir un reporte…**. Te pide tres
cosas:

1. **¿Qué querés contarnos?** — *Un problema* o *Una sugerencia*.
2. **Título** — en una línea, qué pasó.
3. **Descripción** — qué estabas haciendo, qué esperabas que pasara y qué pasó en
   su lugar.

Envías y sale *"Gracias, el reporte se envió."* El reporte llega al mantenedor con
lo que escribiste, nada más: **no manda tu base de datos, ni PINes, ni nombres de
profesores**. Cuéntalo tú si hace falta, pero nunca escribas un PIN ahí.

Si la app no abre, entrega esa información a la persona responsable del sistema en
la escuela. Esa persona puede abrir un reporte en
<https://github.com/Leoglez10/app-prestamos-p15/issues> sin adjuntar la base de
datos, PINes ni información personal.

## Videos tutoriales

Hay seis videos que muestran en pantalla lo que este manual explica en texto:

1. Kiosko
2. Configuración
3. Importar Excel de Patrimonio
4. Préstamo Rápido
5. Toma física
6. Respaldos

Índice completo en `VIDEOS_TUTORIALES.md`.

## Documentación

| Documento | Para qué |
|---|---|
| `README.md` | La guía general del proyecto, para cualquier persona |
| `docs/INVENTARIO_PATRIMONIO.md` | Formato de las etiquetas y del Excel de Patrimonio |
| `docs/RELEVO_TOMA_FISICA.md` | Detalle completo de la toma física en dos computadoras |
| `docs/ENGINEERING_HANDBOOK.md` | Para quien vaya a **modificar** el programa |
| `CHANGELOG.md` | Qué cambió en cada versión |

## El programa y sus versiones

- **Instaladores:** <https://github.com/Leoglez10/app-prestamos-p15/releases>
- **Código fuente:** <https://github.com/Leoglez10/app-prestamos-p15>

Cada versión publicada trae su instalador de Windows y una copia de este mismo
manual en PDF. **Descarga siempre el manual de la misma versión que tengas
instalada:** las funciones cambian entre versiones.

Quien reciba el mantenimiento del proyecto debe empezar por
`docs/ENGINEERING_HANDBOOK.md`. El flujo de publicación vive en
`scripts/publish-release.sh`; el personal operativo **no debe crear tags ni
editar versiones a mano**.

---

*Manual generado desde `docs/MANUAL_PERSONAL.md` del repositorio del proyecto.
Si algo en la app no coincide con lo que dice aquí, gana la app - y hay que
corregir el manual.*
