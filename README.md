# Tablero de tareas compartido para equipo remoto

## Qué construí

Una aplicación web de un solo archivo HTML (con CSS y JS embebidos, sin frameworks) para que mi equipo de trabajo remoto en Payway gestione tareas en simultáneo desde sus propias conexiones. Incluye alta de tareas con categoría, deadline, owners múltiples, subtareas, tracks de tiempo pegados al autor que los carga, agenda semanal navegable por persona, reporte de tareas vencidas, y un panel de reportes solo-admin (horas por proyecto con gráfico + horas por persona por mes) exportable a PDF. La entregué en dos versiones: una funcional para prueba (backend `window.storage` de Claude) y otra portada a SharePoint List + Microsoft Graph API para producción corporativa.

## Cómo se lo pedí

**Prompt 1 — versión inicial (condensa 4 iteraciones previas de diseño en un solo pedido):**

> Necesito una app web (un solo archivo HTML con CSS y JS embebido, sin frameworks) para que mi equipo de trabajo remoto comparta y actualice una lista de tareas en simultáneo, cada uno desde su propia conexión.
>
> CONTEXTO TÉCNICO
> - Va a correr como artifact dentro de Claude, así que los datos se guardan con la API de almacenamiento persistente (window.storage), usando shared=true para que todos los que abran el mismo artifact vean y editen los mismos datos.
> - Necesito manejo de errores: si window.storage no está disponible (por ejemplo si alguien abre el HTML descargado fuera de Claude), la app tiene que seguir funcionando en modo local para esa sesión, avisando con un banner visible que los cambios no se están compartiendo.
> - Diseño: tema oscuro, tipografía clara, que se vea prolijo y profesional, no un prototipo genérico.
>
> FUNCIONALIDAD PRINCIPAL
> 1. Alta de tareas: un campo de texto + botón "Agregar" (también con Enter).
> 2. Cada tarea tiene: checkbox de completada, deadline editable solo en modo admin, owner editable por cualquiera, campo de problema/inconveniente editable por cualquiera, tracks de tiempo (lista de rangos con inicio+fin agregables con "+", con total de horas), y botón para eliminar.
> 3. Modo admin: un campo de PIN (sin botón, se activa apenas coincide) que habilita la edición del deadline. Aclarar en el código que es restricción de cliente, no seguridad real.
> 4. Nombre de usuario: campo simple para registrar quién agregó cada tarea.
> 5. Formato tabla ordenada por deadline más próximo, sin deadline al final.
>
> SECCIONES ADICIONALES
> 6. "Tareas activas": tabla con no completadas, owner, y total de horas, ordenada por horas descendente.
> 7. "Agenda semanal por Owner": para cada owner una grilla con filas 9-18hs y columnas Lun-Vie de la semana actual con fecha real, marcando cada celda donde el owner tiene un track de tiempo.
>
> COMPORTAMIENTO
> - Actualización en tiempo real, refresco automático para reflejar cambios de otros usuarios, nunca localStorage ni sessionStorage.

**Prompt 2 — dimensionar la variante corporativa:**

> Arma la variante con SharePoint List / Graph API para dimensionar qué implicaría.

**Prompt 3 — sumar reporte y categoría:**

> Agregar un campo con una categoría a la tarea principal. Agregar también un reporte debajo con el listado de las tareas que estén fuera de deadline, con su owner y días de retraso.

**Prompt 4 — corregir el cálculo de horas y navegar semanas históricas:**

> Hay 2 correcciones para hacer. La primera es que las hs acumuladas se cuenten solamente de 9hs a 18 hs, que es el horario laboral del equipo. Otra corrección es poder visualizar cualquiera de las semanas, no solo la actual, sino que se guarde el historial desde la primer tarea grabada.

**Prompt 5 — panel de reportes solo-admin con exportación a PDF:**

> Agregá ahora un botón arriba de todo que se active solo cuando el administrador escriba el PIN correcto, y que lleve a un reporte de cantidad de horas por proyecto, con un gráfico; y también otro reporte para cada owner con la cantidad de horas destinadas a cada tarea por mes, ya sea mes completo o parcializado, que estos reportes sean exportables a PDF.

**Prompt 6 — resolver la atribución de horas cuando cambian los owners:**

> Que una tarea contenga más de un owner, no será lo habitual. Entiendo que también esto puede resolverse si el administrador tiene una opción de agregar owner a una tarea ya establecida. [...] Avancemos con el cambio aunque sea complejo.

**Prompt 7 — port final a SharePoint (después de descartar Power Apps, JSONBin y Copilot por restricciones corporativas):**

> Volviste a complicar todo. Empecemos por generar el archivo html necesario para la variante SharePoint que habíamos hablado tiempo atrás. Una vez que lo tengas, generar los pasos necesarios para que hable con IT de mi empresa y lo agregue a Microsoft App o Graph.

