# IWVG: SwColaborativo
## Descripción del proyecto
Se parte de un proyecto ya desarrollado, y se pretende realizar una ampliación del mismo.

En la actualidad, el proyecto consta de cuatro clases:
* **Point**, maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
* **User**, almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones
* **DecimalCollection**, maneja una colección de valores decimales de tipo double
* **Fraction**, maneja fracciones matemáticas


##Mejoras a realizar:##

##### Point
* **Modificar las coordenadas**: 
Esta mejora debe incluir los métodos necesarios para permitir modificar los valores iniciales de las coordenadas de un punto, esto con sus respectivas pruebas unitarias.  
**Nota**: Sólo se deben incluir los métodos, no es necesario solicitarlos por consola, ni interfaz gráfica.

##### User
* **Agregar el calculo de la edad**:
Se debe agregar el atributo fecha de nacimiento a la clase, y crear un método que calcule según ese valor la edad actual de la persona, esto con sus respectivas pruebas unitarias.  
**Nota**: No es necesario crear los set.

##### DecimalCollection
* **Calcular el tamaño de la colección**:
Para realizar esta mejora es necesario agregar un método que permita calcular el tamaño que posee la lista, esto con sus respectivas pruebas unitarias.

##### Fraction
* **Calcular si una fracción es Propia**:
Crear un método que permita calcular si una fracción es propia, esto con sus respectivas pruebas unitarias.  
**Nota**: Las fracciones propias son aquellas cuyo numerador es menor que el denominador

* **Calcular si una fracción es Impropia**:
Crear un método que permita calcular si una fracción es impropia, esto con sus respectivas pruebas unitarias.  
**Nota**: Las fracciones impropias son aquellas que su numerador es mayor o igual que el denominador.

* **Calcular si una fracción es mayor que otra**:
Crear un método que permita calcular si una fracción es mayor que otra fracción, esto con sus respectivas pruebas unitarias.  
**Nota**: Existen dos métodos para saber si una fracción es mayor que otra, por sus denominadores o por sus decimales, para este caso **utilizar el método por el resulta en decimales**.