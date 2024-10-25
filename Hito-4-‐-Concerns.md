## **Concern 1: El proyecto es modificable y extensible**

***Descripción:*** El sistema creado debe tener la capacidad para modificarse y expandirse con el fin de incorporar nuevas funcionalidades sin la necesidad de romper el sistema que ya existe. Esto es relevante en el proyecto debido al contexto clínico, pues con el paso del tiempo los médicos, como el radiólogo o el cardiólogo, podrían llegar a solicitar agregar nuevas herramientas para facilitar su análisis.

***Impacto:*** Desde el punto de vista de la arquitectura, cada una de las funcionalidades implementadas, como las mediciones o el contraste, deberían ser módulos independientes. De esta manera aseguramos que el sistema es flexible y se puedan agregar, actualizar, o bien, reemplazar módulos sin afectar a otros componentes.

***Análisis de diseño:*** Considerando el código funcional desarrollado en Python, cada una de las funcionalidades implementadas corresponden a una función, por lo tanto si cumple con una arquitectura modular. Por otro lado, para la migración a una aplicación web, se esta desarrollando una API con el fin de mantener la modularidad y continuar con un diseño que permita añadir o modificar funcionalidades sin dañar el sistema base. 

## **Concern 2: El proyecto es interoperable y adaptable**

***Descripción:*** La aplicación es capaz de recuperar datos dinámicamente y es adaptable a entornos distintos al actual. Debido a la funcionalidad de generar informes en formato PDF es necesario poder recuperar los datos generados durante la sesión, tales como las mediciones y las observaciones hechas por los médicos. Por otro lado, es adaptable para un futuro en el que la aplicación se integre con un sistema que sea distinto al actual, por ejemplo uno que necesite de una base de datos relacional.

***Impacto:*** En este caso afecta tanto la estructura del backend como la forma en que los datos se manejan y se presentan en el PDF generado, pues se debe adaptar la manera en que se recuperan los datos, y también, la arquitectura debe estar diseñada de forma que sea fácilmente adaptable para trabajar con una base de datos relacional en el futuro.

***Análisis de diseño:*** Actualmente, los servicios permiten solicitar datos desde una API externa en tiempo real. Estos servicios deben ser modulares para que puedan ser reemplazados o integrados con una base de datos en el futuro. El sistema debe ser capaz de sincronizar los datos entre la API y la base de datos en el futuro. Por ejemplo, si un radiólogo realiza mediciones en una imagen, estos datos deberían poder almacenarse tanto en la base de datos como ser recuperados mediante la API cuando sea necesario.

## **Concern 3: El proyecto se encuentra disponible constantemente**

***Descripción:*** Como el proyecto se trata de una aplicación web, esta debe estar disponible en todo momento, ya que no se debe limitar la funcionalidad de una aplicación web.
 
***Impacto:*** Esto afectará en la necesidad de tener que cargar la aplicación en un servidor y asignarle una url, y que sea de acceso público. Además de poder manejar la arquitectura modelo-servidor, pudiendo manejar de forma adecuada las solicitudes HTTP.
***Análisis de diseño:*** Actualmente la aplicación consiste en una API donde se encuentra implementada la funcionalidad, la cual incluye la apertura de la imagen DICOM, obtener información de esta como lo es el pixal spacing y más. La interacción con la API es por medio de solicitudes HTTP, donde se utiliza el método POST para pasarle al backend la imágen, y obtener la información necesaria de esta, utilizando el método GET.

##

**Trade-Offs**

### **Trade-Off 1:** 
En este proyecto no estamos desarrollando la posibilidad de que la aplicación sea escalable horizontalmente, debido a la limitación que tenemos como estudiantes para realizar algo así. Es debido a esto, que nos estamos enfocando en mejorar el rendimiento de la aplicación.

Esta decisión la tomamos basándonos en el hecho de que permitir que la aplicación sea escalable horizontalmente, implicaría dedicar una parte significante del tiempo para implentarlo, ya que no tenemos experiencia en plataformas que lo permitan como Docker ni Kubernetes. Lo cual aumenta el costo al incluir la curva de aprendizaje.

En cambio, si nos enfocamos en el rendimiento, podíamos trabajar en eso a la par que desarrollábamos las otras funcionalidades en conjunto con la migración. Contribuyendo a un mejor manejo del tiempo, gracias a que estamos trabajando con herramientas que ya conocíamos, y minimizaba las curvas de aprendizaje al manejo de JavaScript y Django

### **Trade-Off 2:** 
En el proyecto se decidió que nos enfocaríamos en la usabilidad de las herramientas más que en agregar funcionalidades muy avanzadas. Esto es debido a la limitación de tiempo que tenemos como equipo, para implementar una aplicación que tenga una gran cantidad de funcionalidades sin comprometer la simplicidad de uso. 

La decisión fue basada en la idea de que al desarrollar muchas funcionalidades, requeriría una gran parte de nuestro esfuerzo y tiempo para implementar de manera correcta, Lo que aumentaría el costo en términos de desarrollo y también crearía más complejidad en la interfaz. Esto podría causar que la experiencia de usuario disminuyera. 

En cambio, al enfocarse en la usabilidad, se asegura que la aplicación sea intuitiva y fácil de usar. La cual permitiría al usuario hacer lo que necesite sin necesidad de aprender herramientas más complejas.

Esto nos ha permitido concentrarnos en tecnologías y patrones de diseño que ya conocemos, optimizando el flujo de trabajo, y asegurando que el desarrollo avance de manera eficiente. 

