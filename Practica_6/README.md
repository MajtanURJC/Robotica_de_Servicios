# Práctica 6 - Control End2End

## 1. Instalación del entorno y descarga del dataset

Lo primero que he hecho ha sido preparar el entorno de trabajo e instalar el dataset que voy a utilizar para entrenar el modelo de control visual End-to-End.

Para ello, he creado una carpeta para el proyecto y, dentro de ella, he creado un entorno virtual de Python (`venv`). De esta manera, todas las librerías que utilice estarán aisladas del resto de instalaciones de Python del sistema.

Primero, he creado la carpeta del proyecto:

```bash
mkdir e2e-visual-control
cd e2e-visual-control
```

A continuación, he creado el entorno virtual:

```bash
python3 -m venv venv
```

Y lo he activado con:

```bash
source venv/bin/activate
```

Una vez activado el entorno virtual, he actualizado `pip` e instalado las librerías necesarias para trabajar con el dataset de Hugging Face y posteriormente entrenar el modelo:

```bash
pip install --upgrade pip
pip install -U huggingface_hub datasets
pip install torch torchvision
pip install pillow matplotlib scikit-learn
```

Después, he utilizado la herramienta de Hugging Face para descargar el dataset `e2e-visual-control-combined-dataset`, desarrollado por JdeRobot.

El comando utilizado ha sido:

```bash
hf download JdeRobot/e2e-visual-control-combined-dataset \
    --repo-type dataset \
    --local-dir ./dataset
```

Con este comando he descargado los archivos del repositorio directamente en una carpeta llamada `dataset`, dentro del directorio del proyecto.

Por último, he comprobado que la descarga se ha realizado correctamente y he consultado el espacio ocupado por los archivos:

```bash
du -sh ./dataset
ls -lh ./dataset
```

De esta forma, ya tengo preparado el entorno de trabajo y descargado el dataset que utilizaré para realizar las primeras pruebas y entrenar la red neuronal.

## 2. Primeras pruebas con el modelo del profesor

Una vez preparado el entorno, he comenzado realizando pruebas con el modelo proporcionado por el profesor.

El objetivo inicial ha sido comprobar cómo funciona el control End-to-End y familiarizarme con la ejecución de una red neuronal que recibe imágenes de la cámara y devuelve directamente las velocidades que debe aplicar el robot.

En este enfoque, la red neuronal aprende a relacionar las imágenes capturadas por la cámara con las acciones de conducción.

A diferencia de un controlador tradicional, no es necesario programar explícitamente cómo debe calcularse el giro a partir de la posición de una línea. Es la propia red neuronal la que aprende esta relación durante el entrenamiento.

Estas primeras pruebas me han servido como punto de partida antes de desarrollar mi propio dataset y entrenar una red neuronal.

## 3. Creación de un dataset propio

Después de realizar las primeras pruebas con el modelo del profesor, he decidido crear mi propio dataset para entrenar una red neuronal con imágenes y velocidades obtenidas directamente del robot.

Para ello, he desarrollado un controlador basado en visión artificial y controladores PID, cuyo objetivo es seguir una línea roja utilizando la cámara del vehículo.

### 3.1. Detección de la línea roja

En primer lugar, obtengo la imagen de la cámara mediante:

```python
image = HAL.getImage()
```

A continuación, convierto la imagen del espacio de color BGR a HSV:

```python
hsv = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)
```

He utilizado el espacio HSV porque permite identificar los colores de una forma más sencilla, separando la información del tono, la saturación y el brillo.

Para detectar el color rojo he creado dos rangos, ya que este color aparece en los dos extremos del canal H:

```python
r1_inf = np.array([0, 100, 100])
r1_sup = np.array([10, 255, 255])

r2_inf = np.array([160, 100, 100])
r2_sup = np.array([179, 255, 255])
```

Con estos rangos genero dos máscaras y las combino para obtener una única máscara que contiene los píxeles correspondientes a la línea roja.

Posteriormente, utilizo los momentos de la imagen para calcular el centroide de la región detectada:

```python
M = cv2.moments(mask)
```

A partir de estos momentos obtengo la coordenada horizontal del centro de la línea:

```python
cx = int(M["m10"] / M["m00"])
```

Conociendo el centro de la imagen, calculo el error horizontal entre el centro de la cámara y el centro de la línea.

### 3.2. Control mediante PID

Una vez calculado el error, utilizo un controlador PID para determinar la velocidad angular del robot.

He ajustado los parámetros del controlador mediante distintas pruebas, hasta conseguir un seguimiento de la línea suficientemente estable.

Los parámetros utilizados para el giro son:

