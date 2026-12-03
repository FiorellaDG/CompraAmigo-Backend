# Validacion JWT

Jornada de referencia reportada: 27/11/2026.

JwtRequestFilter obtiene el token
desde la cabecera Authorization.

JwtUtil permite extraer el usuario,
comprobar la firma y validar la expiracion.

Los tokens tienen una duracion configurada
en el codigo de 20 minutos.

Validaciones recomendadas:
- Token valido.
- Token vencido.
- Token con firma incorrecta.
- Solicitud sin token.

Referencias:
JwtRequestFilter.java
JwtUtil.java
