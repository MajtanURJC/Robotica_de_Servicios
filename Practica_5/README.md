# Practica 5: Montecarlo Laser Loc
## Incorporar el movimiento de la P1
Lo primero de todo fue recuperar el movimiento implementado en el código de la P1 y volver a integrarlo en esta nueva versión. Para ello, se reutilizó la lógica anterior, adaptándola para trabajar con las transformadas de posición y orientación del robot, de manera que el movimiento real obtenido mediante la odometría se trasladase correctamente a las partículas del filtro.

A partir de los cambios registrados en la posición y orientación del robot, se calcula el desplazamiento y el giro realizados. Estos movimientos se aplican posteriormente a cada partícula, incorporando un pequeño ruido aleatorio para representar los posibles errores de movimiento y conseguir que las partículas evolucionen de forma similar al robot real. Además, se comprueba que las nuevas posiciones se encuentren en zonas libres del mapa, descartando aquellas que colisionan con obstáculos.

En cuanto al movimiento del robot, se mantiene un control reactivo basado en las lecturas del láser. El robot avanza en línea recta mientras no detecta ningún obstáculo a una distancia inferior al umbral establecido. Cuando encuentra uno, se detiene y compara las distancias detectadas a izquierda y derecha para decidir hacia qué lado girar. De esta forma, gira hacia el lado que presenta mayor espacio libre durante un tiempo determinado y, una vez finalizado el giro, vuelve a avanzar.

Así, se consigue recuperar el comportamiento de movimiento de la P1 e integrarlo con el sistema de localización mediante Monte Carlo, utilizando simultáneamente la odometría para actualizar las partículas y el láser para corregir la estimación de la posición.

https://github.com/user-attachments/assets/1458c9bc-43cd-47b0-89b6-a807d7806f34

## Entender particulas
También he ido entendiendo mejor cómo funcionan las partículas y los parámetros que controlan su comportamiento, como el número mínimo y máximo, el ruido que se les aplica al moverse y los pesos que tiene cada una. He aprendido cómo se desplazan según el movimiento del robot, utilizando la odometría para actualizar su posición y orientación, y cómo el láser ayuda a saber qué partículas están mejor situadas. Además, he entendido cómo funciona la ruleta, que selecciona las partículas con mayor probabilidad para generar una nueva población. 

https://github.com/user-attachments/assets/384d9951-7cb2-4ce2-8e93-5cdea06edc9d

## Modelo de movimiento
https://github.com/user-attachments/assets/987f973f-9918-48ba-91b7-f95e39a8bfad

## Modelo de observación y resultado final
https://github.com/user-attachments/assets/10aaae72-22c6-44d1-bd5b-839aa93a461e

## Mejora modelo de Montecarlo -> Montecarlo Adaptativo
https://github.com/user-attachments/assets/ba5b826b-ad78-4520-b50f-5dabf768b39f