```python
Kp_w = 0.006
Ki_w = 0.0000042
Kd_w = 0.020
```

También he implementado un controlador para regular la velocidad lineal en función de la desviación respecto a la línea.

Los parámetros utilizados son:

```python
Kp_v = 0.016
Kd_v = 0.013

Vmax = 6
Vmin = 3.0
```

La idea es que el vehículo circule a mayor velocidad cuando está centrado respecto a la línea y reduzca su velocidad cuando aumenta la desviación.

Además, he añadido un comportamiento para cuando la cámara deja de detectar la línea. En ese caso, el vehículo reduce su velocidad y gira siguiendo el último sentido de giro registrado, intentando recuperar la línea.

De esta manera, consigo generar un comportamiento de conducción que utilizaré como referencia para crear los datos de entrenamiento.

### 3.3. Recopilación de imágenes y velocidades

Una vez implementado el controlador, he añadido un sistema para guardar las imágenes capturadas por la cámara junto con las velocidades lineal y angular calculadas por los PID.

He creado una carpeta llamada `/dataset` para almacenar los datos:

```python
CARPETA = "/dataset"
os.makedirs(CARPETA, exist_ok=True)
```

Para guardar la información utilizo un archivo CSV que contiene tres columnas:

- `imagen`: nombre del archivo de imagen.
- `v`: velocidad lineal.
- `w`: velocidad angular.

El formato de los datos es el siguiente:

```csv
imagen,v,w
img_123456789.png,6.0,0.15
img_123456790.png,5.8,0.20
```

No guardo todas las imágenes, sino que almaceno una imagen cada 10 iteraciones del bucle de control. De esta manera reduzco la cantidad de imágenes repetidas y el tamaño del dataset.

Cada imagen se guarda con un nombre único basado en el tiempo en nanosegundos:

```python
nombre = f"img_{time.time_ns()}.png"
```

Si la imagen se guarda correctamente, escribo en el CSV su nombre y las velocidades correspondientes.

Así consigo construir un dataset propio en el que cada imagen tiene asociadas las velocidades que estaba aplicando el controlador PID en ese momento.

### 3.4. Ejecución mediante Docker

Para ejecutar el entorno del robot y recopilar las imágenes, he utilizado el contenedor proporcionado por JdeRobot.

El comando utilizado ha sido:

```bash
docker run --rm -it --gpus all \
    --device /dev/dri \
    -v ~/dataset:/dataset \
    -p 6080-6090:6080-6090 \
    -p 7163:7163 \
    jderobot/robotics-backend:4.10.3
```

Con este comando monto la carpeta `~/dataset` de mi sistema dentro del contenedor como `/dataset`.

De esta forma, las imágenes y el archivo CSV generados durante la ejecución se almacenan directamente en mi ordenador y no se pierden al finalizar el contenedor.

### 3.5. Dataset obtenido

Después de realizar distintas ejecuciones y pruebas, he conseguido recopilar un total de **6058 imágenes**.

Por ahora, estoy trabajando con todas las imágenes juntas, sin crear carpetas independientes para entrenamiento y validación.

He realizado pruebas con distintas configuraciones y, hasta el momento, los resultados que mejor me han funcionado son los obtenidos utilizando este dataset completo.

El dataset se encuentra disponible en el repositorio de GitHub del proyecto.

## 4. Entrenamiento de mi propia red neuronal

Una vez recopiladas las imágenes y sus correspondientes velocidades, he desarrollado mi propio modelo de red neuronal para realizar el control End-to-End.

Para ello, he utilizado PyTorch y he implementado una arquitectura CNN basada en PilotNet, cuyo objetivo es aprender a predecir directamente las velocidades lineal y angular a partir de una imagen de la cámara.

A diferencia del modelo proporcionado inicialmente por el profesor, en esta fase he creado mi propia arquitectura y he realizado el entrenamiento utilizando los datos recopilados anteriormente.

### 4.1. Preparación de los datos

En primer lugar, cargo el archivo CSV con las etiquetas correspondientes a cada imagen:

```python
df = pd.read_csv(CSV_PATH)
```

Para cada muestra obtengo la ruta de la imagen y sus dos valores asociados:

- Velocidad lineal (`v`).
- Velocidad angular (`w`).

Las imágenes se cargan utilizando PIL y se convierten al formato RGB.

Además, he establecido una resolución de entrada de:

```python
IMG_WIDTH = 200
IMG_HEIGHT = 66
```

Todas las imágenes se redimensionan a esta resolución y posteriormente se convierten a tensores mediante `ToTensor()`.

### 4.2. División entre entrenamiento y validación

