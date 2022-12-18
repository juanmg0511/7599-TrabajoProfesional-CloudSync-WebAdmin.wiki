Como se mencionó anteriormente, se cambió el router del template de HashRouter a **BrowserRouter**. Adicionalmente, fue necesario configurarlo para que incluya solamente las páginas utilizadas y pueda distinguir entre páginas públicas y protegidas.

A continuación se exhibe el código desarrollado:

```
<>
  <BrowserRouter>
    <Suspense fallback={loading}>
      <Routes>
         {/* Private pages and login routing */}
         <Route path='*' name="Home" element={<PrivateRoute />} />
         {/* Public pages */}
         <Route exact path="/pwdreset" name="Password Reset" element={<PwdReset />} />
         <Route exact path="/login" name="User Login" element={<Login />} />
         <Route exact path="/404" name="Not Found" element={<Page404 />} />            
      </Routes>
    </Suspense>
  </BrowserRouter>
  <CToaster ref={toaster} push={toast} placement="top-end" />
</>
```

Para las páginas protegidas se utilizó una función *custom*, denominada **PrivateRoute**, que sólo devuelve el contenido de la ruta seleccionada por el usuario si existe una sesión, caso contrario se navega a la pantalla de login:

```
const PrivateRoute = () => {

  const authed = useSelector(isAuthed)
  const authing = useSelector(isAuthing)

  if (authing) {
    return <Navigate to='/login' />
  } else if (authed) {
      return <DefaultLayout />
    } else {
        return <Navigate to='/login' />
      }
}
```

Finalmente, para *desloguear* al usuario en el caso de una sesión vencida, se utilizó un *interceptor* de la biblioteca [**Axios**](https://axios-http.com/docs/intro): en caso que alguna consulta al servidor devuelva un error de sesión vencida, se cambia el estado a logout, lo que devuelve al usuario a la pantalla de login. Adicionalmente, se envía una notificación (toast) para informarlo de la situación:

```
axios.interceptors.response.use(
  response => response,
  error => {
    if (
      error.response !== 500 &&
      error.response.data.message.toLowerCase().includes('session')
    ) {
      addToast(generateToast("danger","Your session has expired!"))
      dispatch({
        type: AUTH_LOGOUT
      })
   }
   return Promise.reject(error)
  }
)
```
