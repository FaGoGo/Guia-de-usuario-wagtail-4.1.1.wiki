### Crear nuevas páginas

Para crear una nueva página, haga clic en ... **Acciones** y seleccione la opción **Añadir página hija**. Esto crea una página hija de la sección en la que se encuentra actualmente.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/acciones%20menu.png)

### Editar páginas existentes

Puede acceder a la pantalla de edición de una página existente de tres maneras.

Primero, haciendo clic en ... **Acciones** y luego seleccione la opción Editar del menú desplegable. En segundo lugar, haciendo clic en el título de la página si está accediendo a la página desde el explorador de página o en los resultados de búsqueda. Por último, si está accediendo a la página desde el explorador de página de su principal, puede pasar el cursor sobre la página y luego hacer clic en Editar.

En la pantalla de edición, puede encontrar el título de la página que está editando en la parte superior de la página. Si la página ya está publicada, puede encontrar un enlace a la versión en vivo de la página en la parte superior derecha de la página. Para cambiar el título de la página, haga clic en el campo de título e ingrese un nuevo título.

Mientras está en la pantalla de edición, puede realizar varias acciones, como copiar, mover o eliminar una página. Para realizar cualquiera de estas acciones, haga clic en ... **Acciones** en la parte superior de la pantalla de edición y seleccione la opción correspondiente del menú desplegable.

### Crear y editar comentarios

Para activar el modo de comentarios, haga clic en **Comentarios** en la parte superior de la página de la pantalla de edición. Una vez que el modo de comentarios esta activado, puede crear un nuevo comentario o responder a un comentario pasando el cursor sobre cualquier campo comentable para revelar el icono de agregar comentario.

Si no hay un comentario preexistente en el campo, haga clic en el ícono Agregar comentario para crear un nuevo comentario. Sin embargo, si hay un comentario existente, al hacer clic en el botón de campo o en el comentario se enfoca el hilo de comentarios. Esto le permite agregar nuevas respuestas.

Para comentar el texto dentro del campo de texto enriquecido, resalte el texto y luego haga clic en el icono de agregar comentario para agregar un comentario en línea.

Alternativamente, puede realizar todas estas acciones usando el atajo de comentarios, **Ctrl + Alt** en Windows y **⌘ + Alt + M** en macOS.

Para editar, eliminar o resolver un comentario, haga clic en los tres puntos verticales en la parte superior derecha de un comentario existente y seleccione la opción correspondiente. Al guardar la página después de dejar un comentario o responder a un comentario, se guarda el comentario o la respuesta.

Nota: Por el momento, no es posible comentar campos de tipo InlinePanel y ListBlock.

La flecha a la derecha del ícono de comentarios muestra el panel de comentarios donde puede activar o desactivar las notificaciones por correo electrónico para los comentarios de otros usuarios en la página.

Nota: Siempre recibirá notificaciones por correo electrónico de los hilos en los que participe, a menos que elija desactivar las notificaciones en la configuración de su cuenta de usuario.
Todos los participantes del hilo recibirán una notificación por correo electrónico para los nuevos comentarios, incluso si ya no tienen derechos para editar la página.

### Administrar el historial de la página

Wagtail permite recuperar la versión del contenido que guardó previamente como borrador o publicó. Puede hacerlo pasando el cursor sobre el Explorador de página y haciendo clic en **Más** en las opciones desplegables que muestra. En otras opciones, puede acceder en la pantalla del historial de la página haciendo clic en el ícono **Historial** en la esquina superior derecha al editar una página.

En la pantalla de historial de la página, puede ver todas las acciones realizadas anteriormente en esa página en particular y los usuarios que realizaron las acciones. Además, puede ver la fecha o la hora en que ocurrió la acción.

También puede buscar versiones especificas de su contenido en la pantalla del historial de la página aplicando un filtro.

Si quiere comparar diferentes versiones de borrador, haga clic en **Comparar con versión previa** o **Comparar con versión actual** cuando se posicione sobre el borrador.

Para reemplazar la versión actual del borrador con una versión anterior, coloque el cursor sobre la versión preferida de su borrador en la pantalla del historial de la página y haga clic en **Revisar esta versión**. Luego haga clic en **Reemplazar el borrador actual** ubicado en la parte inferior de la pantalla. Esta acción aparece como una acción _Revertir_ en la pantalla del historial de la página y siempre puede volver para revisarla.

### Flujo de trabajo

Si la página se encuentra actualmente en un flujo de trabajo, puede ver un indicador adicional debajo del título que muestra la tarea de flujo de trabajo actual. Al hacer clic aquí, se muestra más información sobre el progreso de la página a través del flujo de trabajo y cualquier comentario dejado por los revisores.

Si tiene permiso para realizar acciones de moderación, por ejemplo, aprobar o solicitar cambios en la tarea actual. En ese caso, puede ver opciones adicionales en la barra de acción en la parte inferior de la página.

### Copiar páginas

A veces, no es necesario crear una nueva página desde cero. Por ejemplo, puede tener varias páginas que son similares en términos de estructura pero difieren en contenido. En ese caso, puede copiar una página existente y cambiar solo las partes requeridas.

Para copiar una página existente, coloque el cursor sobre una página en un _Explorador de página_, luego haga clic en **Más** y seleccione **Copiar**. Seleccionar **Copiar** del menú desplegable lo lleva a un formulario donde puede ingresar el título y el slug de la copia y también elegir su página principal. Luego obtiene la opción de publicar la copia de inmediato y una opción para marcar la copia como un alias de la página original. Una vez que haya completado el formulario, haga clic en Copiar esta página.

Finalmente, acaba de copiar una página. Ahora puede encontrar su página copiada en el Explorador de página.

### Alias de páginas

Cuando copia una página, tiene la opción de marcarla como un alias. El contenido de una página con alias siempre permanece sincronizado con el original.

Esto es útil cuando desea que una página esté disponible en varios lugares. Sin embargo, ahora debe recordar actualizar esa copia cada vez que modifique la página original. Si marca una copia como un alias, Wagtail automáticamente realiza cambios en la copia cada vez que modifica y publica la página original.

Crear un alias para una página existente es similar a crear una copia. Pase el cursor sobre una página en el explorador de página, haga clic en **Más** y luego seleccione **Copiar**. Si selecciona **Copiar**, accederá al formulario de la página de copia. En el formulario de copia de página, elija otra página como página principal haciendo clic en **Elegir otra página**.

Luego, haga clic en la casilla de verificación **Alias** ​​y haga clic en **Copiar esta página** para completar el alias.

Al finalizar habrás creado una página con alias. Ahora puede encontrar su página con alias en el explorador de página de la página principal.

Si intenta editar la página con alias, recibirá una notificación de que es un alias de otra página. Para editar una página con alias, tiene dos opciones:

* Edite la página original. Esta opción cambia tanto la página original como la página con alias.
* Convierta la página con alias en una página ordinaria, que es una copia de la original. Si elige esta opción, debe realizar cambios manuales en la página con alias para que esté sincronizada con la página original.
