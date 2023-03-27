### Acerca de las redirecciones

En el curso de la publicación y anulación de la publicación de páginas, eventualmente necesitará realizar redireccionamientos. Una redirección ayuda a enviar visitantes y motores de búsqueda a una nueva página si su página web deja de estar disponible (404). De esta manera, los visitantes no terminarán en un viaje interrumpido que resulte en una _página no encontrada_.

Wagtail considera dos tipos de configuraciones para una redirección, dependiendo de si Permanece marcado o no:

* Redirección permanente (marcada por defecto)
* Redirección temporal

Para ambas configuraciones de redireccionamiento, el visitante no notará la diferencia cuando visite una página, pero los motores de búsqueda reaccionan a estas dos configuraciones de redireccionamiento de manera diferente. En el caso de una redirección temporal, un motor de búsqueda realiza un seguimiento de su página anterior e indexa la página redirigida. Sin embargo, con una redirección permanente, un motor de búsqueda marca la página anterior como obsoleta y considera la nueva página como un reemplazo.

NOTA: Como práctica recomendada, Wagtail comprueba los redireccionamientos como permanentes de forma predeterminada. Esto es para evitar que se socave su clasificación en los motores de búsqueda.

### Configurar redirecciones

Vaya a **Propiedades > Redireccionamientos** desde la barra lateral para configurar los redireccionamientos. Puede crear una nueva redirección y editar o buscar una existente desde la interfaz de Redirecciones.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Administrar%20redireccionamientos/1%20redirecciones.jpg)

### Añadir redirecciones

Puede crear una nueva redirección haciendo clic en **Añadir redirección** en la parte superior derecha de la interfaz de Redirección. Luego configure **Redirigir desde** a la URL que ya no está disponible en su sitio web. Si su Wagtail es _multisitio_, configure **Desde el sitio** en el sitio web que tiene el URL no disponible.

De forma predeterminada, Wagtail establece una redirección a una redirección _permanente_. Configure su redirección como temporal desmarcando la casilla de verificación **Permanente**.

**Redirigir a una página** le permite redirigir a los visitantes y motores de búsqueda a una nueva página dentro de Wagtail, mientras que el campo **Redirigir cualquier URL** le permite redirigir a un dominio diferente fuera de Wagtail.

### Editar y buscar redireccionamientos

Edite los detalles de una redirección existente haciendo clic en la ruta URL de la redirección que desea configurar en la interfaz de redirección.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Administrar%20redireccionamientos/2%20editar%20redireccionamientos.jpg)

Busque redireccionamientos existentes ingresando su término de búsqueda en la barra de búsqueda. Los resultados se actualizan automáticamente a medida que escribe.

NOTA: Tenga en cuenta que una redirección solo se inicia si no se encuentra la página. No se aplica a las páginas existentes (200), que se resuelve en su sitio.