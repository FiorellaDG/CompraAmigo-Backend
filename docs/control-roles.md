# Control de roles del backend

Jornada de referencia reportada: 27/11/2026.

Spring Security controla el acceso
a los recursos de la API.

ProductoController permite consultar productos
a usuarios con rol USER o ADMIN.

La creacion, edicion y eliminacion
de productos requiere el rol ADMIN.

SecurityConfig utiliza BCrypt
para la codificacion de contrasenas.

Validacion recomendada:
comprobar restricciones con ambos roles.

Referencias:
SecurityConfig.java
ProductoController.java