Aunque inicialmente tengo todas las imágenes dentro de una misma carpeta, durante el entrenamiento realizo una división aleatoria de los datos utilizando `train_test_split`.

He establecido un 80 % de los datos para entrenamiento y un 20 % para validación:

```python
X_train, X_val, y_train, y_val = train_test_split(
    image_paths,
    labels,
    test_size=0.2,
    random_state=SEED
)
```

De esta forma, no necesito separar físicamente las imágenes en diferentes carpetas.

También he establecido una semilla aleatoria (`SEED = 42`) para que la división de los datos sea reproducible.

### 4.3. Normalización de las velocidades

Antes de entrenar la red, normalizo las etiquetas correspondientes a las velocidades lineal y angular.

Para ello, calculo la media y la desviación estándar utilizando exclusivamente los datos de entrenamiento:

```python
target_mean = y_train.mean(axis=0)
target_std = y_train.std(axis=0).copy()
```

Posteriormente, utilizo estos valores para normalizar tanto las etiquetas de entrenamiento como las de validación.

Esto permite que la red trabaje con valores de salida en una escala más adecuada para el proceso de aprendizaje.

Guardo también la media y la desviación estándar junto con los pesos del modelo para poder recuperar posteriormente las velocidades originales durante la inferencia.

### 4.4. Arquitectura de la red neuronal: PilotNet

He implementado una arquitectura CNN basada en PilotNet.

La red está formada por dos bloques principales:

**1. Extracción de características**

Utilizo cinco capas convolucionales con funciones de activación ReLU.

Estas capas permiten extraer características visuales de las imágenes, como la posición de la línea, su orientación y otros elementos relevantes para la conducción.

**2. Regresión**

Después de las capas convolucionales, utilizo varias capas totalmente conectadas para transformar las características extraídas en las dos salidas del modelo.

La última capa tiene dos neuronas:

- Primera salida: velocidad lineal (`v`).
- Segunda salida: velocidad angular (`w`).

Por tanto, la red recibe una imagen RGB de 200x66 píxeles y devuelve dos valores que representan las velocidades que debe aplicar el robot.

### 4.5. Configuración del entrenamiento

Para entrenar el modelo he utilizado los siguientes parámetros:

| Parámetro | Valor |
|---|---|
| Arquitectura | PilotNet |
| Resolución de entrada | 200x66 |
| Tamaño del batch | 64 |
| Número máximo de épocas | 20 |
| Learning rate | 0.001 |
| Optimizador | Adam |
| Función de pérdida | MSELoss |
| Entrenamiento | 80 % |
| Validación | 20 % |
| Semilla | 42 |

He utilizado el optimizador Adam para actualizar los pesos de la red y la función de pérdida MSE (Mean Squared Error) para medir la diferencia entre las velocidades predichas y las velocidades reales del dataset.

Además, el entrenamiento utiliza CUDA cuando detecta una GPU compatible, y en caso contrario ejecuta el modelo en CPU.

### 4.6. Entrenamiento y validación

Durante cada época realizo dos fases:

- **Entrenamiento:** la red recibe las imágenes, calcula las predicciones y actualiza sus pesos mediante retropropagación del error.
- **Validación:** evalúo el modelo con imágenes que no se han utilizado para actualizar sus pesos, calculando la pérdida sin realizar modificaciones en la red.

Al finalizar cada época imprimo tanto la pérdida de entrenamiento como la de validación.

También he implementado un sistema para guardar automáticamente el mejor modelo, teniendo en cuenta la pérdida obtenida durante la validación.

De esta forma, no guardo necesariamente los pesos de la última época, sino los correspondientes a la época que ha conseguido el mejor resultado de validación.

### 4.7. Resultados y overfitting

Durante las pruebas de entrenamiento he observado que el modelo comienza a presentar overfitting aproximadamente a partir de la época 11.

Esto significa que la red empieza a ajustarse demasiado a los datos de entrenamiento, pero no consigue mejorar de la misma manera los resultados sobre los datos de validación.

Por este motivo, he decidido detener el entrenamiento en torno a esa época y no continuar hasta las 20 épocas configuradas inicialmente.

He preferido quedarme con el modelo que ofrece mejores resultados de validación en lugar de continuar entrenando cuando ya se observa una pérdida de generalización.

El entrenamiento me ha permitido comprobar que la arquitectura es capaz de aprender la relación entre las imágenes y las velocidades, aunque todavía sería interesante seguir experimentando con los datos y los parámetros para mejorar la capacidad de generalización.

El modelo entrenado se guarda inicialmente en formato PyTorch (`best_model.pth`).

