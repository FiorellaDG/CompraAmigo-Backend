# Documentacion final de la API

Jornada de referencia reportada: 29/11/2026.

Endpoints identificados:

POST /api/authenticate
GET /api/productos
GET /api/producto/{id}
POST /api/producto
PUT /api/producto
DELETE /api/producto/{id}

La autenticacion devuelve JWT,
identificador del usuario y roles.

El listado admite filtros opcionales
por nombre, categoria y rango de precios.

Referencias:
AuthController.java
ProductoController.java

Registro documental basado en el codigo actual.
No representa nuevas pruebas ejecutadas.
