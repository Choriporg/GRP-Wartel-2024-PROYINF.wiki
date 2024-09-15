
![WhatsApp Image 2024-09-15 at 18 35 34](https://github.com/user-attachments/assets/c3399c17-7298-4590-8018-6b6a6d377d77)


## Explicación:

Este modelo de dominio explica el flujo interno de como debe funcionar la aplicación en una situación ideal.

## Consideraciones:

- Si bien se debe subir un solo archivo a la aplicación, este cuenta con una cabecera DICOM y una imagen y, dado que requerimos información específica (y diferente) de cada uno están separados en clases propias.

- Tanto los atributos de la clase forma como los de la clase estadística fueron previamente consultados con el cliente.

- La clase usuario no posee ningún atributo dado que no son relevantes para el uso interno de la aplicación, por lo que su existencia es solo funcional.

- La clase forma tiene un atributo id porque se pueden crear multiples formas para una imagen.

- El diagrama está pensado en que se sube y trabaja solo con una imagen a la vez, esto fue consultado con el cliente previamente. 



