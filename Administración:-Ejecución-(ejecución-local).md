Luego de completados los pasos de instalación y configuración, podrá procederse a levantar el ambiente. Para ello, se deberán ejecutar los siguientes dos comandos, desde el directorio en que se bajó el repositorio:

`npm install`  
`npm start`

El primer comando generará el ambiente, por lo que la primera vez puede tardar aproximadamente unos 5 minutos mientras todas las dependencias son bajadas de Internet. El segundo levantará el servidor de desarrollo, dejándolo listo para recibir conexiones. Por default, se encontrará publicado el sitio en el puerto 3000 de localhost, y el ​shell será ocupado por el output del servidor.

Se muestra debajo el mensaje mostrado:

```
Compiled successfully!

You can now view cloudsync-web-admin in the browser.

  Local:            http://localhost:3000
  On Your Network:  http://192.168.10.50:3000

Note that the development build is not optimized.
To create a production build, use npm run build.

webpack compiled successfully
```

Es importante contar con un AppServer y AuthServer levantados y comunicados para el correcto funcionamiento del portal. Si se quisiera correr una copia optimizada para producción, debe correrse:  

`npm run build`  
`serve -s build`  

Lo cual levantará esta versión localmente, con las mismas condiciones que las del servidor de desarrollo. Esquemáticamente, a nivel ambiente, el resultado obtenido será:

![alt text](https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AppServer/blob/develop/docs/CloudSync.WebAdmin.v1.00.dev.diagram.drawio.png "Esquema ambiente de desarrollo")

Es decir que se tendrá una copia del sitio corriendo sobre el host en forma nativa en el puerto 3000, utilizando el servidor de desarrollo de React. Los desarrolladores podrán trabajar en el mismo equipo, o conectarse desde otros equipos en la red para realizar sus tareas.  

De esta forma, y con una configuración adecuada de puertos, podrían levantarse los tres servers de la solución en el mismo equipo, para realizar por ejemplo tareas de desarrollo.
