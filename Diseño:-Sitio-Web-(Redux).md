Se decidió implementar el manejo de estados mediante el uso de [Redux](https://redux.js.org/), una biblioteca que provee "un contenedor de estados predecible" para aplicaciones en JS. Dado que el *template* utilizaba *local storage* para los estados de la UI, fue necesario migrar esta funcionalidad a Redux. Fueron definidos entonces 2 *reducers*: 

| Nombre | Descripción |
| --- | --- |
| Auth | Implementa el manejo de sesiones, guardando el token del usuario, y el estado de autenticación en el sitio. |
| UI | Implementa el estado de los componentes de UI, como la barra de navegación, que puede estar desplegada o colapsada. |

Estos dos *reducers* fueron unidos mediante **combine-reducers** en el rootReducer, que es a lo que se accede desde la *store* de la aplicación. Asimismo, se implementó una *state API*, que permite la escritura y lectura de los estados en forma sencilla, y mediante funciones que devuelven valores *booleanos* la cosulta de valores clave, como **isAuthed()**, de devuelve **true** o **false** de acuerdo a si un usuario ha iniciado sesión o no. 

Sobre el manejo de estados de sesión, se parte del siguiente estado inicial:

```
const INITIAL_STATE = {
  authed: false,
  authing: false,
  token: ''
}
```

Se guardan el estado de autenticación, si la autenticación está en curso y el token de sesión. Los cambios de estados que se pueden dar son los siguientes:

- AUTH_REQUEST
- AUTH_SUCCESS
- AUTH_LOGOUT
