## 1.- Vista:

### - Elementos de las vistas: Entre ambas vistas se tienen los elementos:

    1. Botón de subir archivo.
    2. Menú desplegable.
    3. Panel de texto.
    4. 3 botones para seleccionar los cortes de visualización, transversal, coronal y sagital.
    5. Botón de Eliminar forma.
    6. Botones de zoom.
    7. Layout de texto.
    8. Layout de imagen.

## 2.- Controlador:

### Elementos del controlador: Éstos serán los responsables de conectar la vista con el modelo.

#### En la vista 1 se manejará:
- Listener del botón de subir archivo, que se activará en el momento en que el usuario lo presione y, abrirá una ventana externa en la que el usuario deberá subir la imagen que se desea visualizar y entregarla al modelo para que la almacene en memoria.

####  En la vista 2 se manejará:

- Handler del menú desplegable, que obtiene la elección de la figura, línea o ángulo que se desea medir, las sobrepone en la imagen y obtiene su ubicación.

- Calculo de estadísticas de los elementos del menú desplegable utilizando la ubicación en la imagen para calcular radios, áreas y ángulos

- Handler del cuadro de texto que muestre las estadísticas calculadas a partir de las imágenes.

- Listener para cada botón de vista que solicita al modelo la información del corte asignado al botón en cuestión.

- Listener para cada botón de zoom, para que según el botón que sea pulsado, este deberá modificar la vista según la sección de la imagen seleccionada

- Listener para el cuando el botón de eliminar forma se pulse, este deberá eliminar la forma junto con sus estadísticas de la vista.

- Handler de la imagen para mostrarla, moverla y rotarla. Para esto deberá obtener los pixeles que no se están mostrando desde el modelo.

## 3.- Modelo:

Para este proyecto, no se utilizará una base de datos, ya que todo se manejará en memoria y no se guardarán los datos para mantener la confidencialidad, por lo que el modelo sería un modelo de clases, similar al [modelo de dominio](https://github.com/Choriporg/GRP-Telware-2024-PROYINF/wiki/Modelo-de-Dominio)

