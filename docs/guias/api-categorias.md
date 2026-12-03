# documentar servicio de categorias

Jornada de referencia reportada: 28/11/2026

Registro retrospectivo basado en el codigo disponible.

GET /api/categorias.
Consulta disponible para USER y ADMIN.
POST /api/categoria.
Registro restringido a ADMIN.
CategoriaController utiliza CategoriaService.
Validar nombres vacios y duplicados.
