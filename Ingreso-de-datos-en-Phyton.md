# Python
Python es un lenguaje de programación de alto nivel que se utiliza para desarrollar aplicaciones de todo tipo. A diferencia de otros lenguajes como Java o .NET, se trata de un lenguaje interpretado, es decir, que no es necesario compilarlo para ejecutar las aplicaciones escritas en Python, sino que se ejecutan directamente por el ordenador utilizando un programa denominado interpretador
## Que es una variable en Phyton?
Una variables es un espacio de memoria en el cual podemos almacenar datos mientras el programa esta en funcionamiento. Esto nos va a permitir a nosotros hacer operaciones e ir reservando esos valores para después ir utilizando en otras operaciones o en otros procesamientos.
## Declarar variables en Phyton?
Las variables de Phyton son mucho mas sencillas de manipular teniendo en cuenta que no necesitan ser definidas de que tipo son.
**Por ejemplo:**

numero = 20

"El lenguaje de phyton va a detectar que la variable es de tipo entero"

nombre = "Oliver Saraguro"

"El lenguaje de phyton va a detectar que la variable es de tipo cadena"
## Que es un comentario en Phyton?
Un comentario es una linea o varias lineas de codigo que no son tomadas en cuenta al momento de ejecutar el programa, es como si no existieran.
Son útiles por ejemplo para explicar el código y mejorar la lectura del mismo.

* Para declarar un comentario de una linea se utiliza el # antes de escribir el mensaje.
* Para declarar comentario de multilineas se utiliza ''' al principio y al final '''

## Entrada de datos por teclado 
Para pedir datos de entrada tipo CADENA y guardarlo se utiliza primero el nombre de la variable por ejemplo nombre y después el input("") que queda asi: 
* nombre = input("Mensaje")

Para pedir datos de entrada tipo ENTERO y guardarlo se utiliza primero el nombre de la variable por ejemplo numero y se pone el int antes de el input que queda así: 
* numero = int(input("15"))

Para pedir datos de entrada tipo DECIMALES y guardarlo se utiliza primero el nombre de la variable por ejemplo decimal y se pone el float antes de el input que queda así: 
* decimal = float(input("12.24"))

## Salida de datos, mostrar datos en Pantalla
Para la salida de datos en Phyton existen 3 maneras:

nombre = "Oliver Saraguro"

edad = 18
* print(f"Hola {nombre} tienes {edad} años")
* print("Hola {} tienes {} años".format(nombre,edad))
* print("Hola", nombre "tienes", edad "años.")

Con cualquiera de las tres formas en pantalla se vera asi:

Hola Oliver Saraguro tienes 18 años.