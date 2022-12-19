En esta sección se describen los componentes desarrollados para la aplicación, junto con su lógica. Se pueden encontrar en el directorio `src/views` del repositorio.

Adicionalmente se tratan otros aspectos de la solución que hacen al *look and feel*, como la implementación de los logos por ambiente.

## Logos

Se diseño un logo para la plataforma utilizando la herramienta de diseño vectorial [Inkscape](https://inkscape.org/es/). El mismo consiste del nombre "CloudSync" y de un gráfico con una nube más un panel celeste de fondo.

Para poder distinguir entre ambientes en la WebAdmin, y que el usuario o desarrollador pueda visualizar fácilmente en cuál de estos ambientes se encuentra trabajando, se realizaron tres variantes, para los ambientes:

- **Verde:** Desarrollo local.
- **Naranja:** QA.
- **Celeste:** Versión original, producción.

Estos logos fueron exportados en formato SVG, y de esta manera son utilizados por la aplicación. Las definiciones de las imágenes se encuentran guardadas en archivos .js en el directorio `src/assets/brand` del repositorio. A continuación se muestran los gráficos originales, utilizados en las páginas de login y recupero de contraseña:

<img src="https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-WebAdmin/blob/develop/icons/logo-cs-dev.svg" alt="DEV Logo" width="400px" />
<br />
<img src="https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-WebAdmin/blob/develop/icons/logo-cs-qa.svg" alt="QA Logo"width="400px" />  
<br />
<img src="https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-WebAdmin/blob/develop/icons/logo-cs-prod.svg" alt="PROD Logo"width="400px" />  

A partir de estos iconos fueron creados los siguientes recursos, en sus tres variantes, para completar la colección requerida por el template:

- Logos inversos para el sitio, utilizados en la barra lateral.
- Logos sin el texto, utilizados en pantallas angostas.
- Favicons.

## About

Se incluyó una pantalla de "About...", localizada en el menú de usuario, que comenta el propósito del sitio, de la plataforma FIUBA CloudSync y lista a los autores. Esta pantalla es completamente estática, no posee lógica alguna y no realiza consultas al servidor. 

## Dashboard

Al ingresar al sitio, y cada vez que se navega a la *Home* del portal, el usuario podrá ver un dashboard con las estadísticas más importantes de la plataforma de los últimos 30 días. Esta funcionalidad fue desarrollada con CoreUI, que a su vez la implementa mediante [chart.js](https://www.chartjs.org), una popular biblioteca para realizar gráficos y visualizaciones.

Los datos son obtenidos de los endpoints `/stats` y `/statsauthserver` del AppServer, y han sido divididos en las siguientes categorías:

- **User Stats**: Key figures, users and admins.
  - Pie chart contabilizando las cuentas de usuario activas, activas utilizando servicio de login y cerradas.
  - Pie chart contabilizando las cuentas de administrador activas y cerradas.
- **Traffic & Performance**: Sessions, response times and hits per endpoint.
  - Line chart contabilizando por día la cantidad de sesiones abiertas y cerradas.
  - Line chart contabilizando por día el request que más tiempo tardó en resolverse, el que menos tardó, y el promedio.
  - Bar chart contabilizando por día la cantidad de requests realizadas a los endpoints Adminusers, Users, Sessions, Recovery, Gameprogress y Highscores.
- **API Activities**: Actions related to Users, Game Progress and Highscores.
  - Line chart contabilizando por día las cuentas de usuario abiertas, cerradas y pedidos de recuperación de contraseña.
  - Line chart contabilizando por día la cantidad de partidas salvadas y borradas.
  - Line chart contabilizando por día la cantidad de highscores generados y borrados por día.
- **Error Codes**: API calls indicating an unsuccessful response.
  - Line chart contabilizando por día las ocurrencias de errores 400, 401, 404, 405, 500 y 503 en las respuestas de la API.

Adicionalmente, en la parte superior de la página se muestran cuatro *cards* con la cantidad total de cuentas de usuario, sesiones abiertas, registros totales de game progress y registros totales de highscores. Estas *cards* cuentan también con un link al listado correspondiente de estas entidades.

## Listados de entidades

La función más importante de la WebAdmin es el mantenimiento, mediante operaciones CRUD, de las entidades presentes en la plataforma. A tal efecto, existen en el sitio listados de las siguientes entidades:

- **Users & Sessions**
  - Admin Users
  - Users
  - Sessions
  - Recovery
- **Game**
  - Game Progress
  - Highscores

Todas estas páginas tienen la misma estructura básica, con un mensaje descriptivo de bienvenida, y una *card* donde se visualiza una barra con controles y la tabla de registros, que lista los elementos:

- El encabezado de la *card* contiene el título, los controles de configuración (como mostrar cuentas cerradas), un campo para buscar por nombre de usuario y un botón para crear un nuevo registro.
- En el cuerpo de la *card* cuenta con la tabla en sí, con sus controles de paginado (cantidad de resultados por página y página actual). La tabla se puede reordenar haciendo click sobre alguno de los encabezados, de a un registro por vez.

Todas las operaciones sobre la tabla se realizan sin recargar la página, pero sí se vuelven a consultar los registros al servidor dado que las operaciones de filtro, limite, reordenamiento y configuración ejecutan con llamadas a la API. Se tomó esta decisión, en vez de hacer todas estas operaciones *inplace*, debido a la alta cantidad de registros que podría llegar a haber. 

Se aclara asimismo que la tabla provista por la biblioteca CoreUI carece totalmente de lógica, disponibilizando en su versión Pro una tabla más completa, por lo que todas las operaciones sobre los datos, más los controles de la tabla (como ser control de paginado) debieron ser implementados en forma *custom* para este desarrollo.

### Creación, visualización y edición de entidades

Junto con el listado de las entidades mediante tablas, se crearon además formularios para habilitar la creación, visualización y edición de estos registros. Para una entidad, los tres formularios se implementaron en un solo archivo, con funcionalidad multi-modo. El modo activo se puede controlar mediante *querystring* para la creación, e internamente para la visualización y edición. Dado que este sitio es visitado solamente por administradores de la plataforma, no implica ningún riesgo de seguridad elegir esta estrategia.

Los formularios presentan los campos a visualizar o completar, la validación es la nativa de HTML 5 mediante expresiones regulares. Los mensajes mostrados al usuario se envían mediante *toasts*. En el caso de las entidades relativas al juego, se muestran además textos descriptivos de los campos.

Debajo de los formularios, se muestra una serie de botones con las acciones que permiten realizarse sobre el registro: en el caso de usuarios también existen botones para resetear la *password* y cambiar el *avatar*. Adicionalmente en estos registros, aparecen botones en color verde con atajos a los listados de entidades, ya filtrados para ese usuario, lo que navega a la página indicada (por ejemplo sessions) pre-aplicando el filtro de *username* al usuario desde el que se hizo la acción.

Por último, en los formularios de administradores y usuarios se muestra un *avatar* con el estado de conexión: en el caso de administradores y si no se puede cargar el de algún usuario, se mostrará uno genérico (si pasa esto último se advertirá mediante un *toast*). Para los usuarios con un avatar válido, se mostrará la imagen recortada a un círculo, con el dato **RAW** en el formulario (puede ser base64 o una URL).

Estos formularios se han diseñado desde cero con componentes provistos por CoreUI, y se ha verificado extensamente su comportamiento para asegurar *full responsiveness*.

## Páginas

Las páginas internas del portal son renderizadas sobre un *canvas* que forma parte del layout del *template*. Sin embargo, las páginas públicas se encuentran desarrolladas independientemente, ya que no cuentan con el contexto propio del *template*.

Estas páginas son:

- **Login:** es el punto de entrada al sitio, contiene solamente el formulario y el botón para inicial sesión. Si la sesión se vence, el usuario es siempre re-direccionado a esta página.
- **Password reset:** es una página similar a la de login, pero se utiliza para resetear la contraseña de los usuarios, mediante el *token* que les es provisto por e-mail al hacer un request.
- **Error 404:** en caso de ingresar una URL inexistente, el usuario verá esta página, cuenta con un link que lo llevará al *login* en caso de no estar logueado, o al *dashboard* en caso de estarlo.

Para diseñar estas páginas se tomó como ejemplo la página de "register" proporcionada por el *template*, agregando logos, un footer y el botón de login con un *spinner*.

## Consulta a los logs del servidor

La WebAdmin provee la posibilidad de consultar el requestLog de ambos servidores mediante esta página, utilizando los endpoints `requestlog` y `requestlogauthserver` del AppServer. Si bien el endpoint permite hacer búsquedas muy específicas, se limitó esta página a la selección del server, un request-id y el rango de fecha está fijado a los últimos siete días. Estas condiciones se aclaran en el texto explicativo que se encuentra en el encabezado de la página.

El control de búsqueda en sí posee una barra con los controles para realizar la búsqueda, y un área donde se muestra el resultado, en formato json *formatteado*, que originalmente al navegar a la página se encuentra vacío. 

La idea es utilizar esta funcionalidad junto con los logs presentes en Heroku (o donde se encuentren *hosteados* los servidores) para hacer una búsqueda específica sobre la base de *requests*.
