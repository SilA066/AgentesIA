# Prompt: Tablero de tareas del equipo — versión consolidada

> Este es el prompt que, con lo aprendido a lo largo de las iteraciones, generaría la aplicación completa en una sola pasada. Reúne los requerimientos funcionales, técnicos y de UX que fueron apareciendo a través del proceso.

---

Necesito una aplicación web para que mi equipo de trabajo remoto comparta y actualice una lista de tareas en simultáneo, cada uno desde su propia conexión y con identidad corporativa real. Va a correr dentro del ecosistema Microsoft de mi empresa: entregame un único archivo HTML (con CSS y JS embebidos, sin frameworks) más las instrucciones de setup que IT necesita para publicarlo.

## Contexto técnico

- **Backend de datos:** una lista de SharePoint del sitio del equipo (una tarea = un ítem de la lista). Cada edición se persiste con un PATCH por campo vía Microsoft Graph API, de modo que dos personas editando tareas distintas no se pisan.
- **Autenticación:** MSAL.js con flujo delegado SPA. El usuario entra con su cuenta corporativa; los permisos efectivos son los que ya tiene sobre la lista. La identidad para atribuir acciones sale de `GET /me` (displayName), no de un campo autodeclarado.
- **Bloque `CONFIG` al inicio del script** con cinco valores que IT o el admin funcional completan antes de publicar: `tenantId`, `clientId`, `siteHostname`, `sitePath`, `listName`. Si están en placeholder, un banner ámbar avisa "configuración pendiente".
- **Hosting:** archivo servido desde Azure Static Web Apps o un Storage Account con "static website" habilitado (SharePoint no ejecuta `.html`, los descarga). La URL final va como Redirect URI del registro de la app en Entra ID.
- **Documentar en los comentarios del código** los pasos de setup para IT: registro en Entra ID (SPA + Single tenant), permiso Graph delegado (`Sites.ReadWrite.All` o alternativa acotada `Sites.Selected` con admin consent), esquema exacto de columnas de la lista, hosting, y llenado del `CONFIG`.

## Diseño

Tema oscuro, tipografía clara (Inter para texto, JetBrains Mono para etiquetas monoespaciadas), formato de lista/tabla (no tarjetas), que se vea prolijo y profesional. Barra de estado superior sticky con chips de sincronización, modo admin y usuario logueado. Banners diferenciados de error (rojo) y advertencia (ámbar).

## Login y sesión

Antes del login, la app muestra solo una caja centrada con el botón "Iniciar sesión con Microsoft". Después del login exitoso, la caja se oculta y aparece la app entera. Si ya hay sesión activa del tenant en el navegador, reconecta silenciosamente sin volver a mostrar la caja. Botón "Cerrar sesión" siempre disponible en los controles.

## Funcionalidad principal — tabla de tareas

Alta con un campo de texto + botón "Agregar" (también con Enter). Cada tarea tiene:

- **Checkbox de completada/pendiente** (tacha el texto cuando está hecha). Editable por cualquiera.
- **Categoría** (texto libre con autocompletado de las categorías ya usadas en otras tareas — evita duplicados por typo). Editable por cualquiera.
- **Deadline** (fecha). Editable **solo en modo admin**. Muestra "vencida hace N días" en rojo cuando corresponde.
- **Owners múltiples** representados como chips con × para quitar, más un input "+ agregar owner" con autocompletado de owners ya usados. Todo el bloque editable **solo en modo admin**. Cuando no hay owners y no es admin, muestra "Sin asignar". Sin admin muestra los chips en modo lectura y un "🔒 solo admin".
- **Subtareas** (checkbox + texto + eliminar) editables por el admin O por cualquiera cuyo displayName corporativo coincida (case-insensitive, trim) con alguno de los owners de esa tarea. El resto las ve en modo lectura. Cada tarea muestra un chip "N/M completadas" arriba de las subtareas. Input "Nueva subtarea…" con Enter para agregar, y borrar el texto al salir del campo la elimina (más natural que apretar ×).
- **Campo de problema/inconveniente** (texto libre). Editable por cualquiera.
- **Tracks de tiempo:** no un solo inicio/fin sino una lista de rangos (inicio + fin como datetime-local) que se pueden agregar con un botón "+ agregar rango". El trabajo se interrumpe y puede cruzar más de un día. **Cada track queda etiquetado en el momento de creación con el `displayName` de quien lo cargó (`by`), y ese autor queda fijo aunque después cambien los owners de la tarea.** En cada fila de track se muestra "por <nombre>" en tipografía chica; si el track viene sin autor (histórico), se muestra "por (sin autor)" en color ámbar.
- **Botón de eliminar la tarea** (× rojo).

