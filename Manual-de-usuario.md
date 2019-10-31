# Manual de usuario
Una vez abrimos el juego, el panel que nos encontramos es el siguiente:

![Imagen Buscaminas](https://raw.githubusercontent.com/sgarciah01/Buscaminas-Base-1920-GitHub/master/jars/capturas/imagen_buscaminas.JPG)

Dentro del tablero hay escondidas un total de **20 minas** que debemos evitar pulsar. El objetivo del juego es **encontrar la localización de las minas sin pulsar ninguna de ellas**. 
Al pulsar una casilla pueden ocurrir dos cosas:
* Que aparezca un número.
* Que pulsemos en el lugar donde se encuentre una mina.

## Pulsamos una mina
Al pulsar una mina escucharemos el sonido del Abuelo Simpson gritando "¡¡AAH!! ¡¡LA MUERTE!!" y aparecerá la siguiente pantalla:

![Fin juego](https://raw.githubusercontent.com/sgarciah01/Buscaminas-Base-1920-GitHub/master/jars/capturas/captura_buscaminas_fin_juego.PNG)

Al pulsar una mina, perderemos.

## Pulsamos un número
Si pulsamos una casilla y no es una mina se nos muestra un número en el lugar de la casilla. **Este número nos indica el número de minas que existen alrededor de la casilla que acabamos de pulsar**. En el caso de que pulsemos una casilla que no tiene ninguna mina alrededor, se abrirán todas las casillas adyacentes con números y hará click en todas ellas, provocando que se abran todas hasta encontrar casillas con números distintos de cero.

![Buscaminas](https://raw.githubusercontent.com/sgarciah01/Buscaminas-Base-1920-GitHub/master/jars/capturas/captura_buscaminas_pulsado_1.PNG)

Cada vez que pulsemos una casilla de este tipo y se abra una casilla sin mina, se sumará un punto. **Ganaremos si conseguimos 80 puntos**, es decir, si abrimos las 80 casillas que no contienen una mina. En ese caso escucharemos al Sr. Burns con su clásico "Excelente...".

## Marcar una casilla como mina
Si sabemos a ciencia cierta (o creemos) que hay una mina en una casilla, solo tenemos que hacer **click derecho** con el ratón en esa casilla. Automáticamente pasará a estado **MINA**, en color rojo y con una bandera indicando que esa casilla contiene una mina y no debe pulsarse. Además, esa casilla **no podrá pulsarse**, evitando tentaciones.