## 5. Ejecución del modelo mediante ONNX

Una vez entrenada la red neuronal, el siguiente paso es utilizarla para controlar directamente el robot.

Para ello, utilizo ONNX Runtime, que permite ejecutar modelos exportados desde PyTorch sin necesidad de realizar el entrenamiento dentro del entorno del robot.

El modelo utilizado durante la ejecución debe estar disponible en formato `model.onnx`.

### 5.1. Carga del modelo

En primer lugar, utilizo ONNX Runtime para cargar el modelo:

```python
session = ort.InferenceSession(
    model_path,
    providers=[
        "CUDAExecutionProvider",
        "CPUExecutionProvider"
    ]
)
```

He configurado el uso de GPU NVIDIA mediante CUDA, pero también he añadido un mecanismo de fallback para que, si no se puede inicializar la GPU, el modelo se ejecute automáticamente en CPU.

De esta manera, puedo utilizar aceleración por GPU cuando está disponible sin impedir la ejecución del programa en otros entornos.

### 5.2. Preprocesamiento de las imágenes

En cada iteración del bucle principal obtengo una imagen de la cámara mediante HAL.

A continuación, realizo el mismo preprocesamiento utilizado durante el entrenamiento:

1. Redimensiono la imagen a 200x66 píxeles.
2. Convierto la imagen de BGR a RGB.
3. Normalizo los valores de los píxeles al intervalo [0, 1].
4. Cambio el orden de las dimensiones de HWC a CHW.
5. Añado la dimensión correspondiente al batch.

Así obtengo un tensor con la forma:

```python
(1, 3, 66, 200)
```

Este formato coincide con la entrada esperada por la red neuronal.

### 5.3. Inferencia y control del robot

Una vez preparada la imagen, ejecuto la inferencia:

```python
prediction = session.run(
    [output_name],
    {input_name: x}
)[0]
```

La red devuelve dos valores:

```python
v = float(prediction[0][0])
w = float(prediction[0][1])
```

Estos valores corresponden a las velocidades lineal y angular que debe aplicar el vehículo.

Antes de enviarlos al robot, establezco unos límites para evitar valores fuera del rango previsto.

Finalmente, envío las velocidades mediante:

```python
HAL.setV(v)
HAL.setW(w)
```

De esta forma, el robot utiliza directamente las predicciones de la red neuronal para decidir cómo desplazarse, sin necesidad de ejecutar el controlador PID utilizado durante la recopilación del dataset.

También utilizo `WebGUI.showImage()` para visualizar la imagen de la cámara durante la ejecución y poder comprobar el funcionamiento del sistema.

Por último, utilizo `Frequency.tick(50)` para mantener la frecuencia de ejecución del bucle en 50 Hz.

## 6. Conclusiones

Durante el desarrollo de esta práctica he pasado de utilizar un modelo proporcionado inicialmente por el profesor a desarrollar mi propio sistema de recopilación de datos y entrenamiento de una red neuronal.

Primero he realizado pruebas con el modelo existente para familiarizarme con el control End-to-End. Posteriormente, he implementado un controlador basado en visión artificial y PID para generar un dataset propio con imágenes de la cámara y sus correspondientes velocidades.

Con estos datos he entrenado una red neuronal convolucional basada en PilotNet, utilizando PyTorch y realizando una división entre entrenamiento y validación.

Durante el entrenamiento he observado que aparece overfitting aproximadamente a partir de la época 11, por lo que he detenido las pruebas para evitar seguir ajustando excesivamente la red a los datos de entrenamiento.

Finalmente, el objetivo es utilizar el modelo mediante ONNX Runtime para que el robot pueda realizar el seguimiento de la línea directamente a partir de las imágenes de su cámara, aprendiendo el comportamiento del controlador utilizado para generar el dataset.

## Histograma Dataset_separado

<img width="1003" height="637" alt="Captura desde 2026-12-18 12-54-00" src="https://github.com/user-attachments/assets/1d065372-aa8c-46e1-b9f7-c831d3b3980c" />

## Video
Video Comportamiento Dataset e2e:

https://youtu.be/KhdppO0VUrU

Video dataset sin clasificar:

https://youtu.be/yx3ERZbKKJo

Video dataset clasificado:

https://youtu.be/g0qve1edeys

Videos robustez:

Aumentando mucho la velocidad para demostrar robustez

https://youtu.be/x0EwHryMs9U

Prueba en el peor Circuito: Montecarlo:

https://youtu.be/sHClIVbxe2M

Recuperar la linea:

https://github.com/user-attachments/assets/8a54194c-aabf-42bb-a41b-8df3c7310a51




