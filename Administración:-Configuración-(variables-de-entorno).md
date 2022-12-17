Existen dos parámetros configurables para la WebAdmin. Estos tienen que ver con la identificación del ambiente en el que correrá el sitio, y la URL para acceder al AppServer.

Dichos parámetros deben existir como variables de entorno, del tipo *REACT_APP_*, que asignan su valor automáticamente al realizar el *build* del sitio. En el caso del ambiente de desarrollo, se utilizan las configuraciones default, modificando el siguiente archivo, localizado en el path indicado, partiendo del directorio de instalación:

`cloudsync-web-admin/src/config.js`

En la tabla expuesta a continuación pueden consultarse todos los valores configurables.

| Clave | Valor default | Descripción |
| --- | --- | --- |
| REACT_APP_ENV | DEV | El ambiente en el que se correrá el sitio. Puede ser 'DEV', 'QA' o 'PROD'. |
| REACT_APP_APPSERVER_BASE_URL | http://127.0.0.1:80 | URL base del AppServer. |
