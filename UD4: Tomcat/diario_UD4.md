# Diario de clase - UD4: Tomcat
## 1. ¿Qué he aprendido?

He aprendido qué es Apache Tomcat, para qué sirve y cómo funciona como servidor web para ejecutar aplicaciones desarrolladas en Java. También he conocido sus principales componentes, como Catalina, Coyote y Jasper, su estructura de directorios y cómo instalarlo y comprobar su funcionamiento en Ubuntu.

Además, he aprendido a identificar y consultar sus principales archivos de configuración (server.xml, web.xml, tomcat-users.xml y context.xml), conociendo para qué sirve cada uno y qué elementos permiten configurar.

También he aprendido a crear una aplicación web sencilla utilizando JSP y HTML, empaquetarla en formato WAR y desplegarla en Tomcat. Para ello, he creado mi propia aplicación llamada holamundo y he podido comprender cómo funciona el despliegue automático, cómo el servidor detecta los archivos WAR, extrae su contenido y prepara la aplicación para que pueda utilizarse desde un navegador.

He aprendido a integrar Apache Tomcat con Apache HTTP Server mediante un proxy inverso. Para ello, he conocido los módulos mod_proxy y mod_proxy_http, la configuración de los VirtualHost y cómo redirigir las peticiones HTTP desde el puerto 80 de Apache hacia el puerto 8080 de Tomcat. También he aprendido a comprobar esta integración mediante comandos como curl y a identificar posibles problemas relacionados con configuraciones anteriores del servidor.

## 2. ¿Qué no entiendo?

Todavía tengo algunas dudas sobre cómo trabajan internamente los diferentes componentes de Tomcat y cómo se comunican entre ellos para procesar las peticiones de los usuarios. También me gustaría entender mejor cómo se despliegan aplicaciones web más complejas y cómo se relacionan entre sí los diferentes archivos de configuración.

También me gustaría entender mejor cómo se despliegan aplicaciones web más complejas, cómo se relacionan entre sí los diferentes archivos de configuración y cómo funciona internamente la comunicación entre Apache HTTP Server y Tomcat cuando se utiliza un proxy inverso.

## 3. ¿Qué es lo que más me ha gustado? ¿Y es lo que menos?

Lo que más me ha gustado ha sido la parte práctica de la unidad, especialmente instalar Tomcat en Ubuntu, crear mi propia aplicación web y comprobar desde el navegador que funcionaba correctamente después de desplegarla. También me ha resultado  interesante aprender a integrar Apache con Tomcat mediante un proxy inverso y ver cómo ambos servidores pueden trabajar conjuntamente. Aunque todavía no he terminado de entender completamente cómo funcionan los proxies inversos, me ha parecido un tema interesante.

Lo que menos me ha gustado ha sido la parte más teórica, especialmente aprender las funciones de cada componente y distinguir los diferentes archivos de configuración, ya que algunos conceptos pueden resultar un poco difíciles al principio. También me ha parecido algo complicada la integración entre Apache y Tomcat, sobre todo al tener que identificar y solucionar problemas relacionados con configuraciones de prácticas anteriores.

## 4. ¿Qué más me gustaría saber relacionado con la unidad?

Me gustaría aprender a desplegar aplicaciones web más complejas en Tomcat, configurar usuarios y permisos y conocer cómo administrar el servidor de una forma un poco más avanzada.

También me gustaría profundizar en la configuración de los archivos de Tomcat, aprender a gestionar diferentes aplicaciones y conocer cómo se utiliza Apache Tomcat junto con otros servidores web en proyectos reales.

Por último, me gustaría comprender mejor cómo funcionan los proxies inversos, cómo se establece la comunicación entre Apache y Tomcat y qué ventajas ofrece utilizar esta configuración en un entorno real.
