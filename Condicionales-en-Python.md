# Que son los condicionales en Python?
Los condicionales en Python como en cualquier lenguaje cumplen con la función de controlar el flujo de nuestro programa, decidiendo si unas lineas de código se tiene que ejecutar en función de las condiciones preestablecidas. En concreto, comprueban si una condición es verdadera o falsa para tomar o no cierta acción.

## Sentencia if
La sentencia condicional más básica en Python es la sentencia if, la cual se expresa de la siguiente forma:

<img width="352" alt="image" src="https://user-images.githubusercontent.com/115806636/204141337-f0aaf031-cb8a-42a9-8fa7-9bf2fd51e4cb.png">

En la expresión previa:
* La condición es una expresión booleana que se evalúa como verdadera (True) o falsa (False).
* Se requiere el uso de dos puntos (:) al final de la condición.
* Todas las líneas de código a ejecutar si se cumple la condición tienen que estar indentadas respecto la sentencia if.

**Identacion** son los espacios tipo sangría (mover ligeramente a la derecha) en las lineas de código, uno para facilitar la lectura e indicar al programa que estamos interiormente en el bucle, condición, etc. Por **ejemplo:**

<img width="517" alt="image" src="https://user-images.githubusercontent.com/115806636/204141579-4c5fa75d-d538-4c2b-89e2-ca40539e1429.png">

En el ejemplo empezamos pidiendo un numero por teclado, a continuación evaluamos si el numero ingresado cumple la condición la cual es si el numero ingresado es mayor a 0. Depende el numero ingresado se ejecutara la sentencia print( ).
## Sentencia else
La sentencia else se le puede añadir opcionalmente a la sentencia if. Esta sentencia contiene el código a ejecutar en caso de que no se cumpla la condición de la sentencia if. Esta estructura se expresa del siguiente modo:

<img width="226" alt="image" src="https://user-images.githubusercontent.com/115806636/204142577-c271f9cf-18fd-47d6-8932-bdba4be2bd97.png">

Un **ejemplo** parecido al anterior al que se le ha añadido una sentencia else:

<img width="419" alt="image" src="https://user-images.githubusercontent.com/115806636/204143081-13f8bfe1-8761-4ec4-a349-e18f9fc44984.png">

En el ejemplo empezamos pidiendo un numero por teclado, a continuación evaluara si el numero ingresado esa mayor o menor a cero. Depende del numero ingresado se ejecutara el print( ).
## Sentencia elif
A una sentencia if, else se pueden añadir un número indefinido de condiciones adicionales a verificar. Estas condiciones se definen mediante la sentencia elif , la cual es un abreviación de else if. Ésta se define así:

<img width="245" alt="image" src="https://user-images.githubusercontent.com/115806636/204144760-d7e61ea4-6b39-4949-902b-b494c19bc821.png">

Un **ejemplo** parecido al anterior añadiéndole otra condición:

<img width="425" alt="image" src="https://user-images.githubusercontent.com/115806636/204145205-8d559a08-5fe9-4e93-8434-11961c71f32e.png">

En el ejemplo empezamos pidiendo un numero por teclado, a continuación evaluara si el numero ingresado esa mayor o menor a cero y igual a cero. Depende del numero ingresado se ejecutara el print( ).











