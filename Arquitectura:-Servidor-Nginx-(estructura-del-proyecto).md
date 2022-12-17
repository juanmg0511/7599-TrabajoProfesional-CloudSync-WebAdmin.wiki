Se cuenta con tres ​branches,​ uno para desarrollo local (develop), uno para quality assurance (qa) y otro para producción (master). Durante la fase de desarrollo, se *​pushean* los updates al branch de desarrollo. Al *mergear* los cambios de a qa o master, se ejecuta el pipeline de CI mediante travis, finalizando en un deploy en el ambiente correspondiente.

La estrategia para los cambios menores propuestos por algún integrante del equipo, es la de codificarla en un ​feature branch​ nuevo e integrarla a develop mediante *​pull requests*.​

La home del repositorio es (el branch por default es develop):

https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-WebAdmin

Su estructura es:

```
.
├── Dockerfile
├── LICENSE
├── README.md
├── cloudsync-web-admin
│   ├── jest.config.js
│   ├── jsconfig.json
│   ├── nginx
│   │   └── nginx.conf.template
│   ├── package-lock.json
│   ├── package.json
│   ├── public
│   │   ├── favicon-cs-dev.ico
│   │   ├── favicon-cs-prod.ico
│   │   ├── favicon-cs-qa.ico
│   │   ├── index.html
│   │   └── manifest.json
│   └── src
│       ├── App.js
│       ├── App.test.js
│       ├── _nav.js
│       ├── assets
│       │   └── brand
│       │       ├── logo-cs-dev.js
│       │       ├── logo-cs-prod.js
│       │       ├── logo-cs-qa.js
│       │       ├── logo-fiuba.js
│       │       ├── logo-negative-cs-dev.js
│       │       ├── logo-negative-cs-prod.js
│       │       ├── logo-negative-cs-qa.js
│       │       ├── sygnet-cs-dev.js
│       │       ├── sygnet-cs-prod.js
│       │       └── sygnet-cs-qa.js
│       ├── components
│       │   ├── AppBreadcrumb.js
│       │   ├── AppContent.js
│       │   ├── AppFooter.js
│       │   ├── AppHeader.js
│       │   ├── AppSidebar.js
│       │   ├── AppSidebarNav.js
│       │   ├── header
│       │   │   ├── AppHeaderDropdown.js
│       │   │   └── index.js
│       │   └── index.js
│       ├── config.js
│       ├── helpers
│       │   └── index.js
│       ├── index.js
│       ├── layout
│       │   └── DefaultLayout.js
│       ├── reducers
│       │   ├── auth.js
│       │   ├── index.js
│       │   └── ui.js
│       ├── reportWebVitals.js
│       ├── routes.js
│       ├── scss
│       │   ├── _custom.scss
│       │   ├── _example.scss
│       │   ├── _layout.scss
│       │   ├── _variables.scss
│       │   └── style.scss
│       ├── setupTests.js
│       ├── stateapi
│       │   ├── auth.js
│       │   └── ui.js
│       ├── store.js
│       ├── views
│       │   ├── about
│       │   │   └── index.js
│       │   ├── admin-users
│       │   │   ├── edit
│       │   │   │   └── index.js
│       │   │   └── index.js
│       │   ├── dashboard
│       │   │   └── Dashboard.js
│       │   ├── game-progress
│       │   │   ├── edit
│       │   │   │   └── index.js
│       │   │   └── index.js
│       │   ├── highscores
│       │   │   ├── edit
│       │   │   │   └── index.js
│       │   │   └── index.js
│       │   ├── pages
│       │   │   ├── login
│       │   │   │   └── Login.js
│       │   │   ├── page404
│       │   │   │   └── Page404.js
│       │   │   ├── pwdreset
│       │   │   │   └── Pwdreset.js
│       │   │   └── register
│       │   │       └── Register.js
│       │   ├── recovery
│       │   │   ├── edit
│       │   │   │   └── index.js
│       │   │   └── index.js
│       │   ├── request-log
│       │   │   └── index.js
│       │   ├── sessions
│       │   │   ├── edit
│       │   │   │   └── index.js
│       │   │   └── index.js
│       │   └── users
│       │       ├── edit
│       │       │   └── index.js
│       │       └── index.js
│       └── webapi
│           └── index.js
├── docs
│   ├── CloudSync.WebAdmin.v1.00.dev.diagram.drawio.png
│   └── CloudSync.WebAdmin.v1.00.docker.diagram.drawio.png
└── icons
    ├── favicon-cs-dev.ico
    ├── favicon-cs-prod.ico
    ├── favicon-cs-qa.ico
    ├── logo-cs-dev.svg
    ├── logo-cs-prod.svg
    ├── logo-cs-qa.svg
    ├── logo-fiuba.png
    ├── logo-negative-cs-dev.svg
    ├── logo-negative-cs-prod.svg
    ├── logo-negative-cs-qa.svg
    ├── signet-cs-dev.svg
    ├── signet-cs-prod.svg
    └── signet-cs-qa.svg

37 directories, 88 files
```
