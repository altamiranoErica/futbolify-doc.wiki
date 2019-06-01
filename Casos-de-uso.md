## Actores

* Usuario administrador
* Usuario no registrado / hincha

## Casos de usos

### Login

El usuario administrador ingresa su usuario y contraseña para ingresar al sistema.
En caso de que los datos sean incorrectas, el sistema notificará el error.

### Listar espacios

El usuario administrador podrá ver el listado de espacios creados anteriormente.
Los datos mostrados serán: el nombre.

### Crear espacio

El usuario podrá seleccionar la opción de crear nuevo espacio.
Al ingresar al formulario, la primera acción será loguearse con una cuenta de Spotify y aceptar los permisos requeridos por la aplicación. A continuación, si la cuenta es válida, podrá ingresar el nombre que identificará el nuevo espacio.

### Buscar pista

El usuario podrá buscar pistas para el armado de próximas votaciones. 
La búsqueda puede realizarse mediante nombre de pista, artista o álbum. El listado generado mostrará el nombre de la canción, el artista y el nombre del álbum de todos los resultados.

### Vista de espacios

El hincha podrá ver la lista de los espacios. Los datos mostrados serán: nombre del espacio, estado en que se encuentra la reproducción (activa, pausada, sin actividad). 

### Reproducir pista
El hincha podrá reproducir la pista de cualquier de los espacios con actividad desde la aplicación. 


## UML

![](http://yuml.me/4f318572.png)

[(*) UML editable](http://yuml.me/edit/4f318572)
