# Practica 6 - Control End2End
## Instalar dataset

Lo primero que he hecho ha sido preparar el entorno de trabajo e instalar el dataset que voy a utilizar para entrenar el modelo de control visual end-to-end.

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

De esta forma, ya tengo preparado el entorno de trabajo y descargado el dataset que utilizaré en los siguientes pasos para analizar los datos y entrenar la red neuronal.


## Dataset propio:
docker run --rm -it --gpus all   --device /dev/dri   -v ~/dataset:/dataset   -p 6080-6090:6080-6090   -p 7163:7163   jderobot/robotics-backend:4.10.3


## Prueba sin separar carpetas

6058 imagenes
