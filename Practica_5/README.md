# Practica 5: Montecarlo Laser Loc
## Incorporar el movimiento de la P1
Lo primero que se hizo fue recuperar e integrar todo lo relacionado con el tratamiento del mapa y de las posiciones del robot desarrollado en la P1. Para ello, se reutilizó la lógica anterior, adaptándola a la nueva estructura del proyecto para poder trabajar correctamente con la información del mapa, identificar las zonas libres y los obstáculos y comprobar la validez de las distintas posiciones.

Por otro lado, se implementó un nuevo sistema de movimiento para el robot basado en las lecturas del láser. El objetivo es conseguir que el robot pueda desplazarse por el entorno evitando los obstáculos y tomando decisiones en función del espacio disponible a su alrededor.

El funcionamiento consiste en avanzar en línea recta mientras no se detecta ninguna pared u obstáculo a una distancia inferior al umbral establecido. Cuando el robot detecta que tiene un obstáculo delante, analiza las distancias obtenidas mediante el láser tanto por el lado izquierdo como por el derecho. A partir de estas lecturas, determina hacia qué lado dispone de mayor espacio libre y realiza un giro en esa dirección durante un tiempo determinado. Una vez finalizado el giro, vuelve a avanzar en línea recta hasta encontrar un nuevo obstáculo.

De esta manera, se consigue combinar el tratamiento del mapa y de las posiciones recuperado con un nuevo comportamiento de movimiento autónomo, permitiendo que el robot explore el entorno y evite las paredes y otros obstáculos mediante la información proporcionada por el sensor láser:

https://github.com/user-attachments/assets/1458c9bc-43cd-47b0-89b6-a807d7806f34

## Entender particulas

También he ido entendiendo mejor cómo funcionan las partículas y los parámetros que controlan su comportamiento, como el número mínimo y máximo, el ruido que se les aplica al moverse y los pesos que tiene cada una. He aprendido cómo se desplazan según el movimiento del robot, utilizando la odometría para actualizar su posición y orientación, y cómo el láser ayuda a saber qué partículas están mejor situadas. Además, he entendido cómo funciona la ruleta, que selecciona las partículas con mayor probabilidad para generar una nueva población. Por ahora en este video solo se puede ver como he entendido como mostrarlas y usarlas:


https://github.com/user-attachments/assets/384d9951-7cb2-4ce2-8e93-5cdea06edc9d

## Modelo de movimiento

Por otro lado, he implementado el modelo de movimiento para conseguir que las partículas se desplacen de una forma similar al robot real. Para ello, utilizo los cambios de posición y orientación obtenidos mediante la odometría, aplicando ese desplazamiento y giro a cada una de las partículas. También he añadido un pequeño ruido aleatorio tanto a la distancia recorrida como al giro, simulando así los posibles errores que puede cometer el robot durante su movimiento.

Además, he modificado la visualización de las partículas para que su transparencia dependa de su peso. De esta forma, las partículas con mayor peso se muestran más visibles, mientras que las que tienen menos peso son más transparentes. Así resulta más fácil distinguir cuáles son las partículas que tienen mayor probabilidad de representar la posición real del robot.

De esta forma, las partículas van siguiendo el movimiento del robot, pero manteniendo pequeñas diferencias entre ellas, lo que permite representar la incertidumbre que existe sobre su posición real.

https://github.com/user-attachments/assets/987f973f-9918-48ba-91b7-f95e39a8bfad

## Modelo de observación

El modelo de observación se encarga de comprobar qué partículas representan mejor la posición real del robot utilizando las medidas obtenidas por el sensor láser. Para ello, se simulan las lecturas que debería obtener el láser si el robot estuviera situado en la posición y orientación de cada partícula.

En nuestro caso, se seleccionan varios rayos del sensor láser y, para cada partícula, se calcula la distancia desde su posición hasta encontrar un obstáculo en el mapa. De esta forma, obtenemos unas medidas simuladas que podemos comparar con las lecturas reales del láser del robot.

