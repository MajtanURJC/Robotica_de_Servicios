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
En el siguiente paso, he trabajado para evitar que las partículas puedan situarse dentro de las paredes o los obstáculos del mapa. Para ello, he implementado una comprobación que verifica que tanto la posición actual de cada partícula como su nueva posición después de moverse se encuentren en una zona libre. Si alguna partícula acaba dentro de un obstáculo, se descarta y se genera otra para mantener el número de partículas establecido.

Por otro lado, he implementado el modelo de movimiento para conseguir que las partículas se desplacen de una forma similar al robot real. Para ello, utilizo los cambios de posición y orientación obtenidos mediante la odometría, aplicando ese desplazamiento y giro a cada una de las partículas. También he añadido un pequeño ruido aleatorio tanto a la distancia recorrida como al giro, simulando así los posibles errores que puede cometer el robot durante su movimiento.

Además, he modificado la visualización de las partículas para que su transparencia dependa de su peso. De esta forma, las partículas con mayor peso se muestran más visibles, mientras que las que tienen menos peso son más transparentes. Así resulta más fácil distinguir cuáles son las partículas que tienen mayor probabilidad de representar la posición real del robot.

De esta forma, las partículas van siguiendo el movimiento del robot, pero manteniendo pequeñas diferencias entre ellas, lo que permite representar la incertidumbre que existe sobre su posición real.

https://github.com/user-attachments/assets/987f973f-9918-48ba-91b7-f95e39a8bfad

## Modelo de observación y resultado final

El modelo de movimiento es una parte fundamental de la localización mediante Monte Carlo. Su objetivo es conseguir que las partículas se muevan de forma similar al robot real cada vez que este se desplaza o gira.

Sin embargo, el movimiento del robot no es completamente exacto, ya que existen pequeños errores producidos por los motores, el rozamiento y otros factores. Por eso, en lugar de aplicar exactamente el mismo movimiento a todas las partículas, se introduce un pequeño ruido aleatorio que representa esa incertidumbre.

En nuestra implementación utilizamos la **odometría** para obtener los cambios de posición en X e Y y el cambio de orientación (yaw). A partir de estos datos calculamos la distancia recorrida y el giro realizado por el robot.

Después, aplicamos estos movimientos a cada partícula teniendo en cuenta su propia orientación. Para ello, también se calcula una orientación intermedia entre la inicial y la final, que permite obtener correctamente el desplazamiento en los ejes X e Y.

Además, añadimos ruido aleatorio tanto a la distancia recorrida como al giro. Este ruido depende del movimiento realizado y está controlado mediante unos parámetros que determinan la incertidumbre introducida.

Por último, comprobamos que las nuevas posiciones de las partículas se encuentren en zonas libres del mapa, descartando aquellas que terminen dentro de paredes u obstáculos.

De esta forma, conseguimos que las partículas sigan aproximadamente el movimiento del robot, pero manteniendo pequeñas diferencias entre ellas. Esto permite representar la incertidumbre de la odometría y corregir posteriormente la estimación utilizando las lecturas del láser.

El resultado final sería este:

https://github.com/user-attachments/assets/10aaae72-22c6-44d1-bd5b-839aa93a461e

## Mejora modelo de Montecarlo -> Montecarlo Adaptativo

Por último, he implementado un sistema para adaptar el número de partículas según la precisión de la localización. La idea es no utilizar siempre la misma cantidad, sino ajustarla dependiendo de lo bien que estén encajando las partículas con las lecturas reales del láser.

Para ello, calculo la probabilidad media de las partículas antes de normalizar sus pesos. Esta probabilidad indica cuánto se parecen las distancias que predice cada partícula con las que realmente mide el láser. Si la probabilidad es alta, significa que las partículas están estimando bastante bien la posición del robot, mientras que si es baja indica que existe más incertidumbre.

A partir de esta probabilidad, adapto el número de partículas: cuando la probabilidad es baja, aumento su cantidad para explorar más posibles posiciones; cuando es alta, reduzco el número para evitar cálculos innecesarios.

Además, utilizo un suavizado de la probabilidad para evitar que el número de partículas cambie bruscamente de una iteración a otra. De esta forma, el sistema se adapta progresivamente a la incertidumbre de la localización.

Así consigo que el filtro utilice más recursos cuando está perdido o tiene dudas sobre su posición y menos cuando la localización es más precisa.

https://github.com/user-attachments/assets/ba5b826b-ad78-4520-b50f-5dabf768b39f





