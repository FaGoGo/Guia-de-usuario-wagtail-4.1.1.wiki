Puede usar la sección Páginas de Wagtail para organizar el contenido de sus sitios web de Wagtail. Es común que un sitio web típico tenga varias páginas web, y las propias páginas web pueden tener varias secciones. Lo mismo es cierto para las páginas de Wagtail. Las páginas de Wagtail pueden tener páginas hijas dentro de ellas. A su vez, estas páginas hijas pueden tener sus propias páginas hijas.

Aunque es raro, también es posible que una sola página de Wagtail sirva el contenido de un sitio web completo.

### Estructura de la sección Páginas

La estructura de un sitio web de Wagtail es como un árbol. En la parte superior de esta estructura en forma de árbol hay una página raíz que se ramifica en varias páginas hijas.

![](https://github.com/FaGoGo/Guia-de-usuario-wagtail-4.1.1/blob/main/1%20P%C3%A1gina.jpg)

### Naturaleza de la relación entre las páginas de Wagtail

Cuando un sitio web toma su contenido de varias páginas de Wagtail, indica que existe una relación padre-hijo entre las páginas. Una página padre de Wagtail contiene una o más páginas hijas. Por ejemplo, en la interfaz de administración de la demostración en la imagen anterior, si hace clic en **Páginas** desde la barra lateral, la barra lateral se extiende para mostrarle la página _¡Bienvenido a tu nuevo sitio Wagtail!_. La página _¡Bienvenido a tu nuevo sitio Wagtail!_ es una página padre. Al hacer clic, lo lleva a su Explorador de página, donde puede ver todas las páginas hijas que contiene.

### Tipos de página

Puede tener diferentes tipos de página disponibles para usar en la interfaz de administración. Los desarrolladores configuran los tipos de página disponibles al crear el sitio.

Tener múltiples tipos de página en su interfaz de administración le permite elegir la estructura que desea que adopte su página. Puede elegir un tipo de página para sus páginas cuando las esté creando.

El tipo de página de una página padre puede diferir del de las páginas hijas que contiene. Por ejemplo, en la interfaz de administración de la demostración en la imagen, el tipo de página de la página _¡Bienvenido a tu nuevo sitio Wagtail!_ es una Home page o página raíz.