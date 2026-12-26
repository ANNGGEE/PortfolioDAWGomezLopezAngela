# Índice de trabajos - UD4: Tomcat
## Trabajos de la unidad: 
### 1. **Tomcat: Investigación y Descripción**

En este trabajo se ha realizado una investigación sobre Apache Tomcat, un servidor web y contenedor de servlets que permite ejecutar aplicaciones web desarrolladas en Java.

Se han descrito sus principales componentes, como Catalina, Coyote y Jasper, así como su estructura básica de directorios y su funcionamiento interno. Además, se ha llevado a cabo la instalación y configuración básica de Tomcat en una máquina virtual con Ubuntu, comprobando que el servidor funciona correctamente.

[Tomcat: Investigación y Descripción](https://github.com/ANNGGEE/pruebaGITHUB/blob/main/Tomcat/Tomcat:%20Investigaci%C3%B3n%20y%20Descripci%C3%B3n.md)

### 2. **Tomcat: Identificación de archivos de configuración**

En este trabajo se han identificado y analizado los principales archivos de configuración de Apache Tomcat: server.xml, web.xml, tomcat-users.xml y context.xml.

Se ha consultado su contenido mediante comandos de Ubuntu, estudiando la función de cada archivo y los diferentes elementos que permiten configurar el servidor, las aplicaciones web, los usuarios y los recursos. Además, se ha elaborado un mapa visual para representar las relaciones entre estos archivos y comprender mejor su papel dentro del funcionamiento de Tomcat.

[Tomcat: Identificación de archivos de configuración](https://github.com/ANNGGEE/pruebaGITHUB/blob/main/Tomcat/Tomcat%3A%20Investigaci%C3%B3n%20y%20Descripci%C3%B3n.md)

### 3. **Tomcat: Despliegue simple de una aplicación web**

En este trabajo se ha creado una aplicación web sencilla utilizando JSP y HTML, con el objetivo de aprender a desplegar aplicaciones en Apache Tomcat mediante archivos WAR (Web Application Archive).

Se ha creado la estructura de directorios de la aplicación, desarrollado una página de bienvenida y empaquetado su contenido en un archivo WAR. Posteriormente, se ha copiado al directorio webapps de Tomcat, comprobando cómo el servidor detecta automáticamente el archivo, extrae su contenido y prepara la aplicación para su ejecución.

Finalmente, se ha verificado el despliegue accediendo a la aplicación desde un navegador web mediante su dirección local.

[Tomcat: Despliegue simple de una aplicación web](https://github.com/ANNGGEE/pruebaGITHUB/blob/main/Tomcat/Tomcat%3A%20Despliegue%20simple%20de%20una%20aplicaci%C3%B3n%20web.md)

### 4. **Tomcat: Integración Tomcat + Servidor web**

En este trabajo se ha realizado la integración de Apache Tomcat con Apache HTTP Server mediante la configuración de un proxy inverso.

Se han comprobado los servicios y puertos utilizados por ambos servidores y se han habilitado los módulos mod_proxy y mod_proxy_http de Apache para permitir la comunicación mediante HTTP.

Además, se ha modificado la configuración del VirtualHost para redirigir las peticiones recibidas por Apache en el puerto 80 hacia Tomcat en el puerto 8080. Finalmente, se ha comprobado el funcionamiento de la integración mediante comandos curl y el navegador web, verificando que Apache recibe las peticiones y muestra correctamente el contenido servido por Tomcat.

[Tomcat: Integración Tomcat + Servidor web](https://github.com/ANNGGEE/pruebaGITHUB/blob/main/Tomcat/Tomcat%3A%20Integraci%C3%B3n%20Tomcat%20%2B%20Servidor%20web.md)
