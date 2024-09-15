
![Imagen de WhatsApp 2024-05-07 a las 10 05 52_36260b32](https://github.com/Choriporg/GRP-Telware-2024-PROYINF/assets/132022641/7f79490f-cfa3-4a97-9747-97ada21d622f)


## Explicación:

Este modelo de dominio explica el flujo interno de como debe funcionar la aplicación en una situación ideal.

## Consideraciones:

- Si bien se debe subir un solo archivo a la aplicación, este cuenta con una cabecera DICOM y una imagen y, dado que requerimos información específica (y diferente) de cada uno están separados en clases propias.

- Tanto los atributos de la clase forma como los de la clase estadística fueron previamente consultados con el cliente.

- La clase usuario no posee ningún atributo dado que no son relevantes para el uso interno de la aplicación, por lo que su existencia es solo funcional.

- La clase forma tiene un atributo id porque se pueden crear multiples formas para una imagen.

- El diagrama está pensado en que se sube y trabaja solo con una imagen a la vez, esto fue consultado con el cliente previamente. 

## Justificación mantención del modelo de dominio (2024-2):
En base a los nuevos requerimientos a incorporar en el proyecto, los cuales se enfocan principalmente en el procesamiento de la imagen no consideramos que sea necesario cambiar el modelo de dominio.



