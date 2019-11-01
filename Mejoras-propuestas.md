# Mejoras propuestas
Las mejoras propuestas en cuanto a la funcionalidad básica del buscaminas han sido las siguientes:
* Añadir imágenes e iconos al juego.
* Añadidos sonidos.
* Añadida la funcionalidad para localizar minas y evitar pulsarlas.
* Funcionalidad para expandir casillas automáticamente en caso de pulsar una casilla con un 0.

## Imágenes y sonidos
Las imágenes que se han añadido al juego son:
* Icono sonriente en el panel de imagen (arriba a la izquierda).
* Icono de una tumba cuando pisas una mina que sustituye al icono sonriente.
* Icono de una bandera cuando pulsas con el botón derecho en una casilla con botón.

Sonidos que se han añadido:
* Abuelo Simpson gritando "¡¡AH!! ¡¡LA MUERTE!!" cuando pisas una mina.
* Sr. Burns diciendo "Excelente..." cuando ganas la partida.

Los sonidos se ejecutarán en un nuevo hilo de ejecución para no ralentizar la ejecución del juego.

## Funcionalidad para localizar minas
Esta actualización te permite pulsar con el botón derecho en una casilla sin abrir para marcar una mina. Esta casilla marcada aparecerá en rojo y con una bandera gris. La casilla marcada **no puede ser pulsada**.
![Buscaminas funcionalidad localizar minas](https://raw.githubusercontent.com/sgarciah01/Buscaminas-Base-1920-GitHub/master/jars/capturas/buscaminas_minas_pulsadas.PNG)

## Abrir tablero al pulsar cero
Esta funcionalidad te permite agilizar mucho la partida. En el caso de que pulses una casilla que contiene un cero, automáticamente se realiza una "pulsación" de todas las casillas que hay alrededor. Esto permite abrir todas las casillas que hay hasta "encontrar" minas (mirar imagen de arriba).
