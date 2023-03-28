Un usuario de Wagtail puede estar activo o inactivo. Un usuario está activo si tiene los permisos adecuados para iniciar sesión y realizar cualquier acción en la interfaz de administración.

El estado de un usuario determina si ese usuario todavía tiene el permiso correcto para realizar cualquier acción en la interfaz de administración. Wagtail prevé dos estados: activo e inactivo.

### Estado activo
Un usuario está activo si tiene el permiso adecuado para iniciar sesión en la interfaz de administración y realizar una acción. Esta acción podría ser tan simple como hacer un borrador.

### Estado inactivo
Cuando un usuario pierde el acceso a la interfaz de administración, se vuelve inactivo. Cambiar el estado de un usuario de activo a inactivo es uno de los derechos reservados exclusivamente a un Administrador.

Hacer que un usuario esté inactivo es una alternativa a eliminarlo. Esto se debe a que si elimina un usuario, perderá todos los registros o el historial de todas las acciones que dicho usuario haya realizado en el pasado. Esto podría causar algunos inconvenientes. Al hacer que dichos usuarios estén inactivos, les niega el acceso a la interfaz de administración y conserva los registros de sus acciones mientras estaban activos.