### Acerca de los flujos de trabajo
Los flujos de trabajo le permiten configurar cómo funciona la moderación en su sitio. Los flujos de trabajo son secuencias de tareas que requieren aprobación antes de completarse. Un flujo de trabajo completo generalmente da como resultado la publicación de una página, según la configuración de su sitio web.

Para acceder a la interfaz de flujo de trabajo, vaya a **Propiedades > Flujos de trabajo** desde la barra lateral.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Flujo%20de%20trabajo/1%20flujo%20de%20trabajo.jpg)

Desde la interfaz de flujo de trabajo, puede ver todos los flujos de trabajo en su sitio y el orden de las tareas en cada uno. Para crear un nuevo flujo de trabajo, haga clic en **Añadir un flujo de trabajo** desde la interfaz de flujo de trabajo.

Además, la interfaz de flujo de trabajo muestra cuántas páginas cubre cada flujo de trabajo. Si hace clic en el número de páginas, puede ver una lista de todas las páginas a las que se aplica un flujo de trabajo.

### Editar flujos de trabajo

En la interfaz de flujo de trabajo, haga clic en el nombre de un flujo de trabajo para editarlo o asignarlo a una parte del árbol de la página.

Haga clic en **Añadir tarea** en **Añadir tareas a su flujo de trabajo** para añadir una tarea. Al añadir una tarea a un flujo de trabajo, puede crear una nueva tarea o reutilizar una existente.

Para cambiar una tarea en el flujo de trabajo, coloque el cursor sobre la tarea en **Añadir tareas a su flujo de trabajo** y seleccione **Elegir otra tarea** de las opciones emergentes.

También puede reordenar las tareas en un flujo de trabajo al pasar el cursor sobre una tarea debajo de **Añadir tareas a su flujo de trabajo** y luego hacer clic en la flecha hacia arriba y hacia abajo.

En **Asignar su flujo de trabajo a las páginas**, puede ver una lista de las páginas asignadas a un flujo de trabajo. Todas las páginas secundarias toman el mismo flujo de trabajo que sus padres. Entonces, si la página raíz de su sitio se asigna a un flujo de trabajo, se convierte en el flujo de trabajo predeterminado. Puede eliminar una página del flujo de trabajo haciendo clic en **Eliminar** a la derecha de cada entrada. Además, puede cambiar la página de una entrada a otra haciendo clic en **Elegir otra página**.

El menú de acciones en la parte inferior le permite guardar sus cambios o deshabilitar el flujo de trabajo. Deshabilitar un flujo de trabajo cancela todas las páginas actualmente en moderación en ese flujo de trabajo y evita que otros lo inicien. Si el flujo de trabajo se deshabilitó previamente, entonces tiene la opción de habilitarlo en el menú de acciones.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Flujo%20de%20trabajo/2%20editando%20flujo%20de%20trabajo.jpg)

### Crear y editar tareas

Para crear una tarea, vaya a **Propiedades > Tareas de flujos de trabajo** desde la barra lateral. Esto lo lleva a la interfaz de Tareas, donde puede ver una lista de las tareas disponibles actualmente y qué flujos de trabajo usan cada tarea. De forma similar a los flujos de trabajo, puede hacer clic en el nombre de una tarea existente para editarla. Para añadir una nueva tarea, haga clic en **Añadir una tarea**.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Flujo%20de%20trabajo/3%20tareas%20de%20flujo%20de%20trabajo.jpg)

Al crear una tarea, si tiene varios tipos de tareas disponibles, se le ofrecen como opciones. De forma predeterminada, solo están disponibles las _tareas de aprobación de grupo_. Al añadir una _tarea de aprobación de grupo_, puede seleccionar uno o varios grupos. Los miembros de cualquiera de estos, así como los administradores, podrán aprobar o rechazar la moderación de esta tarea.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Flujo%20de%20trabajo/4%20nueva%20tarea%20de%20flujo%20de%20trabajo.jpg)

Al editar una tarea, es posible que algunos campos, como el campo de nombre, no se puedan editar. Esto es para garantizar que el historial del flujo de trabajo permanezca consistente. Si necesita cambiar el nombre de una tarea, deshabilite la tarea anterior y cree una nueva con el nombre que necesita. Deshabilitar una tarea hace que cualquier página que esté actualmente en moderación en esa tarea salte a la siguiente tarea.