**Cálculo de horas de una tarea:** suma **solo el tiempo dentro del horario laboral 9–18 hs de cada día**. Si un track empieza a las 8:30 y termina a las 12:00, cuenta 3 horas. Si un track cruza medianoche o abarca varios días, se recorta día por día. Rangos totalmente fuera de 9–18 dan cero pero no rompen el cálculo. Mostrar el total como badge verde arriba de los tracks (o "0 h" gris si no hay).

**Ordenamiento:** por deadline más próximo primero, tareas sin deadline al final, y como desempate el orden de creación.

## Modo admin

Un campo de PIN (sin botón de confirmación, se activa apenas el valor coincide) habilita: asignar deadlines, asignar owners y acceder al panel de reportes. El chip "admin: ON" se prende en ámbar cuando está activo. **Dejar comentado en el código que esto es una restricción de UX, no seguridad real** — el PIN vive en el fuente del cliente. La versión seria sería chequear pertenencia a un grupo de Entra ID.

## Secciones adicionales debajo de la tabla principal

### 1. Tareas activas
Solo tareas no completadas, ordenadas por horas acumuladas de mayor a menor. Columnas: Tarea, Categoría (badge), Owner(s) unidos por coma, Subtareas (N/M), Horas acumuladas (en horario laboral). Se recalcula sola.

### 2. Tareas fuera de deadline
Solo tareas no completadas con deadline vencido. Columnas: Tarea, Categoría, Owner(s), Deadline (formato DD/MM/YYYY), Días de retraso (badge rojo). Ordenadas por más atrasadas primero. Si no hay ninguna, mostrar "Sin tareas fuera de deadline. 🎉".

### 3. Agenda semanal por persona
- Un bloque por cada **autor** distinto (agrupado por `track.by`, no por owner de la tarea — la agenda muestra cuándo cada persona efectivamente trabajó).
- Filas: franjas horarias de 9 a 18 hs (bloques de una hora).
- Columnas: Lunes a Viernes con la fecha real de cada día. La columna del día actual se resalta.
- Cada celda se marca en azul si esa persona tiene un track de tiempo que cae en esa franja de ese día, mostrando el nombre de la tarea.
- **Navegación de semanas:** botones "← Anterior", "Semana actual", "Siguiente →" y label con el rango de fechas mostrado ("Semana del DD/MM al DD/MM (esta semana)"). Debe poder ver cualquier semana del histórico (los tracks ya tienen fechas reales guardadas, así que solo se cambia el filtro). La posición no se persiste ni se sincroniza entre usuarios.

## Panel de reportes (solo admin)

Un botón "📊 Ver reportes" en la barra superior, grisado hasta que se activa el PIN. Abre un overlay a pantalla completa (cerrable con "Cerrar" o Escape). Contiene:

### Horas por proyecto
Agrupa el total de horas laborales por categoría (tareas sin categoría se agrupan bajo "Sin categoría"). Gráfico de barras horizontales en SVG nativo (sin librerías) + tabla debajo con proyecto, cantidad de tareas y horas totales, con fila de totales.

### Horas por persona y mes
Un bloque por cada autor de tracks. Matriz con filas = tareas donde tuvo horas cargadas, columnas = solo los meses que tuvieron actividad, celdas = horas de esa tarea en ese mes. Totales por mes al pie, totales por tarea al costado, gran total en la esquina. Los tracks que cruzan meses se reparten correctamente. Tracks sin autor (histórico) van a un bucket "Sin autor (histórico)".

