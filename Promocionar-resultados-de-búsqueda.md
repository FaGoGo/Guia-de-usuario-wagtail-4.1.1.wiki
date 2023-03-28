# Esta sección aun esta en desarrollo y es para fines administrativos.





**NOTA:** Los resultados de búsqueda promocionados son una característica opcional de Wagtail. Para obtener detalles sobre cómo habilitarlos en una instalación de Wagtail, consulte [Resultados de búsqueda promocionados](https://docs.wagtail.org/en/stable/reference/contrib/searchpromotions.html#module-wagtail.contrib.search_promotions).

Wagtail le permite promocionar ciertos resultados de búsqueda según la palabra clave o frase ingresada por el usuario al buscar. Esto puede ser particularmente útil cuando los usuarios comúnmente se refieren a partes de su organización por un acrónimo que no es de uso oficial. También es útil si desea dirigir a los usuarios a una página cuando ingresan un determinado término relacionado con la página pero que no está incluido en el texto de la página misma.

Por ejemplo, los desarrolladores de Wagtail pueden usar esta función para dirigir a las personas que buscaron "finanzas" en un sitio web en particular a la página de revisión del presupuesto anual del sitio web . La palabra "finanzas" no se menciona ni en el título ni en el cuerpo de la página de destino, por lo que crearon un resultado de búsqueda promocionado para la palabra "finanzas" que colocó la página de revisión del presupuesto anual en la parte superior de los resultados de búsqueda.

**NOTA:** El resultado promocionado solo funciona si el usuario escribe exactamente la frase para la que lo configuró. Si tiene variaciones de una frase que desea tener en cuenta, debe crear resultados promocionados adicionales.

Para configurar resultados de búsqueda promocionados, vaya a Propiedades > Resultados de búsqueda promocionados desde la barra lateral. La pantalla resultante muestra una lista de palabras clave de búsqueda promocionadas agregadas anteriormente. Puede agregar un resultado promocionado haciendo clic en Agregar nuevo resultado promocionado en la parte superior derecha de la pantalla resultante.