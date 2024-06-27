Para las funcionalidades de la aplicación que tenemos hasta ahora, proponemos la siguiente API.


POST
http://localhost:400/apiResonancias/GuardarResonancias

Descripción: Este método toma la información entregada por el archivo DICOM, es decir, la información del paciente, imágenes pertenecientes a la misma serie, anotaciones ingresadas en la interfaz (que en un principio esta vacía) para guardarla y asociarla a un ID único que identifica la serie de imágenes que corresponden a un mismo examen.

Request
{
	"NombrePaciente":"",
	"DescripcionEstudio":"",
	"FechaEstudio":"",
	"Anotaciones":"",
	"Imagenes": [{""}, {""}, {""},...]
}

Response
{
	"ImagenId": 12312
}

Codigo HTTP
200 OK
404 NotFound
500 Internal Server Error


GET
http://localhost:400/apiResonancias/ObtenerResonancias

Descripción: Este método nos entregara la información asociada al ID de la serie de imágenes especifica.

Request
{        
         "ImagenId": 12312
}

Response
{
	"NombrePaciente":"",
	"DescripcionEstudio":"",
	"FechaEstudio":"",
	"Anotaciones":"",
	"Imagenes": [{""}, {""}, {""}, ...]
}

Codigo HTTP
200 OK
404 NotFound
500 Internal Server Error

PUT
http://localhost:400/apiResonancias/ActualizaAnotaciones

Descripción: Este método se encarga de actualizar el campo de anotaciones, debido a que este inicialmente esta vacío y en cualquier momento en usuario puede agregar anotaciones.

Request
{
	"ImagenId":12312
	"Anotaciones":""
}

Response Codigo HTTP
200 OK
500 Internal Server Error


Siguiendo una linea temporal como ejemplo de la funcionalidad de la API:

Al abrir la aplicación web y seleccionar una serie de imágenes DICOM utilizaremos el método POST/GuardarResonancias de la API para asociar la información obtenida de la cabecera (nombre del paciente, descripción del estudio y fecha del estudio) a sus correspondientes anotaciones y a un ID único. Luego con el método GET/ObtenerResonancia obtendremos la información asociada al ID de la serie de imágenes para que sean cargadas en la interfaz de usuario. Posteriormente, el usuario podrá utilizar las herramientas para analizar la imagen para hacer sus anotaciones, cuando haya terminado de hacer sus anotaciones le dan click al botón "guardar" el cual llamara al método PUT/ActualizarAnotaciones el cual se encargara de actualizar el campo de anotaciones en la serie de imágenes asociadas al ID entregado. Por ultimo, al dar click en el botón "Descargar PDF" se llamara a la función GET nuevamente, para obtener la información asociada a la serie de imágenes que necesitamos mostrar en el archivo PDF.

Puntos importantes a considerar:

Para el uso de esta API deberemos implementar el botón guardar para las anotaciones que en este momento no existe, pues no estamos trabajando con APIs.

Por ultimo, notamos que el uso de esta API seria muy beneficioso para nuestra aplicación ya que la lógica de negocio y el almacenamiento de datos están desacoplados de la interfaz de usuario. También, facilita el mantenimiento y la actualización del sistema, pues cualquier cambio en la lógica de negocio se puede realizar en la API sin afectar directamente la aplicación cliente. Por otro lado, mejora el almacenamiento y la recuperación de los datos, por ejemplo, podemos utilizar el método POST/GuardarResonancias para guardar estos datos cada vez que se cargue un nuevo conjunto de imágenes DICOM en la aplicación.