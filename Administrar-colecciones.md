Puede controlar el acceso a conjuntos específicos de imágenes y documentos configurando _colecciones_. De manera predeterminada, todas las imágenes y documentos pertenecen a la _colección raíz_, pero los usuarios con los permisos apropiados pueden crear nuevas colecciones desde la interfaz de Colecciones. Vaya a **Propiedades** > **Colecciones** desde la barra lateral de Wagtail para acceder a la interfaz de Colecciones.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Administrar%20colecciones/1%20colecciones.jpg)

### Añadir una colección

Para crear una colección, haga clic en **Añadir a una colección** desde la interfaz de Colecciones. Luego ingrese un nombre en el campo **Nombre** y seleccione un padre. Haga clic en **Crear** para completar el proceso de creación.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Administrar%20colecciones/2%20a%C3%B1adir%20coleccion.jpg)

### Agregar imágenes o documentos a una colección

Para agregar imágenes a una colección, haga clic en **Imágenes en la barra lateral** de Wagtail y seleccione una colección en el menú desplegable **Colecciones**. Luego haga clic en **Agregar una imagen** y siga las instrucciones en pantalla.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Administrar%20colecciones/3%20seleccionar%20coleccion.jpg)

El proceso de agregar documentos a una colección es similar al de las imágenes. Haga clic en **Documentos** en la barra lateral y seleccione una colección en el menú desplegable **Colecciones**. Luego haga clic en **Agregar un documento** y siga las instrucciones en la pantalla.

Es posible agregar una imagen o documento a una colección mientras los edita. Para hacer esto, haga clic en **Imágenes** o **Documentos** de la barra lateral y seleccione la imagen o el documento que desea agregar a una colección haciendo clic en él. Luego elija una colección del menú desplegable **Colección** en la pantalla de edición.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Administrar%20colecciones/4%20coleccion%20edicion.jpg)

También puede seleccionar una colección como parte de la carga de varias imágenes o documentos.

### Configuración de privacidad

Para establecer permisos para determinar quién puede ver documentos dentro de una colección, vaya a **Propiedades > Colecciones** y seleccione una colección. Luego haga clic en **Privacidad** antes del nombre de la colección.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Administrar%20colecciones/5%20editando%20coleccion.jpg)

Al hacer clic en **Privacidad**, aparece un modal emergente desde el que puede seleccionar el nivel de privacidad de la colección.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Administrar%20colecciones/6%20cambiar%20privacidad.jpg)

Los permisos establecidos en una colección se aplican a esa colección y a todas las colecciones debajo de ella en la jerarquía. Por lo tanto, si hace que la colección raíz sea privada, todos los documentos del sitio se vuelven privados. Los permisos establecidos en otras colecciones solo se aplican a esas colecciones.

NOTA: La configuración de privacidad agregada a una colección solo se aplica a los documentos dentro de la colección. La configuración de privacidad no se aplica a las imágenes.
