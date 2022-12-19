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

### Dashboard

### Listados de entidades

### Creación, visualización y edición de entidades

### Páginas

### Consulta a los logs del servidor