El prompt consolidado (el que hoy usaría desde cero para llegar al resultado final en una sola pasada) está en el archivo `prompt-consolidado.md` del repositorio.

## Qué funciona

**Versión artifact (`tareas-equipo.html`):**
Probada de punta a punta en Claude. Funciona multi-usuario en simultáneo abriendo el link del artifact desde varias sesiones. Cubre alta y edición de tareas, categorías con autocompletado, deadlines solo-admin, owners múltiples con chips solo-admin, subtareas con permisos (admin o cualquiera de los owners), tracks de tiempo con captura automática del autor, cálculo de horas recortado a 9-18 hs, ordenamiento por deadline, tabla de tareas activas, reporte de vencidas con días de retraso, agenda semanal por autor con navegación de todas las semanas del histórico, panel de reportes solo-admin con gráfico de barras SVG y matriz de horas por persona por mes, y exportación a PDF vía el diálogo nativo del navegador.

Se usa entrando al link del artifact desde Claude, escribiendo el nombre corporativo en "Tu nombre", y trabajando directamente sobre la tabla. Para editar owners o deadlines, ingresar el PIN 2468 en el campo admin.

**Versión SharePoint (`tareas-equipo-sharepoint.html`):**
Escrita y validada estructuralmente. Reemplaza `window.storage` por PATCH/POST/DELETE contra Microsoft Graph, con login MSAL contra Entra ID. El bloque `CONFIG` al inicio del script tiene cinco valores a completar antes de publicar (tenantId, clientId, siteHostname, sitePath, listName). Los comentarios documentan el setup completo para IT.

## Qué falta o qué falló

**No pude testear la versión SharePoint en producción.** No tengo permisos para registrar aplicaciones en Entra ID de Payway (paso 1 del setup); requiere ticket a IT con admin consent para permisos Graph. El archivo está listo pero no validado end-to-end contra un tenant real, así que puede haber ajustes finos al primer intento (formato de fechas en Graph, nombres internos de columnas, mapeo de errores).

**El agente me llevó por caminos innecesariamente largos en varios momentos.** Cuando le pregunté cómo compartir el archivo, primero me propuso SharePoint (complejo, IT), después JSONBin (violaba política de privacidad), después Copilot (no aplicaba), antes de reconocer que la solución simple era usar el artifact tal cual. Tuve que redirigirlo explícitamente ("Volviste a complicar todo") para volver al camino directo. Perdí tiempo en esas vueltas.

**Limitaciones conocidas de la app (documentadas en el código):**
- El PIN admin es una restricción de UX, no seguridad real (vive en el fuente del cliente).
- Concurrencia last-write-wins a nivel de campo: dos ediciones del mismo campo de la misma tarea en la misma ventana de polling (5-10 seg) pueden pisarse.
- Los tracks históricos cargados antes de la feature de "autor" quedan sin atribución, bajo el bucket "Sin autor (histórico)" en los reportes.
- El matching de owners es case-insensitive y tolerante a espacios, pero los tildes cuentan: "Silvina Pérez" y "Silvina Perez" son personas distintas para el sistema. Requiere disciplina para escribir el nombre exacto.
- La categoría no requiere modo admin (decisión de diseño para no sobrecargar el flujo — cualquiera puede clasificar).

## Qué aprendí

El prompt final se parece muy poco al inicial. La forma final del pedido emergió del ida y vuelta, no era diseñable de antemano — cuando empecé no sabía que iba a necesitar owners múltiples, ni que las horas debían recortarse al horario laboral, ni que los reportes tenían que atribuir al autor del track y no al owner. Cada iteración modificó mi modelo mental del problema.

Trabajar con un agente no es dictar y recibir: hay que empujarlo de vuelta cuando complica sin necesidad, y ser específica cuando devuelve genéricos. En este proyecto, el agente asumió por default cosas que yo no había explicitado (owner único, horas de 24 hs, sin autor en tracks) — cada asunción se convirtió después en una iteración de corrección. La próxima vez sé qué explicitar de entrada.

Las restricciones organizacionales pesan tanto como las técnicas, y aparecen recién cuando intento poner algo en producción. Descubrí que no podía registrar apps en Entra, que no podía usar servicios externos por política de privacidad, y que las herramientas ya hechas (Lists, Planner) no cubrían features custom críticas — todos hallazgos que no aparecen mientras diseñás, solo cuando intentás desplegar.

Documentar el proceso (no solo el resultado) es lo que muestra qué se entendió. Un README que solo muestra el HTML final esconde el trabajo real de refinamiento; los prompts en orden hacen visible cómo evolucionó el pensamiento.