Una vez calculadas estas distancias, se obtiene el error entre las medidas simuladas y las reales. Cuanto menor sea la diferencia entre ambas, más probable será que la partícula se encuentre cerca de la posición real del robot. Por tanto, se le asignará un peso mayor. Por el contrario, si las distancias simuladas no coinciden con las lecturas del sensor, la partícula recibirá un peso menor, ya que su posición no representa correctamente el entorno observado.

Este proceso se repite para todas las partículas, de manera que cada una obtiene un peso en función de lo bien que sus medidas simuladas coinciden con las del sensor. Finalmente, estos pesos se normalizan para que puedan utilizarse como probabilidades durante el proceso de selección. Así, las partículas que mejor explican las observaciones del láser tendrán más posibilidades de mantenerse en las siguientes iteraciones.

## Algoritmo de la ruleta y remuestreo

Una vez calculados los pesos de todas las partículas, se realiza un proceso de remuestreo mediante el algoritmo de la ruleta. El objetivo es seleccionar un nuevo conjunto de partículas dando más importancia a aquellas que tienen una mayor probabilidad de representar correctamente la posición del robot.

Para realizar esta selección, se construye una suma acumulada con los pesos de todas las partículas. Después, se genera un número aleatorio y se comprueba en qué intervalo de esa suma se encuentra. La partícula correspondiente a ese intervalo es la seleccionada. De esta forma, las partículas con pesos más altos ocupan intervalos más grandes y, por tanto, tienen más posibilidades de ser elegidas varias veces. En cambio, las partículas con pesos pequeños tienen menos posibilidades de pasar al siguiente conjunto.

Este procedimiento permite concentrar progresivamente las partículas en las zonas del mapa que parecen más probables según las observaciones del láser. Sin embargo, si únicamente se seleccionaran las partículas con mayor peso, se podría perder diversidad y acabar teniendo muchas partículas prácticamente iguales.

Para evitarlo, después de la selección se introduce un pequeño ruido aleatorio en la posición y orientación de las partículas. Esto permite generar pequeñas variaciones entre ellas y explorar posiciones cercanas, en lugar de mantener siempre las mismas estimaciones.

Además, se reserva un pequeño porcentaje del conjunto de partículas para generar nuevas partículas en posiciones aleatorias del espacio libre del mapa. Esta medida permite seguir explorando otras zonas y resulta especialmente útil cuando el algoritmo pierde la localización o las partículas se concentran en una región incorrecta.

### Problemas encontrados y elección del número de partículas

Uno de los principales problemas que he tenido durante las pruebas ha sido encontrar un número adecuado de partículas para conseguir una buena convergencia. He observado que este parámetro influye bastante en el comportamiento del algoritmo y que existe un equilibrio complicado entre la rapidez con la que se localiza el robot y la calidad de esa localización.

Cuando utilizaba un número bajo de partículas, el algoritmo tardaba muchísimo en converger, ya que tenía menos posibilidades de explorar correctamente el espacio y encontrar la posición adecuada. Por otro lado, al utilizar un número elevado de partículas, conseguía converger mucho antes, pero el resultado de la localización era bastante peor y el comportamiento general no era tan bueno.

Después de realizar distintas pruebas, finalmente elegí utilizar **500 partículas**, ya que consideré que era un valor que ofrecía un equilibrio entre ambos problemas. Con esta cantidad conseguía una convergencia suficientemente rápida sin perjudicar tanto la calidad de la localización. Por tanto, fue el valor que mejores resultados me proporcionó en las pruebas realizadas.

### Problemas con la posición de las partículas

Otro de los problemas que he tenido durante el desarrollo ha sido controlar la posición de las partículas dentro del mapa. Al principio, algunas partículas llegaban a situarse dentro de las paredes o en zonas ocupadas por obstáculos, lo que provocaba que la distribución de partículas no fuera correcta y podía afectar al funcionamiento del algoritmo.

Para solucionarlo, tuve que controlar que las partículas se encontraran siempre en zonas libres del mapa. De esta manera, cuando una partícula se genera o cambia de posición, se comprueba que la nueva ubicación no coincida con una pared ni con un obstáculo. Si se encuentra en una zona ocupada, esa partícula se descarta y se genera otra en una posición válida.

Fue un aspecto que tuve que ajustar durante las pruebas, ya que era importante evitar que el algoritmo trabajase con partículas situadas en posiciones físicamente imposibles para el robot.

