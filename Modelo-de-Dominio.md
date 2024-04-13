![Modelo de Dominio](https://cdn.discordapp.com/attachments/1107778970671403010/1228040385465421924/modelo-dominio.jpg?ex=662a98bb&is=661823bb&hm=07f8907e85019c459ba3c9c48a9e0da9b4a5b152cd99b36371d4877138eaa432&)

## Explicación:

Este modelo de dominio explica el flujo interno de como debe funcionar la aplicación en una situación ideal.

## Consideraciones:

- Si bien se debe subir un solo archivo a la aplicación, este cuenta con una cabecera DICOM y una imagen y, dado que requerimos información específica (y diferente) de cada uno están separados en clases propias.

- Tanto los atributos de la clase forma como los de la clase estadística fueron previamente consultados con el cliente.

- La clase usuario no posee ningún atributo dado que no son relevantes para el uso interno de la aplicación, por lo que su existencia es solo funcional.

- La clase forma tiene un atributo id porque se pueden crear multiples formas para una imagen.

- El diagrama está pensado en que se sube y trabaja solo con una imagen a la vez, esto fue consultado con el cliente previamente. 