El estado de la página tiene que ver con el estado actual de sus páginas. Sus páginas pueden estar en uno de siete estados diferentes. Son los siguientes:

### Borrador

Una página es un _Borrador_ si se creó recientemente y se guardó como _Borrador_. La conclusión principal aquí es que la página es nueva y nunca la has publicado.

Las páginas con estado de borrador solo están disponibles en su interfaz de administración y no en su sitio web en vivo.

### En moderación

Una página asume el estado _En moderación_ si envía una página que nunca ha publicado para moderación.

El contenido de la página está disponible en su sitio web solo si un usuario con los permisos adecuados aprueba la página. Una vez que otro usuario aprueba la página, el estado cambia a _En vivo_. De forma predeterminada, los usuarios [Administrador](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/wiki/Administrar-usuarios-y-roles) y [Moderador](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/wiki/Administrar-usuarios-y-roles) pueden aprobar páginas con moderación.

### Programado

Una página asume el estado _Programado_ cuando la configura para su publicación en una fecha posterior. La página se bloquea hasta su publicación, cuando pasa a ser _En vivo_.

También puede programar la caducidad de una página. Cuando una página caduca, se convierte en _Borrador_.

### En vivo

Una página asume el estado _En vivo_ si la publica. Esto podría ser publicando una página recién creada, ediciones de una página existente, una página copiada o una página con alias.

Puede ver el contenido de una página en vivo en su sitio web.

### En vivo + Borrador

El estado de una página se convierte en _En vivo + Borrador_ si la ha publicado previamente y luego guarda una edición de la página como _borrador_.

En este caso, la versión anterior de la página sigue estando disponible en su sitio web, pero las ediciones realizadas no estarán disponibles en su sitio web. Para que las ediciones estén disponibles en su sitio web, el estado de la página debe ser _En vivo_. Puede lograr esto yendo a la pantalla de edición de la página y publicándola.

### En vivo + (otro estado)

Una página podría asumir el estado de _En vivo + (otro estado)_ si la ha publicado previamente y luego realizar otra acción en la página ya publicada. Por ejemplo, una página se convierte en _En vivo + En moderación_ si la ha publicado en el pasado y luego envía una edición para moderación.