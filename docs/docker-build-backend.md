# Construccion Docker del backend

Jornada de referencia reportada: 28/11/2026.

El Dockerfile utiliza Maven 3.9.6
con Eclipse Temurin Java 21.

La aplicacion se empaqueta mediante:

mvn clean package -DskipTests

El resultado se copia desde target
hacia la imagen de ejecucion.

Comando de verificacion:
docker build -t compraamigo-backend .

El parametro DskipTests omite las pruebas,
por lo que deben ejecutarse por separado.
