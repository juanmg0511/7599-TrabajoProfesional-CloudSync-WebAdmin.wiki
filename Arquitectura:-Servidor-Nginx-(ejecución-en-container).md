En su deploy en la nube, la WebAdmin ejecuta ​dockerizada, sobre un servidor Nginx, en el antiguo plan ​Free de Heroku (Eco Dynos). La configuración del servidor es la recomenada por la documentación de la plataforma. Se puede consultar en:

https://devcenter.heroku.com/articles/node-best-practices

Para evitar que la aplicación “duerma” luego de 30 minutos de inactividad, se utiliza la aplicación Kaffeine, que pinguea el servidor en forma sincrónica, con una frecuencia de 1 hora:

https://kaffeine.herokuapp.com/

A fin de cumplir con el requisito de que la aplicación duerma 6hs por día, se configuró en dicha aplicación que ese período ocurra durante la madrugada.

En términos de recursos, la WebAdmin cuenta en ambas instancias con 512MB de ram y 1 dyno, tal como especifica el ​tier​ más básico de Heroku. Adicionalmente, se cuenta con 1000hs de ejecución por mes disponibles para todas las aplicaciones configuradas.
