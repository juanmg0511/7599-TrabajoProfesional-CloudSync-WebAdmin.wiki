Para resolver la comunicación con el AppServer, se implementó una Web API mediante la utilización de la biblioteca [**Axios**](https://axios-http.com/docs/intro), un cliente HTTP para aplicaciones *node*. Se planteó un archivo especial con todas las funciones necesarias, una por operación a realizar.

Se muestra a modo de ejemplo la consulta del listado paginado de usuarios:

```
// Users - Listing
export function getUsers (show_closed, start, limit, user_filter, sort_column, sort_order) {
  let url = APP_APPSERVER_BASE_URL + `/api/v1/users?show_closed=${show_closed}&start=${start}&limit=${limit}`
  if (user_filter) {
    url += `&user_filter=${user_filter}`
  }
  if (sort_column) {
    url += `&sort_column=${sort_column}`
  }
  if (sort_order) {
    url += `&sort_order=${sort_order}`
  }
  return axios.get(url)
}
```

Adicionalmente, para todos los requests, en forma global, se inyectó el token de sesión en el encabezado, mediante el uso de un *interceptor*:

```
axios.interceptors.request.use(config => {
  config.headers['X-Admin'] = 'true'
  config.headers['X-Auth-Token'] = store.getState().auth.token
  return config
})
```
