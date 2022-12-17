En su despliegue en la nube, el proyecto está configurado con Continuous Integration y Continuous Deploy, mediante el uso de la herramienta ​**Travis CI**.

Dicha plataforma es la encargada de realizar la ejecución de pruebas, subir la imagen dockerizada del proyecto a docker.io y hacer el ​deploy a Heroku, para los dos ambientes disponibles, qa y producción.

Los resultados de las distintas corridas pueden consultarse en:
https://travis-ci.com/github/juanmg0511/7599-TrabajoProfesional-CloudSync-WebAdmin

La configuración de travis se encuentra disponible en el repositorio, en la URL:
https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-WebAdmin/blob/develop/.travis.yml

Un punto interesante que difiere de la configuración de los servidores de *backend*, es que al tratarse de archivos estáticos, los valores de ambiente y URL del AppServer deben configurarse en tiempo de build, desde variables de entorno, en vez de ser tomados directamente de variables definidas en Heroku. Por lo tanto, durante la ejecución del *pipeline* mediante Travis, se asignan estos valores, como se muestra a continuación:

`docker build build-arg envid="$ENVID_PROD" build-arg appurl="$APPURL_PROD" -t juanmg0511/7599-trabajoprofesional-cloudsync-webadmin:production .;`

El [Dockerfile](https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-WebAdmin/blob/develop/Dockerfile) utilizado para la WebAdmin posee 3 etapas:

- Base (instala dependencias copia todo el ambiente).
- Build (lee las variables de entorno y genera el build).
- Producción (copia los archivos estáticos y la configuración del paso anterior sobre una imagen oficial de Alpine/Nginx).

Luego de ejecutarse, nos deja con una imagen final lista para el deploy a Heroku, con todos los valores configurados de acuerdo al ambiente *target*.
