# Proyecto final: Juego utilizando un LCD 16x4
* Sebastián Llanos Arroyo A01731093
* Rodrigo Emmanuel Oliveros Vazquez A01329696

En este proyecto vamos a realizar un juego en el que a través de un potenciómetro se controlara la posición de un objeto, el usuario será capaz de moverse entre las dos líneas del LCD y el objetivo será interactuar con el escenario propuesto. En este caso utilizaremos:
* Protoboard
* ATmega 328p
* Potenciometro
* Bocina
* LCD de 16x4

### Objetivo
El objetivo de esta practica es hacer uso de los puertos, interrupciones y timers para el desarrollo de aplicaciones de mayor complejidad donde los tiempos de respuesta son cruciales.

### Desarrollo
El proyecto funcionara de la siguiente manera:

a. Se mantendrá en funcionamiento por 1 minuto y 30 segundos.

b. Por cada segundo que transcurra en el juego el usuario gana 1 punto, en caso de caer en un obstáculo el jugador perderá puntos.

c. La velocidad con la que aparecen los obstáculos incrementara cada 15 segundos.

d. El factor multiplicativo con que aumenta la velocidad afecta directamente los puntos que puede ganar el jugador, ya que a medida que la velocidad aumenta también aumentan los puntos que puede ganar el jugador.

e. Los puntos se mostraran en el LCD.

f. Al momento de comenzar el juego se reproducirá una melodía temática que conforme aumenta la velocidad del juego también aumenta la velocidad de la canción. 

Las frecuencias de las notas principales que utilizaremos se muestran en la siguiente imagen:
![image](https://user-images.githubusercontent.com/99905630/166972799-8a1a6faf-c193-4f48-ad4d-9472eee95b8d.png)

Donde la nota C4 será nuestra referencia (263.63Hz) para la creación de las notas.

La canción que escogimos para reproducir es la siguiente:
1. El tema de star wars.

## Esquemático de conexiones de AVR en Arduino UNO
![image](https://user-images.githubusercontent.com/99905630/155586695-a47be783-c3dd-45a1-82a0-439ecc0c0e7e.png)

## Esquemático de conexiones en físico
![WhatsApp Image 2022-06-06 at 12 25 55 PM](https://user-images.githubusercontent.com/99905630/172213194-897d25db-fa71-4b14-a502-b965d986d108.jpeg)
![WhatsApp Image 2022-06-06 at 12 25 55 PM (1)](https://user-images.githubusercontent.com/99905630/172213208-fdd74c02-ccf4-49b1-831d-297570728bb5.jpeg)
![WhatsApp Image 2022-06-06 at 12 25 55 PM (2)](https://user-images.githubusercontent.com/99905630/172213221-d7f4053f-770b-4a63-8bf4-9e15da50e18c.jpeg)
![WhatsApp Image 2022-06-06 at 12 25 55 PM (3)](https://user-images.githubusercontent.com/99905630/172213232-8d25806c-1eb1-42db-926f-90e448793c80.jpeg)

### Video
https://youtu.be/lfxnhN-M7vs 
