**Manual de Información Técnica del Sistema.**

En esta sección se indica las cuestiones técnicas del sistema para el Administrador de Sistemas y/o el personal de Soporte de Sistemas.

CARACTERÍSTICAS DEL SERVIDOR
Para el funcionamiento óptimo del Sistema no se requiere de grandes configuraciones en hardware, ya que java no consume demasiados recursos del equipo, se recomienda un servidor con las siguientes características:
*	Procesador Intel XEON  E-2124 3.3GHz.
*	Sistema Operativo Windows Server 2012 o superior
*	Memoria RAM 32 GB
*	Disco duro 1 TB

SERVIDOR
Se deberá crear una carpeta en la que se copiaran los archivos del sistema de Gestión de clientes.
Se deberá dar permisos de acceso a esta carpeta a los usuarios de la empresa
Se deberá crear un archivo .bat con el siguiente contenido:
Java –jar GestionClientes.jar
Se deberá crear un acceso directo a este archivo .bat, para ejecutar el sistema.


LINKS DE DESCARGA
Información para la creación de la Base de Datos CLIENTES en MySQL, utilizando MySQL Workbench. Utilizaremos la versión MySQL community Server (GPL).
Link para su descarga desde la página oficial.
https://dev.mysql.com/downloads/
Desde este link se podrá realizar la descarga del:
*	Motor de la base de datos MySQL
*	Banco de trabajo de MySQL (Administrar la base de datos desde una interfaz gráfica)
*	Conector ODBC de MySQL.
*	Driver de MySQL

En caso de tener algún problema con las actualizaciones de Java, se deberá utilizar el siguiente link.
https://www.oracle.com/technetwork/java/javaee/downloads/jdk8-downloads-2133151.html
Se deberá descargar el instalador de 64 bits.


NOTA: Es muy importante que al momento de instalar el motor de base de datos de MySQL, se tenga cuidado al crear el usuario root, se deberá memorizar la contraseña del usuario root, esta contraseña la asigna la persona que esté realizando la instalación.
Se recomienda no trabajar con el usuario root, es preferible que una vez instalado el motor de la base de datos se registre  otro usuario con derechos suficientes para poder operar la base de datos.

CREACIÓN DE TABLAS DE LA BASE DE DATOS
Se deberá ejecutar el contenido del scrip Clientes.sql, que se incluye en el paquete de la solución desde MySQL Workbench


ESTACIONES DE TRABAJO
Se recomienda que las estaciones de trabajo cuentes con el sistema operativo Windows 7 profesional o superior, se recomienda Windows 10 profesional.
En las estaciones de trabajo se deberá asignar la unidad de red, previamente creada en el servidor, y se deberá crear el acceso directo al sistema.

