Tenemos un foro con Discourse alojado en https://comunidad.es.python.org.

Creado siguiendo las instrucciones de https://github.com/discourse/discourse/blob/master/docs/INSTALL-cloud.md. 

La configuración específica de la instalación está en `/var/discourse/containers/app.yml`. Esto crea un contenedor de Docker que tiene _todos_ los procesos necesarios para Discourse: app Ruby a través de Unicorn, nginx, postgres y redis.

El contenedor no tiene estado, para que pueda reiniciarse sin problemas. Las carpetas con datos (postgres, redis, logs) están mapeados mediante volúmenes al sistema host, a `/var/discourse/shared/standalone`.

**NOTA: Esto ahora se autogestiona por ASPL.es.**