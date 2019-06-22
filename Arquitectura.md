Los casos de usos elegidos para mostrar la arquitectura son:
* externa: creación de espacio (usuario administrador)
* interna: vista de espacios (usuario no registrado)

## Externa

![](https://github.com/altamiranoErica/futbolify-doc/blob/master/images/diagrama_arquitectura.png)

**Space.AddComponent**: Pertenece al módulo SPACE. Es el componente encargado de generar la vista de formulario para la creación de espacio. Consta de dos partes:
* primero muestra el link para dar permisos con la cuenta de Spotify (necesario para generar el token de acceso).
* segundo, si se validó la cuenta y se obtuvo el token, muestra el input para cargar el nombre.

**SpaceService**: Es el servicio que implementa todas las llamadas referentes a los espacios a la API del backend.

**Space.ListComponent**: Pertenece al módulo SPACE. Este componente arma la vista que muestra la lista de espacios.

(*) Todos los componente que pertenecen al módulo SPACE utilizan el servicio SpaceService.

## Interna

![](https://github.com/altamiranoErica/futbolify-doc/blob/master/images/arquitectura_interna.png)

**SpaceREST**: Web service que recibe las peticiones referentes a los espacios.

**SpaceService**: Servicio que implementa la lógica de creación y almacenado de espacios, así como el armado de los objetos que son devueltos en los web services. Utiliza el SpotifyProvider.

**SpotifyProvider**: Implementa la librería **com.wrapper.spotify** para realizar las consultas a la API de Spotify
