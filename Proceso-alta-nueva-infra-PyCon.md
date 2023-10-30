# CDMON
Acceder a CDmon -> DNS -> pycon o através de este [enlace](https://admin.cdmon.com/es/dns/listado-registros?dades[dom]=pycon.org).

## Registros DNS
_**NOTA**: Deberíamos tener los registros tal cuál._

| Subdominio | Tipo de registro  |             HOST/VALUE               |  Prioridad   |
|------------|-------------------|--------------------------------------|--------------|
| 2024.es    |       A           | 185.199.108.153                      |      NA      |
| 2024.es    |       A           | 185.199.109.153                      |      NA      |
| 2024.es    |       A           | 185.199.110.153                      |      NA      |
| 2024.es    |       A           | 185.199.111.153                      |      NA      |
| 2024.es    |      TXT          | v=spf1 include:spf.mailjet.com ?all  |       NA     |
| 2024.es    |       MX          | ASPMX.L.GOOGLE.COM                   |       1      |
| 2024.es    |       MX          | ALT1.ASPMX.L.GOOGLE.COM              |       5      |
| 2024.es    |       MX          | ALT2.ASPMX.L.GOOGLE.COM              |       5      |

Dejamos pendiente el siguiente registro:
| Subdominio | Tipo de registro  |             HOST/VALUE               |  Prioridad   |
|------------|-------------------|--------------------------------------|--------------|
| 2024.es    |      TXT          | google-site-verification=XXX         |       NA     |

# Google Search Console
Con los cambios previamente guardados en CDmon, damos de alta el sitio en GSC.

Accedemos a la [página](https://search.google.com/search-console/welcome)
Seleccionamos dominio y escribimos `2024.es.pycon`.
Escogemos la opción de validación `TXT`por defecto y nos dejará un valor parecido a este:
`google-site-verification=2xVj4m1T7hlT48SgRBNkZ0n0lTnx55DB5iTDxhkWNaI`.

Volvemos a [CDmon](https://admin.cdmon.com/es/dns/listado-registros?dades[dom]=pycon.org), y añadimos la entrada que nos faltaba reemplazando las `XXX` por el código facilitado por Google.

| Subdominio | Tipo de registro  |             HOST/VALUE               |  Prioridad   |
|------------|-------------------|--------------------------------------|--------------|
| 2024.es    |      TXT          | google-site-verification=2xVj4m1T7hlT48SgRBNkZ0n0lTnx55DB5iTDxhkWNaI         |       NA     |

Guardamos los cambios, y volvemos a la ventana de verificación del dominio de Google Search Console, ya deberíamos tener este paso realizado.

# Google Admin

## Añadir dominio
Teniendo permisos de Administrador, nos dirigimos a Cuenta -> Dominios -> Gestionar dominios o directamente: [GA](https://admin.google.com/ac/domains/manage).
Pulsamos en: `Añadir dominio`.
Insertamos el nombre del dominio `2024.es.python.org`.
Seleccionamos la opción `Dominio secundario`.
Pulsamos en: `Añadir dominio e iniciar verificación`.
Volvemos a Cuenta -> Dominios -> Gestionar dominios o directamente: [GA](https://admin.google.com/ac/domains/manage) y activamos Gmail. 

## Creando grupos
Accediendo a GA -> Directorio -> Grupos o desde [aquí](https://admin.google.com/ac/groups)

Eliminaremos los grupos que se hayan creado con nombres de grupos de trabajo como:
* `contacto@2023.es.pycon.org`
* `sponsors@2023.es.pycon.org`
* ...
Para recrearlos con el nuevo subdominio y añadiendo los miembros que estarán en esta PyCon.










