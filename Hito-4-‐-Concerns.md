**Concern 1: El proyecto es modificable y extensible**

*Descripción:* El sistema creado debe tener la capacidad para modificarse y expandirse con el fin de incorporar nuevas funcionalidades sin la necesidad de romper el sistema que ya existe. Esto es relevante en el proyecto debido al contexto clínico, pues con el paso del tiempo los médicos, como el radiólogo o el cardiólogo, podrían llegar a solicitar agregar nuevas herramientas para facilitar su análisis.

*Impacto:* Desde el punto de vista de la arquitectura, cada una de las funcionalidades implementadas, como las mediciones o el contraste, deberían ser módulos independientes. De esta manera aseguramos que el sistema es flexible y se puedan agregar, actualizar, o bien, reemplazar módulos sin afectar a otros componentes.

*Análisis de diseño:* Considerando el código funcional desarrollado en Python, cada una de las funcionalidades implementadas corresponden a una función, por lo tanto si cumple con una arquitectura modular. Por otro lado, para la migración a una aplicación web, se esta desarrollando una API con el fin de mantener la modularidad y continuar con un diseño que permita añadir o modificar funcionalidades sin dañar el sistema base. 

**Concern 2: El proyecto es interoperable y adaptable**

*Descripción:* La aplicación es capaz de recuperar datos dinámicamente y es adaptable a entornos distintos al actual. Debido a la funcionalidad de generar informes en formato PDF es necesario poder recuperar los datos generados durante la sesión, tales como las mediciones y las observaciones hechas por los médicos. Por otro lado, es adaptable para un futuro en el que la aplicación se integre con un sistema que sea distinto al actual, por ejemplo uno que necesite de una base de datos relacional.

*Impacto:* En este caso afecta tanto la estructura del backend como la forma en que los datos se manejan y se presentan en el PDF generado, pues se debe adaptar la manera en que se recuperan los datos, y también, la arquitectura debe estar diseñada de forma que sea fácilmente adaptable para trabajar con una base de datos relacional en el futuro.

*Análisis de diseño:* Actualmente, los servicios permiten solicitar datos desde una API externa en tiempo real. Estos servicios deben ser modulares para que puedan ser reemplazados o integrados con una base de datos en el futuro. El sistema debe ser capaz de sincronizar los datos entre la API y la base de datos en el futuro. Por ejemplo, si un radiólogo realiza mediciones en una imagen, estos datos deberían poder almacenarse tanto en la base de datos como ser recuperados mediante la API cuando sea necesario.

**Concern 3:**
*Descripción:*
*Impacto:*
*Análisis de diseño:*

**Trade-Offs**