### Particulas en paredes

Durante el desarrollo, me encontré con un problema: algunas partículas podían acabar situándose dentro de las paredes o de los obstáculos del mapa después de aplicar el movimiento. Esto suponía un problema, ya que esas posiciones no son válidas y no representan una posible ubicación real del robot. Además, podían afectar negativamente a la estimación de su posición y al funcionamiento del filtro de partículas.

Para solucionarlo, he implementado una comprobación que verifica que la posición de cada partícula se encuentre en una zona libre del mapa. De esta forma, antes de actualizar su posición, compruebo que la posición anterior sea válida y, después de aplicar el movimiento, vuelvo a comprobar la nueva posición. Si una partícula termina dentro de una pared o un obstáculo, se descarta y se genera otra en una posición libre. Así consigo evitar que se mantengan partículas en lugares donde el robot no podría estar y, al mismo tiempo, conservar el número de partículas establecido para el algoritmo.

### Elección de la posición 

Una vez que se tienen las partículas con sus respectivos pesos, el siguiente paso es obtener una estimación de la posición del robot a partir de ellas. Para ello, he implementado un método que utiliza como referencia la partícula que tiene el mayor peso, es decir, aquella cuya posición es más probable según las lecturas del láser.

A partir de esta partícula, selecciono todas aquellas que se encuentran a menos de un metro de distancia. De esta forma, se agrupan las partículas que representan posiciones similares y se evita tener en cuenta otras que puedan estar demasiado alejadas. Con las partículas seleccionadas, calculo la media de sus coordenadas X e Y para obtener la posición estimada del robot. También calculo la orientación media teniendo en cuenta los ángulos de las partículas del grupo.

He elegido este método en lugar de calcular directamente la media de todas las partículas porque pueden existir grupos de partículas en distintas zonas del mapa, especialmente cuando todavía hay bastante incertidumbre sobre la posición del robot. Si se utilizaran todas para calcular la media, las partículas que están muy alejadas podrían desplazar la estimación hacia una posición que no representa realmente ninguna de las zonas más probables. Al tomar como referencia la partícula con mayor peso y utilizar únicamente las que están cerca de ella, consigo que la estimación se centre en el grupo de partículas más probable.

Así, en lugar de utilizar únicamente la posición de una partícula, se aprovecha la información de varias partículas cercanas para obtener una estimación más estable y representativa de la posición y orientación del robot.

## Resultado Montecarlos

El resultado final sería este:

https://github.com/user-attachments/assets/10aaae72-22c6-44d1-bd5b-839aa93a461e

## Mejora modelo de Montecarlo -> Montecarlo Adaptativo

Por último, he implementado un sistema para adaptar el número de partículas según la precisión de la localización. La idea es no utilizar siempre la misma cantidad, sino ajustarla dependiendo de lo bien que estén encajando las partículas con las lecturas reales del láser.

Para ello, calculo la probabilidad media de las partículas antes de normalizar sus pesos. Esta probabilidad indica cuánto se parecen las distancias que predice cada partícula con las que realmente mide el láser. Si la probabilidad es alta, significa que las partículas están estimando bastante bien la posición del robot, mientras que si es baja indica que existe más incertidumbre.

A partir de esta probabilidad, adapto el número de partículas: cuando la probabilidad es baja, aumento su cantidad para explorar más posibles posiciones; cuando es alta, reduzco el número para evitar cálculos innecesarios.

Además, utilizo un suavizado de la probabilidad para evitar que el número de partículas cambie bruscamente de una iteración a otra. De esta forma, el sistema se adapta progresivamente a la incertidumbre de la localización.

Así consigo que el filtro utilice más recursos cuando está perdido o tiene dudas sobre su posición y menos cuando la localización es más precisa.

https://github.com/user-attachments/assets/ba5b826b-ad78-4520-b50f-5dabf768b39f

Por último, una prueba de que el sistema es robusto ante condiciones extremas en la que hemos doblado la velocidad lineal y angular:

https://github.com/user-attachments/assets/6ade2d58-ae72-4b1a-a88b-564e2859ce1b






