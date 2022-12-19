En esta sección se describen los componentes desarrollados para la aplicación, junto con su lógica. Se pueden encontrar en el directorio `src/views` del repositorio.

Adicionalmente se tratan otros aspectos de la solución que hacen al *look and feel*, como la implementación de los logos por ambiente.

### Logos

Se diseño un logo para la plataforma utilizando la herramienta de diseño vectorial [Inkscape](https://inkscape.org/es/). El mismo consiste del nombre "CloudSync" y de un gráfico con una nube mas un panel celeste de fondo.

Para poder distinguir entre ambientes en la WebAdmin, y que el usuario o desarrollador pueda distinguir fácilmente en cuál de estos ambientes se encuentra trabajando, se realizaron tres variantes, para los ambientes:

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

### About

Se incluyó asimismo una pantalla de "About...", localizada en el menú de usuario, que comenta el propósito del sitio, de la plataforma FIUBA CloudSync y lista a los autores. Esta pantalla es completamente estática, no posee lógica alguna y no realiza consultas al servidor. 

### Dashboard

Al ingresar al sitio, y cada vez que se navega a la *Home* del portal, el usuario podrá ver un dashboard con las estadísticas más importantes de la plataforma de los últimos 30 días. Esta funcionalidad fue desarrollada con CoreUI, que a su vez la implementa mediante [chart.js](https://www.chartjs.org), una popular biblioteca para realizar gráficos y visualizaciones.

Los datos son obtenidos de los endpoints `/stats` y `/statsauthserver` del AppServer, y han sido divididos en las siguientes categorías:

- User Stats: Key figures, users and admins.
- Traffic & Performance: Sessions, response times and hits per endpoint.
- API Activities: Actions related to Users, Game Progress and Highscores.
- Error Codes: API calls indicating an unsuccessful response.



### Listados de entidades

### Creación, visualización y edición de entidades

### Páginas

### Consulta a los logs del servidor