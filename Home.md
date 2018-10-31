# Buscaminas

## Introduccion
El proyecto está basado en el clásico "buscaminas" para linux y windows desarrollado en 1989.
En este proyecto se ha querido recoger todas las funcionalidades básicas del buscaminas más unas 
cuantas funcionalidades extra.

Fecha de Release: 31/10/2018

![](https://raw.githubusercontent.com/DavidBermejoS/PracticaBuscaminas-BASE18-19/develop/image/buscaminas.png)

***
## Reglas del juego
El juego consiste en despejar todas las casillas de una pantalla que no oculten una mina.
Algunas casillas tienen un número, el cual indica la cantidad de minas que hay en las casillas circundantes. Así, si una casilla tiene el número 3, significa que de las ocho casillas que hay alrededor (si no es en una esquina o borde) hay 3 con minas y 5 sin minas. Si se descubre una casilla sin número indica que ninguna de las casillas vecinas tiene mina y éstas se descubren automáticamente.

Si se descubre una casilla con una mina se pierde la partida. 
***

***
## Manual de usuario.
1. **Click Izquierdo del Ratón:** Desbloquea una casilla al pulsar un botón.
2. **Click Derecho del Ratón:** Coloca una bandera sobre un botón al pulsarlo.
3. **Click Rueda del Ratón:** Abre un área alrededor del botón sobre el que pulsemos (abre panel 3x3 donde el botón central es sobre el que hemos pulsado).
4. **Boton Go!:** Reinicia el juego, o en caso de que se haya finalizado volvería a comenzar la partida
***

***
## Funcionalidades y Mejoras Propuestas
* **Banderas:** Las banderas se colocan sobre los botones si queremos asegurarlo. Asegurar un botón nos puede 
permitir mantenerlo seguro de abrirlo. _Por ejemplo:_ al abrir un panel (pulsando el botón de la rueda) si tenemos un botón dentro de este mismo panel "marcado" con una bandera no se abrirá. La funcionalidad original consistía en asegurar "botones" donde se sospechaba que podía haber una mina.
Para quitar una bandera pulsamos de nuevo el botón derecho sobre el botón en la que se situe.

* **Tabla de Highscore:** Al finalizar la partida, puedes introducir un nombre para que se almacene en un fichero de puntuaciones. Por último se mostrará un panel emergente que mostrará los 10 mejores jugadores junto con sus puntuaciones y el tiempo total de juego.

* **Apertura de Áreas:** Cuando pulsas un botón que no tiene ninguna mina alrededor abrirá todas las que le rodea. Esto también actua de forma recursiva, es decir, si pulsas un botón sin minas alrededor y en las colindantes existe otra igual (sin minas alredor) esta también abrirá todas sus colindantes.
También se puede abrir un área de cualquier botón si pulsamos el boton medio del ratón (la rueda) ¡Pero cuidado! si en ese área existe una mina quedará presionada y perderas la partida (¡Recuerda que para evitar que esto suceda tienes la funcionalidad de las banderas!)

* **Sonidos:** Cuando haces click sobre un botón que no sea mina sonará un botón de click, si pulsas una mina sonará una explosión. El sonido de la explosión es dependiente del sistema operativo en el que se ejecute el programa.

* **Temporizador:** Contarás con un temporizador en el panel situado en la esquina superior izquierda que permitirá ver el tiempo que llevas jugando. Este tiempo también se almacenará en el panel de puntuación.

* **Explosión:** Cuando pulses un botón de mina se revelará la posición del resto de las minas.
***










