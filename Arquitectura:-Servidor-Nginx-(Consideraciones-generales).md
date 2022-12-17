A grandes rasgos, la arquitectura de la WebAdmin puede resumirse mediante el siguiente esquema:

![alt text](https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-WebAdmin/blob/develop/docs/CloudSync.WebAdmin.v1.00.docker.diagram.drawio.png "Esquema arquitectura WebAdmin")

Para la WebAdmin, se cuenta con 2 _​deploy_ en la nube de Heroku, uno para qa y otro con fines productivos. Las URL de ambos son:

__PR:__ https://fiuba-pr-7599-cs-web-admin.herokuapp.com/   
__QA:__ https://fiuba-qa-7599-cs-web-admin.herokuapp.com/

La WebAdmin está compuesta por un container que consiste en una aplicación __​React__ corriendo sobre __​Nginx__, proveyendo acceso a la administración de todas las entidades manejadas por la plataforma, permitiendo crear, modificar y eliminar registros. Adicionalmente permite visualizar estadísticas de uso de la solución, los logs de peticiones de ambos servidores y servir una página pública para que los usuarios puedan efectuar el *reseteo* de su contraseña.

El servidor corre la imagen oficial de Docker de Alpine/Nginx, sirviendo archivos estáticos generados mediante el comando *build* de npm.
