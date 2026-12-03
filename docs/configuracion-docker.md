# Configuracion Docker

Documentacion retrospectiva del trabajo reportado
el 28/11/2026.

Dockerfile de la rama main:

- Construccion con Maven 3.9.6 y Java 21.
- Empaquetado de la aplicacion en JAR.
- Imagen final Eclipse Temurin 21 JRE Alpine.
- Puerto declarado 8080.
- Ejecucion mediante java -jar app.jar.

La compilacion Docker omite las pruebas mediante -DskipTests.
