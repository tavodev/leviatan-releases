# Cambios

Los cambios relevantes de cada versión de Leviatán. El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones siguen el [versionado semántico](https://semver.org/lang/es/). Ver «Publicar una versión» en [`docs/desarrollo.md`](docs/desarrollo.md).

`./scripts/release.sh` mueve la sección «Sin publicar» a la versión nueva. Si está vacía, la genera a partir de los commits desde la versión anterior, agrupados por su gitmoji.

## [Sin publicar]

## [0.18.0] - 2026-12-30

### Interfaz

- El Leviatán emerge al entrar en la bienvenida y se sumerge al salir. Al abrir un repositorio solo aparece si la carga supera los 400 ms. Las ayudas muestran solo el texto.
- Las corrientes entre el equipo y la nube indican la dirección de Push, Pull y Fetch. Al clonar, la ventana principal muestra el progreso de Git y permite cancelar.
- El grafo muestra cómo se conectan los commits, cambian las ramas y se integran los cambios con merge, rebase y cherry-pick. Al deshacer, invierte el recorrido cuando conoce el origen.
- En «Tus cambios», el icono del archivo viaja hacia el contador al prepararlo y vuelve al retirarlo. Los avisos de stash apilan o separan documentos y el editor de conflictos atenúa las líneas descartadas. Las animaciones respetan «Reducir movimiento».
- La cabecera del diff vuelve a ocupar una sola fila: los nombres de los botones ya no se parten en vertical ni desalinean los iconos.
- El detalle de un commit muestra las líneas añadidas y quitadas de cada archivo. Si a todos les pasó lo mismo, la letra de estado no se repite en cada fila.
- Los commits repetidos por un rebase o una rama de respaldo se ven más apagados, y su ayuda dice de cuál son copia.
- Los stashes llevan su etiqueta en el grafo también con la columna de referencias oculta.
- «Mostrar los commits de las pull requests fusionadas» deja la barra y queda en el menú «Vista» del grafo y en «Visualización».
- Todos los botones de la barra tienen su comando de menú: «Mostrar detalle del commit» (`⌥⌘I`), «Buscar en el grafo» (`⌘F`) e «Investigar historial». Cuentas y Git pasan al menú de la app, «Organizar repositorios…» a «Archivo» y la paleta y «Me toca a mí» a «Navegar».
- Las carpetas de ramas se abren con un triángulo a la izquierda, como en el Finder.
- Stash dice por qué está desactivado, y «Avisos» no muestra un cero.
- La barra del repositorio tiene tres grupos y destaca una sola acción, con su número: Pull si hay commits por traer y, si no, Push si los hay por enviar. Antes destacaba Push aunque el remoto fuera a rechazarlo.
- Fetch pasa a ser un botón más, con la hora del último en su ayuda. La tarjeta de la rama dice «3 por traer · 2 por enviar» en lugar de «Divergente».
- Los avatares con iniciales son neutros y llevan el color del carril solo en el borde: una persona se ve igual en el grafo y en el detalle.
- Menú «Repositorio» nuevo en la barra de menús, con commit, fetch, pull, push, ramas y stash. Antes estaban en «Visualización». «Nueva rama» abre la misma hoja que el botón de la barra.
- El historial vuelve a escribir el día cuando la fila anterior es de otro, para que una hora suelta no parezca de una fecha que no es.
- Una fusión con conflictos dice cuántos se resolvieron en lugar de mostrar la lista `# Conflicts:` de Git.
- La rama actual al día indica cuándo se consultó el remoto por última vez.
- «Sin etiquetas» y las demás secciones vacías de la barra lateral ya no parecen contenido de la sección anterior.

## [0.17.0] - 2026-12-29

### Interfaz

- El panel de commit agrupa los archivos por carpeta: la ruta se escribe una vez, sigue a la vista al desplazarse y tiene su casilla. Cada archivo ocupa una línea con el icono de su tipo y sus líneas añadidas y quitadas.
- Dos botones junto al filtro cambian entre carpetas y una sola lista, y la app recuerda la elección.
- La cabecera, el mensaje y el botón del commit ocupan menos. Con un filtro, la casilla de seleccionar todo marca solo lo que se ve.
- La barra lateral es más compacta: la rama actual ocupa una línea, las filas son más bajas y los números y las flechas comparten una columna. Carpetas, ramas, PR, etiquetas y stashes llevan su icono.
- Cada rama local muestra el número de su PR abierta, y el filtro encuentra una PR también por su rama.
- Las ramas remotas que no están en una carpeta empiezan resumidas, con un botón que muestra las demás.
- El historial es más limpio: sin franjas ni degradado, el color queda en las líneas, los nodos y las etiquetas. Las filas son más bajas y el texto empieza junto al grafo, que solo se ensancha si al bajar aparecen más carriles.
- La fecha se escribe una vez, en el primer commit de cada día, y en los demás solo la hora. Sustituye a los encabezados por día.
- El número de la PR y «N commits» son texto sin recuadro, y las fusiones ya no llevan icono. Con un solo remoto, las etiquetas de sus ramas no repiten su nombre.
- Los botones que solo tenían icono muestran también su nombre cuando hay espacio.

## [0.16.0] - 2026-12-26

### Novedades

- `⌘F` busca en el historial sin salir del grafo: lo que coincide queda encendido y el resto se atenúa. **Commits** mira mensajes, autores y hashes; **Código** encuentra los commits que añaden o quitan un texto. Busca en todo el historial, también en lo que aún no está cargado, y respeta las ramas ocultas o aisladas. `Intro` y `⇧Intro` (o `⌘G` y `⇧⌘G`) recorren los resultados.
- Guardar en stash solo algunos archivos: la hoja **Guardar en stash…** los lista con una casilla y el menú de cada archivo la abre con ese archivo marcado. Lo que no se elige se queda como estaba, también lo ya marcado para el commit. Funciona con archivos nuevos, borrados y renombrados.
- Si un hook detiene un commit o un push, se muestra cuál ha sido y lo que ha escrito. **Confirmar sin hooks** o **Push sin hooks** repite la operación una sola vez con `--no-verify`.
- **Absorber cambios…** reparte lo que has corregido entre los commits de la rama a los que pertenece, sin commits de arreglo ni rebase a mano. Antes de hacerlo muestra a qué commit va cada fragmento, y se puede dejar fuera cualquiera. Se deshace en un paso.
- **Ramas apiladas**: el rebase mueve también las ramas intermedias, y la hoja dice cuáles y permite dejarlas. Si reescribes una rama con otras encima, un aviso ofrece **Reapilar ramas…**, que las lleva a la versión nueva y avisa de las que chocarían. **Push de la pila…** publica juntas las que cambiaron, sin pisar un remoto con commits que no tienes. La PR de una rama apilada propone como destino la de debajo.
- Deshacer también un rebase interactivo que termina sin pausas.
- **Me toca a mí** (`⇧⌘M` o la bandeja junto a las pestañas) reúne lo que espera algo de ti en todas tus cuentas de GitHub y GitLab, esté o no clonado el repositorio: revisiones que te piden, tus solicitudes con cambios pedidos, conflictos o CI con fallos, las que ya puedes fusionar y lo que tienes asignado. Si el repositorio está en este Mac, se abre en la app; si no, en el navegador. **Avisarme de lo nuevo** activa las notificaciones de macOS.

### Interfaz

- Cada archivo de «Tus cambios» aparece una sola vez, con una casilla: lo marcado entra en el próximo commit. También se marcan carpetas, bloques y líneas sueltas del diff. Las casillas son el índice de Git, así que coinciden con lo que prepares en la terminal. Sustituyen a las listas «Sin preparar» y «Preparados» y al arrastre entre ellas.
- El espacio Cambios desaparece: todo se revisa desde Historial. El diff ocupa el centro, con los archivos al lado, y **‹ Historial** o `Escape` vuelven al grafo donde estaba. **Mostrar el grafo** los pone uno encima del otro.
- La ventana tiene dos filas: pestañas, avisos y cuenta arriba; Historial, Issues, búsqueda y acciones de Git debajo. Push dice cuántos commits envía. Deshacer, las variantes de Pull, aplicar el último stash y Terminal pasan al menú «…». La barra ya no se personaliza.
- Cada pull request fusionada ocupa una sola fila del historial, con un botón que muestra sus commits en su sitio. **Mostrar los commits de las pull requests fusionadas** los muestra todos.
- El historial lleva un encabezado por día y las ramas y etiquetas van delante del título. La columna de referencias y los encabezados de columna empiezan ocultos; se recuperan en las opciones del grafo.
- El detalle de una fusión lista los commits que trajo.
- La barra lateral tiene texto y filas más grandes y menos niveles: una carpeta con una sola rama o un remoto único ya no añaden otro, y las secciones vacías se resumen en una línea.
- La tarjeta de la rama actual dice en palabras cómo está respecto al remoto y ofrece **Publicar** si la rama solo existe en este Mac.
- Los issues se filtran desde un panel con casillas: varias etiquetas y responsables a la vez, con el recuento de cada opción. Las etiquetas con prefijo (`prioridad:`, `tipo:`) tienen su propia sección.
- La lista de issues se agrupa en secciones plegables por prioridad, otra familia de etiquetas o responsable, y se ordena también por prioridad, comentarios o título. El orden y la agrupación se recuerdan.
- La búsqueda de issues no distingue acentos y mira también etiquetas y responsables. `Intro` abre el resultado y `⌥↑` / `⌥↓` cambian de issue desde la ficha.
- Cada fila muestra hasta dos etiquetas y, con el clic derecho, filtra por ellas, copia el enlace o abre el issue en el navegador.

## [0.15.0] - 2026-12-22

### Interfaz

- Los cambios de carril del grafo se dibujan como un tramo horizontal en la fila del commit y una esquina redondeada, en lugar de una curva en S.
- Al dejar el puntero sobre un nodo o una etiqueta de rama, su recorrido queda encendido, desde la punta hasta donde se separó, y el resto se atenúa. Se desactiva en las opciones de presentación del grafo («Resaltar la rama bajo el puntero»).
- El historial separa con una línea hoy, ayer, cada día de la última semana y cada mes anterior. La columna Cuándo muestra la hora, «Ayer», el día de la semana o la fecha en lugar del tiempo relativo, y la ayuda da la fecha completa.
- Las solicitudes abiertas muestran el estado de su CI (✓ correcta, ✕ con fallos, ● en curso) en la etiqueta de la rama del grafo y en la barra lateral. Se lee con una sola consulta y, mientras haya alguna en curso y la app esté activa, se repite cada minuto hasta 30 veces.
- Colores propios en tema claro y oscuro: barra, paneles, pestañas, grafo, texto y campos tienen cada uno su nivel, y el grafo lleva un degradado fijo. Los colores de Git en claro se oscurecen ligeramente para leerse sobre las nuevas superficies.
- La barra de herramientas muestra todas las acciones de Git, con el nombre bajo el símbolo cuando hay ancho. «Aplicar» sustituye al icono sin nombre de Pop. Si habías personalizado la barra, vuelve a su disposición por defecto.
- Historial, Cambios, Issues y el detalle del commit pasan al final de la fila de pestañas, y la tarjeta de la rama actual de la barra lateral sirve para cambiar de rama. Hay una fila menos sobre el grafo.
- «Tus cambios» se revisa sin salir del historial: el grafo sigue a la vista y los archivos y el formulario de commit aparecen en el panel derecho. El espacio Cambios se conserva como modo de revisión a toda la altura.
- El diff de un archivo se abre debajo del grafo. El divisor se arrastra, un botón lo amplía a toda la altura y la aplicación recuerda ambas cosas.
- Un repositorio limpio se abre en su commit más reciente y, al confirmar el último cambio, queda seleccionado el commit nuevo.
- El grafo destaca la rama actual: su línea es más gruesa y sus filas llevan una banda de color más intensa. Las demás ramas tienen una banda más suave de su propio color.
- Los nodos muestran al autor. Si varios commits seguidos de una rama son de la misma persona, solo el primero lleva su avatar.
- Los commits que aún no están en el remoto se marcan con «Por publicar».
- La descripción del commit aparece en gris detrás del asunto cuando hay sitio.
- Las etiquetas de ramas y stashes van rellenas con el color de su rama, y «Tus cambios» resume los archivos con símbolos y números.
- Las filas del historial son más compactas y la columna Autor empieza oculta. Se puede volver a mostrar en Ajustes › Grafo; la ayuda emergente del commit también indica autor y fecha.

### Correcciones

- La línea punteada ya no entra en el círculo de «Tus cambios» ni en el de los stashes, y la línea entre la etiqueta y el commit no cambia de grosor.

## [0.14.0] - 2026-12-21

### Novedades

- La ficha de un issue muestra sus comentarios de GitHub o GitLab, hasta los 100 primeros. Son de solo lectura: para responder se abre el navegador.
- La lista de issues se filtra con un clic: «Todos», «Míos» (los asignados a tu cuenta) y «Con rama» (los que ya tienen una rama local), cada uno con su recuento.
- Un único botón destacado propone el siguiente paso de cada issue: crear la rama, cambiar a ella o crear la solicitud que lo cierra.

### Interfaz

- Issues se ha rediseñado. Cada fila ocupa menos y muestra el tiempo transcurrido, las etiquetas, los comentarios, la rama y el responsable.
- La rama, las solicitudes, los responsables, las etiquetas, las tareas y las fechas de un issue están siempre a la vista, al lado del texto o bajo el título en ventanas estrechas.
- Al entrar en Issues, las flechas recorren la lista. `⌘F` busca y `Escape` sale primero del modo lectura.
- En la descripción y los comentarios se puede seleccionar texto de varios párrafos seguidos, y las tablas se ajustan al ancho disponible.
- El código en línea del Markdown se muestra sobre un fondo tenue y ya no parece un enlace.

### Rendimiento

- Abrir issues largos y pasar de uno a otro ya no congela la app. El texto se prepara en segundo plano y solo se dibuja lo que está cerca de la pantalla.
- Los textos traducidos de la interfaz se leen de un formato más rápido.

### Seguridad

- Los enlaces de la descripción y los comentarios de un issue solo se abren si son web o de correo.

## [0.13.0] - 2026-12-15

### Rendimiento

- Los diffs largos ya no pueden congelar la app al desplazarse. Cada fila tiene una altura calculada de antemano y solo se dibuja lo que está cerca de la pantalla. En diffs de miles de líneas, los saltos con la búsqueda o el minimapa son varias veces más rápidos.
- Las listas largas (issues, comparación de ramas, historial, blame, tags, stashes, ramas, limpieza de ramas, plan de rebase, conflictos y reflog, entre otras) abren y se desplazan con fluidez con miles de elementos, sin riesgo de congelarse.
- La vista previa Markdown de un archivo con miles de bloques aparece en menos de medio segundo y usa una fracción de la memoria. El resto del documento se prepara en segundo plano, con un indicador al final.

### Interfaz

- En las listas, los títulos, rutas y mensajes muy largos se recortan a una o dos líneas. El texto completo aparece en la ayuda emergente o en el detalle.
- La hoja de clonado y el acceso rápido a repositorios mantienen fija arriba la cabecera de cada sección.
- El editor de conflictos dibuja el texto de cada lado y de la base con el mismo motor que el editor, así que cambian ligeramente los cortes de línea y el espaciado.
- Con el ajuste de líneas activado, el diff decide dónde partir las líneas largas y muestra los tabuladores como cuatro espacios.

### Correcciones

- Al cambiar de repositorio, la detección de cambios vuelve a leer siempre qué archivos ignora Git, en lugar de quedarse con una lectura pendiente del repositorio anterior.

## [0.12.1] - 2026-12-03

### Correcciones

- Conservar el marco de la ventana al cerrarla y abrirla

## [0.12.0] - 2026-12-02

### Novedades

- Los cambios en archivos Markdown se pueden leer en una vista previa renderizada, con acceso al diff unificado.

### Interfaz

- Historial, Cambios e Issues reorganizan sus controles y dan más espacio al contenido. En ventanas estrechas, el detalle del commit se abre sobre el grafo y el grafo conserva su posición.
- Las pestañas de repositorio ocupan su propia fila y muestran el nombre completo. Si no caben, la fila se puede desplazar horizontalmente.
- Ajustes agrupa sus categorías en una barra lateral. Las hojas de fusión, restablecimiento y recuperación de commits explican el alcance de cada acción antes de ejecutarla.

### Rendimiento

- El grafo construye sus filas más rápido y calcula el resaltado del primer padre solo para el tramo visible.
- Refrescar repositorios grandes requiere menos trabajo de Git. Si el repositorio está limpio o solo hay archivos sin seguimiento, no calcula los recuentos de líneas.
- Los diffs grandes se analizan más rápido. La vista previa de una PR limita la lectura del parche al primer megabyte y conserva la lista completa de archivos.
- Confirmar un descarte masivo ya no recorre toda la lista por cada archivo. Los cambios se siguen validando antes de descartarlos y las rutas se pasan literalmente a Git.

### Correcciones

- «Fetch All» sigue con los demás remotos aunque falle uno y al final informa qué remoto tuvo problemas.
- La preparación parcial de un diff conserva las terminaciones CRLF y las marcas Unicode combinantes al principio de una línea.

## [0.11.4] - 2026-11-29

### Novedades

- La fila «Tus cambios» del grafo tiene un botón «Guardar todo en stash» para guardar en un paso todos los cambios locales.

### Seguridad

- Antes de leer un repositorio, Leviatán revisa su configuración local (ayudantes de credenciales, `sshCommand`, filtros, `textconv`, `gpg.program`…). Si encuentra entradas que podrían ejecutar comandos, pide confirmación y no lee nada hasta que la des. Git nunca usa `core.fsmonitor`, el protocolo `ext::` ni diffs externos.
- Las peticiones a GitHub, GitLab y OAuth ya no guardan respuestas en caché ni cookies, y solo siguen redirecciones dentro del mismo servidor.
- Guardar un token en el Llavero lo actualiza en su sitio: un fallo a mitad ya no puede dejar la cuenta sin token.

### Correcciones

- Clonar, fetch, pull y push ya no se cortan a los 5 minutos en repositorios grandes: solo se detienen tras 5 minutos sin ninguna salida. Pull muestra su progreso.
- Si un listado de la cuenta llega incompleto, la hoja de clonado lo indica.
- Los datos guardados que esta versión no sabe leer (por ejemplo, de una versión más nueva) se conservan en lugar de borrarse.

## [0.11.3] - 2026-11-20

### Interfaz

- Al entrar en Cambios se abre el diff del último archivo que estabas revisando o, si no lo hay, el del primero. Con el diff cerrado, el resumen indica cuántos archivos quedan por revisar y permite volver al último.
- «Guardar en stash…» está a la vista en Cambios y explica cómo recuperar después lo guardado.

### Rendimiento

- Leviatán ocupa menos memoria en reposo: ya no conserva la captura de la ventana que macOS hacía en cada arranque para restaurarla. La ventana sigue abriéndose con su tamaño y posición, pero si cierras la app en pantalla completa ya no vuelve en pantalla completa.
- Tras un pull, un merge o un rebase ya no se leen enteros los archivos sin seguimiento solo para comprobar si quedan cambios.
- Los diffs de un stash y de la comparación entre commits tienen el mismo tope de 8 MB que el resto, y un binario dentro de un stash ya no se carga como texto.
- Los archivos de Git LFS respetan los límites de tamaño en la vista previa, la expansión de contexto, Quick Look y el diff externo; por encima de 64 MB, estos dos últimos avisan de que el archivo es demasiado grande.
- Saltar a una rama o etiqueta muy antigua carga como mucho 100 000 commits. Más allá, el commit se muestra en el panel sin fila en el grafo.
- Los resultados de «Investigar historia» y el diff abierto en un panel de stash o de PR se liberan al cerrarlos.

### Correcciones

- La app ya no se queda bloqueada con el procesador al máximo al abrir ciertos diffs: los parches de hasta 200 líneas y las listas cortas de hojas, menús, paneles, issues y conflictos se dibujan enteros.
- Mostrar u ocultar el minimapa del diff ya no puede dejar el diff recalculándose sin fin.
- La lista de issues conserva su posición al desplazarse.

## [0.11.2] - 2026-11-18

### Correcciones

- Antes de fusionar una PR/MR con comentarios de línea pendientes, Leviatán permite volver a la revisión o confirmar cuántos borradores locales se descartarán tras la fusión.
- Las revisiones de GitLab interrumpidas conservan los comentarios pendientes. El reintento omite los que GitLab ya recibió y permite resolver un envío de resultado incierto.
- Cambios detecta ediciones en archivos como `Cargo.lock` y `poetry.lock` respetando las reglas de exclusión del repositorio.
- Al actualizar Issues, la lista y la selección siguen visibles. Si falla la recarga, se muestra la hora de la última actualización correcta y se puede reintentar.

## [0.11.1] - 2026-11-17

### Correcciones

- Adapta la barra de issues al ancho de la columna

## [0.11.0] - 2026-11-16

### Novedades

- Revisión pendiente: «Añadir a la revisión» guarda comentarios de línea como borradores, que se envían juntos al comentar, aprobar o pedir cambios en la PR/MR.
- En la vista lado a lado se puede comentar también la línea anterior de un cambio, no solo la nueva.
- Los hilos escritos en líneas de contexto ampliado aparecen bajo su línea al desplegarlas, y en GitLab esas líneas admiten comentarios.
- Las PR de GitHub muestran más de 100 hilos de revisión.

### Interfaz

- En Issues, la lista pasa a la barra lateral con su búsqueda, filtros, orden y el botón Actualizar, y el detalle ocupa el centro. Desaparece la banda superior propia; Escape sigue volviendo al historial. Con la barra lateral oculta, la lista vuelve a la columna de detalle.

## [0.10.0] - 2026-11-14

### Interfaz

- Fetch, Pull y Push animan su icono mientras trabajan y lo confirman al terminar. Los contadores cambian con una transición, el segmento elegido se desliza y los archivos entran y salen de «Sin preparar» y «Preparados» con movimiento. «Reducir movimiento» lo desactiva.
- Los avisos distinguen éxito, información, advertencia y error con color e icono propios, y un fallo ya no se presenta como una advertencia.
- Las etiquetas de issues muestran el color que tienen en GitHub o GitLab.
- Los menús contextuales, el menú «⋯», la barra de menús y la paleta de comandos muestran un icono por acción, el mismo en todos ellos.
- El historial identifica a cada autor con un disco de iniciales y un color propio. Los carriles del grafo son más vivos en modo claro.
- El editor de rebase muestra icono y color por acción; los botones del editor de conflictos indican de qué lado toman el cambio.
- La bienvenida ofrece abrir, clonar y crear como tarjetas, y los estados vacíos llevan ilustración.
- Un archivo se puede preparar o retirar arrastrándolo a la otra sección.
- La barra de herramientas se adapta en tres pasos al ancho disponible.
- El leviatán de las animaciones de progreso, de la bienvenida y de las ayudas es ahora el personaje del icono: más grande y detallado, con cresta, escamas, cola en espiral, parpadeo y espuma al cruzar la superficie.

### Correcciones

- «Pull» ya no se muestra cortado en la barra de herramientas, y la barra deja de desbordar en el ancho mínimo de la ventana.
- En Cambios, el nombre del archivo tiene prioridad sobre la carpeta y deja de truncarse sin necesidad.
- El logotipo de los archivos Swift se dibuja correctamente.

## [0.9.2] - 2026-11-11

### Interfaz

- El historial, el panel de referencias, la barra de herramientas y el detalle del commit mejoran su jerarquía y aprovechan mejor el espacio. La rama activa resulta más visible.
- Los archivos muestran iconos de sus lenguajes y se incorporan iconos para repositorios y navegación.
- Las ayudas de los controles son más legibles, se animan con Leviatán y evitan solaparse con la ayuda del botón de commit.
- Ajustes y las hojas comparten la jerarquía visual de la ventana principal: secciones separadas por líneas, cabeceras compactas y botones con tamaños y estilos comunes.
- Las hojas de gestión, creación y recuperación separan el contenido de su barra de acciones. Los formularios largos permiten desplazarse sin perder los botones y conservan las etiquetas de sus campos.
- Merge, creación de PR/MR, clonación y sincronización usan el mismo marco. Ajustes mantiene visibles sus seis pestañas al ancho mínimo.

### Correcciones

- La ventana principal conserva su tamaño y posición.
- El repositorio muestra el historial cuando no hay cambios pendientes.
- La detección de cambios remotos también funciona en segundo plano.

## [0.9.1] - 2026-11-09

### Interfaz

- Historial, Cambios e Issues comparten una tipografía, colores y controles más uniformes, con menos tarjetas y separaciones más claras.
- La ventana gana espacio para el contenido: el selector de espacio y la rama actual pasan a la barra de herramientas, junto al estado compacto del repositorio. Los filtros del grafo se integran en la cabecera de columnas.
- En Cambios, la barra lateral reúne los archivos y el compositor de commits, y el diff aprovecha el centro de la ventana. Si se oculta la barra lateral, los archivos vuelven al panel de detalle.
- El botón de commit explica qué falta al pulsarlo; las acciones sobre líneas del diff aparecen cuando hay una selección. Aprobar destaca como acción principal cuando la cuenta puede revisar.
- Deshacer y Rehacer siguen visibles en la barra de herramientas. Las acciones de rama y stash se pueden recuperar desde «Personalizar barra de herramientas».

## [0.9.0] - 2026-11-09

### Novedades

- Soporte de Git LFS: estado de cada archivo (puntero, descargado o extraído), diff con el contenido real o el aviso «sin descargar», descargas de todo o de archivos concretos y bloqueos desde el menú del archivo. Sin `git-lfs` instalado, Leviatán lo indica sin errores.
- Firma de commits y tags con la configuración GPG o SSH que ya tienes, también en merge, revert, cherry-pick y rebase. El detalle de commits y tags muestra si la firma está verificada, y Ajustes de Git permite activar la firma global o por repositorio. Los errores de clave o de agente se explican con claridad.
- Submódulos: sincronizar sus URL, registrar el commit actual de un submódulo en el repositorio padre, ver los commits entre el puntero anterior y el nuevo en el diff y resolver conflictos de submódulo eligiendo un lado.

### Colaboración

- Comentarios de review en una línea o un rango del diff de una PR o MR, con respuestas y hilos que se pueden resolver o reabrir, en GitHub y GitLab.
- Desde el detalle de un issue se puede crear una rama con su número y título; la PR creada desde esa rama propone «Closes #n». El issue muestra también sus PR vinculadas.
- Antes de un push, un force push o una fusión, Leviatán lee las reglas de protección de la rama (rulesets y protección clásica de GitHub, ramas protegidas de GitLab) y avisa sin bloquear cuando el servidor probablemente rechazará la operación. El panel de fusión lista las aprobaciones y los checks exigidos. Sin permiso para leer reglas no se muestra nada.

### Interfaz

- El filtro de referencias se enfoca con ⌥⌘L; ⌥⌘F queda para abrir el repositorio en Finder.

## [0.8.2] - 2026-11-06

### Interfaz

- La sección de issues conserva las tarjetas de lista, título, descripción y metadatos, con filtros agrupados y una cabecera más clara.
- Los detalles se pueden plegar, se muestran por defecto en ventanas amplias y el modo de lectura permite concentrarse en el contenido del issue.
- Las descripciones aprovechan mejor el ancho disponible y mantienen una tipografía compacta.

### Correcciones

- Los comentarios HTML de las descripciones se ocultan sin alterar los ejemplos de código, los enlaces ni el énfasis del Markdown.
- Se eliminan los huecos que dejaban los comentarios HTML ocultos antes de la descripción.
- Actualizar los issues conserva la lista visible y su selección.

## [0.8.1] - 2026-11-05

### Interfaz

- Rediseña la hoja de Actividad con tarjetas, estado visible y salida de error destacada
- Rediseña la hoja de operación fallida con icono, salida de git destacada y botones al estilo macOS

### Correcciones

- Quita el chevrón duplicado de las secciones y permite abrir las carpetas de ramas
- Quita el progreso de git de los mensajes de error para que se vea la causa

## [0.8.0] - 2026-11-04

### Novedades

- Permite ampliar toda la interfaz con una escala persistente (#242)

### Interfaz

- Separa Historial y Cambios y simplifica el contexto del repositorio (#239)
- Mejora la legibilidad y la navegación de la barra lateral

### Correcciones

- Muestra códigos gitmoji como emojis en el historial

## [0.7.0] - 2026-10-29

### Novedades

- Se pueden inspeccionar los archivos modificados y sus diffs en otros worktrees desde el historial.

### Mejoras

- Se mejora la legibilidad de los filtros, formularios, paneles de issues, resolución de conflictos y avisos.
- Se conservan la búsqueda, la visibilidad y las pausas al alternar paneles.

### Correcciones

- El inspector evita recortar su contenido en ventanas estrechas.
- La ventana de Ajustes recuerda su tamaño y muestra correctamente el cursor en los controles interactivos.

## [0.6.0] - 2026-10-28

### Novedades

- La pestaña CI permite consultar los pipelines de GitLab, sus trabajos y logs, y cancelar o volver a ejecutar procesos de CI desde Leviatán.
- Las filas WIP de la copia de trabajo y de los worktrees aparecen junto a su commit base en el grafo.
- Al pulsar una etiqueta se selecciona y revela su commit. El historial también incluye los commits alcanzables desde etiquetas.

### Rendimiento

- La carga de páginas del historial precarga bloques y reutiliza el trabajo de Git; los refrescos automáticos comparten y reutilizan las consultas de worktrees.
- Los cambios en las filas WIP reutilizan los carriles del grafo ya calculados.
- Los cálculos de presentación y búsqueda de diffs se cancelan al cambiar de archivo, y las líneas demasiado largas se descartan antes de copiarlas completas para comparar palabras.
- El editor de conflictos deja de recomponer el archivo completo al escribir o navegar entre bloques.

### Correcciones

- Los diffs de más de 8 MiB se detienen antes de parsearse y muestran un aviso para abrir el archivo en un editor externo, evitando un consumo excesivo de memoria.

## [0.5.0] - 2026-10-21

### Novedades

- La pestaña CI de las pull requests de GitHub permite seguir las ejecuciones de GitHub Actions, consultar sus trabajos y pasos, y leer sus logs dentro de Leviatán. Los estados se actualizan automáticamente y los logs aparecen cuando GitHub los publica.

### Mejoras

- La pantalla sin repositorios abiertos muestra accesos a los grupos y a los repositorios recientes, con sus colores y pertenencia a grupos. También permite volver a abrir el grupo activo tras cerrar su última pestaña.
- El desplazamiento es más fluido en listas grandes de archivos de la copia de trabajo, commits, stashes y pull requests.

### Correcciones

- La clonación por SSH usa el alias configurado para la cuenta elegida. Se puede guardar un alias por cuenta desde Ajustes o al clonar; el remoto del repositorio conserva ese alias para las operaciones posteriores.
- Se corrigen bloqueos al mostrar el detalle de un commit y al cerrar el registro de actividad.

## [0.4.0] - 2026-10-14

### Novedades

- Los grupos de repositorios funcionan como espacios de trabajo: cada grupo recuerda sus pestañas y la pestaña activa. Se puede cambiar de grupo desde la barra de pestañas o con ⌥⌘0…⌥⌘9, y crear uno a partir de las pestañas abiertas.
- Se puede asignar un color a cada grupo y a la pestaña de cada repositorio.

### Mejoras

- El espacio de issues facilita la búsqueda y la lectura con tarjetas rediseñadas, mejor contraste y menos elementos decorativos.
- La barra de pestañas deja más espacio al mostrar Repositorios como icono y la cuenta en la tarjeta lateral.

### Correcciones

- Se puede volver al historial desde una vista de issues vacía.
- Se evita un bucle de cálculo de alturas en el panel de carpetas.

## [0.3.0] - 2026-10-09

### Novedades

- Al abrir una carpeta que no es un repositorio Git, Leviatán propone inicializar uno en ella.

## [0.2.2] - 2026-10-09

### Correcciones

- La app deja de congelarse al mostrar la descripción de un issue.

## [0.2.1] - 2026-10-08

### Novedades

- Ajustes › General › Actualizaciones muestra cuándo buscó la app actualizaciones por última vez.

## [0.2.0] - 2026-10-08

### Novedades

- Actualizaciones automáticas con Sparkle: Leviatán busca versiones nuevas una vez al día, comprueba su firma (EdDSA y Developer ID), las instala y se relanza.
- «Buscar actualizaciones…» en el menú de la app.
- Sección «Actualizaciones» en Ajustes › General: búsqueda automática, descarga e instalación automáticas y versión instalada.

### Correcciones

- El panel de contexto deja de anidar una lista perezosa por carpeta dentro de la suya.

## [0.1.0] - 2026-10-07

Primera versión empaquetada: firmada con Developer ID, notarizada y distribuida a mano, sin actualizador. Incluye el grafo de historia, el panel de contexto con diff y blame, ramas, stashes, etiquetas, rebase interactivo, editor de conflictos, varias cuentas de GitHub y GitLab, revisión de pull requests e issues.
