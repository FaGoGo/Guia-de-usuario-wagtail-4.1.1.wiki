Wagtail permite que varios usuarios administren contenido en la interfaz de administración. Estos usuarios tienen funciones que determinan los derechos de acceso que pueden ejercer.

NOTA: los roles de usuario en su interfaz de administración pueden ser diferentes a estos porque Wagtail es altamente personalizable. Si este es el caso, comuníquese con su desarrollador web para obtener más detalles.

De forma predeterminada, hay tres roles de usuario:

### Administrador

Un administrador tiene el nivel más alto de acceso a la interfaz de administración y puede realizar todas las acciones en la interfaz de administración. Una tarea común de un administrador es añadir, modificar o eliminar perfiles de usuario. Como administrador, puede añadir, modificar y eliminar usuarios a través de la interfaz de Usuarios. Para acceder a la interfaz de Usuarios, vaya a **Propiedades > Usuarios** desde la barra lateral de Wagtail.

En la interfaz de Usuarios, puede ver todos sus usuarios, sus nombres de usuario, funciones y estado. El estado de un usuario puede ser activo o inactivo. Puede ordenar esta lista por Nombre o Nombre de usuario.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Administrar%20usuarios%20y%20roles/1%20usuarios.jpg)

Seleccione varios usuarios marcando la casilla de verificación a la izquierda de cada fila de usuario, luego use la barra de acción masiva en la parte inferior para realizar una acción en todos los usuarios seleccionados.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/Administrar%20usuarios%20y%20roles/2%20seleccionar%20usuarios.jpg)

Al hacer clic en el nombre de un usuario, se abre su perfil en una pantalla de edición. Desde aquí, puede editar los detalles de ese usuario. También es posible cambiar las contraseñas de los usuarios desde su pantalla de edición, pero vale la pena alentar a sus usuarios a usar el enlace **¿Olvidaste tu contraseña?** en la pantalla de inicio de sesión. ¡Esto debería ahorrarte algo de tiempo!

### Moderador

Un moderador tiene el siguiente nivel de acceso después de un administrador. Un moderador tiene acceso para crear borradores y publicarlos. Sin embargo, un moderador no puede acceder a la sección Propiedades de la interfaz de administración.

### Editor

Un editor tiene el menor nivel de acceso a la interfaz de administración. Un editor solo puede crear borradores pero no publicarlos. Además, como en el caso de un moderador, un editor no puede acceder a la sección Propiedades de la interfaz de administración.