Aclarar visualmente que las horas se atribuyen **a quien cargó cada rango**, no al owner de la tarea (para que reasignaciones no distorsionen el histórico).

### Exportar a PDF
Un botón "Exportar a PDF" que dispara `window.print()`. Un `@media print` en el CSS oculta todo lo que no es reporte (statusbar, banners, botones de control), adapta colores para papel (fondo blanco, texto negro), y aplica `page-break-inside: avoid` en cada bloque para que no se parta una tabla al medio. El usuario elige "Guardar como PDF" en el diálogo nativo — sin librerías externas, funciona offline y en todos los navegadores modernos.

## Comportamiento

- **Autoguardado:** cada cambio se persiste inmediatamente vía PATCH a Graph. Sin botón de "guardar". El chip "sharepoint · sync" verde confirma la conexión.
- **Actualización optimista:** el cambio se aplica primero en la UI y después en el backend. Si la API falla, se muestra el error en un banner rojo y se recarga el estado real desde SharePoint para que la UI no quede con datos fantasma.
- **Refresco automático:** polling cada 10 segundos para reflejar cambios de otros usuarios. Se pausa mientras el usuario tiene el foco en un input (para no pisar una edición en curso), excepto en el campo del PIN.
- **Sin `localStorage` ni `sessionStorage`** para datos de negocio. MSAL sí usa sessionStorage para su propio caché de tokens (parte de su funcionamiento normal).
- **Backfill defensivo** al leer datos: si vienen tareas del formato viejo (`owner` como string en lugar de `owners` array, tracks sin `by`), migrarlas al vuelo sin romper.

## Restricciones

- Un solo archivo `.html`, sin build step, sin frameworks (ni React, ni Vue, ni jQuery). MSAL se carga desde CDN oficial de Microsoft.
- El HTML no debe depender de que el usuario haga nada especial más allá de abrir la URL y loguearse. No hay comandos que ejecutar, no hay software que instalar.
- Todo el estado del cliente que sea necesario recordar entre sesiones (posición de navegación, PIN, etc.) se decide por diseño si vale la pena o no — por default: solo tokens de MSAL persisten, el resto es efímero.

## Entregables

1. El archivo HTML funcional.
2. Los comentarios del código deben incluir el paso a paso de setup para que IT pueda tomar el archivo y publicarlo sin necesidad de más contexto.
3. Documentar en el mismo comentario las limitaciones conocidas: el PIN no es seguridad real, la concurrencia es last-write-wins a nivel de campo (dos ediciones del mismo campo de la misma tarea en la misma ventana de polling pueden pisarse), el matching de owners es case-insensitive pero los tildes cuentan, y las horas históricas se atribuyen al autor de cada track sin importar cambios posteriores de owner.

---

## Notas sobre el proceso

Este prompt condensa un recorrido iterativo real de aproximadamente 15 vueltas donde fueron apareciendo:

- La necesidad de multi-usuario (que motivó pasar de un HTML autónomo a un backend real).
- La restricción de que el PIN no es seguridad real (que motivó documentarlo explícitamente).
- El descubrimiento de que el archivo HTML no puede vivir en SharePoint (que motivó el hosting estático separado).
- El descubrimiento de que las herramientas ya hechas (Lists, Planner) resolvían el 80% en 10 minutos pero perdían las funcionalidades custom (que motivó decidir explícitamente por el HTML custom a pesar del costo de setup).
- La necesidad de recortar horas al horario laboral (que motivó descomponer los tracks día por día).
- La necesidad de owners múltiples (que reveló que la atribución de horas debía moverse del owner de la tarea al autor de cada track).
- La necesidad de reportes exportables (que motivó el uso de `window.print` en lugar de librerías externas de PDF).

Documentar el recorrido, no solo el resultado, es parte del ejercicio de comprensión de la lógica agéntica: la app final no es lo que se pediría al principio, sino lo que se pediría después de haber probado, fallado, corregido y refinado el mental model del problema.
