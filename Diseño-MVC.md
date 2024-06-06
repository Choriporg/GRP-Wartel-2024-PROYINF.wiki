![MVC](https://github.com/Choriporg/GRP-Telware-2024-PROYINF/assets/129646434/d961358d-ec16-4a73-b285-a62ae59f7ccc)

## 1.- Vista:

### - Elementos de la vista:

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

#### En la vista se manejará:
- Listener del botón de subir archivo, que se activará en el momento en que el usuario lo presione y, abrirá una ventana externa en la que el usuario deberá subir la imagen que se desea visualizar y entregarla al modelo para que la almacene en memoria.

- Handler del menú desplegable, que obtiene la elección de la figura, línea o ángulo que se desea medir, las sobrepone en la imagen y obtiene su ubicación.

- Calculo de estadísticas de los elementos del menú desplegable utilizando la ubicación en la imagen para calcular radios, áreas y ángulos

- Handler del cuadro de texto que muestre las estadísticas calculadas a partir de las imágenes.

- Listener para cada botón de vista que solicita al modelo la información del corte asignado al botón en cuestión.

- Listener para cada botón de zoom, para que según el botón que sea pulsado, este deberá modificar la vista según la sección de la imagen seleccionada

- Listener para el cuando el botón de eliminar forma se pulse, este deberá eliminar la forma junto con sus estadísticas de la vista.

- Handler de la imagen para mostrarla, moverla y rotarla. Para esto deberá obtener los pixeles que no se están mostrando desde el modelo.

## 3.- Modelo: 
**Por petición del cliente no aplica incluir un modelo, ya que la aplicación no tendrá persistencia de datos para mantener la confidencialidad de las imágenes, nuestro software utiliza memoria del systema para almacenar todos los datos necesarios para su funcionamiento, una vez cerrado el programa esta no persiste de ninguna forma**

- Imagenes tipo DICOM

- Utilización de memoria del sistema para el almacenamiento temporal de los datos del sistema, en particular, los datos obtenidos por la inserción y/o calculo de funciones serán almacenadas en una lista

