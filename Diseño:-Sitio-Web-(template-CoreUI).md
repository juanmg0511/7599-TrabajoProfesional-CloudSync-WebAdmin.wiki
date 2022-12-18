La aplicación se creo mediante "Create React App", que generó un proyecto vacío de ejemplo, con una página de bienvenida. Sobre este sitio se configuró el *pipeline* de CI/CD. Se decidió adicionalmente utilizar la versión *free* de [CoreIU para React](https://coreui.io/react/), una biblioteca de componentes de UI que además provee un template de sitio administrativo, para darle un *look and feel* profesional al sitio, además de ser *fully responsive*.

En primera instancia, fue necesario bajar este template y estudiarlo. Esto fue realizado viendo video-tutoriales en YouTube, seguido de algunos experimentos sobre el código basados en la excelente [documentación](https://coreui.io/docs/getting-started/introduction/) que brindan sus creadores. También se debió identificar la lógica a agregar al template, dado que no trae absolutamente nada más que el esqueleto de la interfaz gráfica.

Una vez estudiado el template, se procedió a integrarlo a la aplicación vacía creada anteriormente, realizando además las siguientes modificaciones:

- Se cambió a Redux para el manejo de estados.
- Se implementó el store en Redux, y se migraron los props existentes del template.
- Se cambió de HashRouter a BrowserRouter.
- Se configuró el Router para un sitio con uso de login y sesiones.
- Se corrigió un warning de *deprecación* de ReactDOM.

Se *customizaron* adicionalmente muchos de los aspectos de UI del template, como por ejemplo en menú con el perfil del usuario. Una vez finalizado el desarrollo, se eliminó todo el código perteneciente al template que no fue utilizado.
