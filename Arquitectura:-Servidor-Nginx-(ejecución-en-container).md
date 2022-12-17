En su deploy en la nube, la WebAdmin ejecuta ​dockerizada, sobre un servidor Nginx, en el antiguo plan ​Free de Heroku (Eco Dynos). La configuración del servidor es la recomenada por la documentación de la plataforma. Se puede consultar en:

https://devcenter.heroku.com/articles/node-best-practices

Adicionalmente, se cuenta con un config file *custom* para el server, que se reproduce a continuación:

```
server {
  
  listen '${PORT}';

  location / {
    root   /usr/share/nginx/html;
    index  index.html index.htm;

    # to redirect all the requests to index.html, 
    # useful when you are using react-router

    try_files $uri /index.html; 
  }

  error_page   500 502 503 504  /50x.html;

  location = /50x.html {
    root   /usr/share/nginx/html;
  }

}
```

Como se puede ver, el puerto en el que escucha el servidor se encuentra parametrizado, esto se debe a que Heroku lo cambia en forma *random* al ejecutar el container. Por lo tanto, es necesario cambiarlo cada vez, eso se logra sustituyendo el valor en el comando de inicialización del container en el [Dockerfile](https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-WebAdmin/blob/develop/Dockerfile), de la siguiente manera:

`CMD ["/bin/sh" , "-c" , "envsubst \\$PORT < /etc/nginx/conf.d/default.conf.template > /etc/nginx/conf.d/default.conf && exec nginx -g 'daemon off;'"]`

Para evitar que la aplicación “duerma” luego de 30 minutos de inactividad, se utiliza la aplicación Kaffeine, que pinguea el servidor en forma sincrónica, con una frecuencia de 1 hora:

https://kaffeine.herokuapp.com/

A fin de cumplir con el requisito de que la aplicación duerma 6hs por día, se configuró en dicha aplicación que ese período ocurra durante la madrugada.

En términos de recursos, la WebAdmin cuenta en ambas instancias con 512MB de ram y 1 dyno, tal como especifica el ​tier​ más básico de Heroku. Adicionalmente, se cuenta con 1000hs de ejecución por mes disponibles para todas las aplicaciones configuradas.
