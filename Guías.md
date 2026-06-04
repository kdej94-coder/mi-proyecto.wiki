equisitos Previos
Tener instalado Java Development Kit (JDK) 11 o superior.
(Opcional) Tener instalado Apache Maven si deseas compilar el FAT JAR desde consola.
Instalación y Configuración
Clona este repositorio en tu computadora local:
bash

git clone https://github.com/TU_USUARIO/mi-proyecto.git
Entra a la carpeta del proyecto:
bash

cd mi-proyecto
Ejecución desde Consola
Para correr el programa directamente usando java:

Navega hasta la carpeta src/main/java:
bash

cd src/main/java
Compila todos los archivos:
bash

javac org/imss/interfaces/*.java org/imss/modelos/*.java org/imss/servicios/*.java org/imss/principal/*.java
Ejecuta el sistema principal:
bash

java org.imss.principal.SistemaCitas
(Usuario y contraseña por defecto: admin / 1234)

Compilación como FAT JAR (Ejecutable)
Este proyecto está configurado con Maven para empaquetar todas las clases en un solo archivo .jar portátil.

En la raíz del proyecto (donde está el archivo pom.xml), ejecuta:
bash

mvn clean package
Al terminar, ve a la carpeta generada llamada target/.
Ejecuta el FAT JAR con el siguiente comando:
bash

java -jar sistema-citas-1.0-jar-with-dependencies.jar
El sistema detectará automáticamente si la carpeta db no existe, y la generará en el lugar donde ejecutes el .jar.