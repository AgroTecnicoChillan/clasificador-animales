# Evaluación 4 – Machine Learning
## Clasificador de animales de ganado mediante imágenes

### 1. Descripción del proyecto

Este proyecto implementa un clasificador de imágenes basado en Machine Learning para identificar tres categorías de animales de ganado:

- Cabras
- Cerdos
- Ovejas

El sistema recibe una imagen y entrega una predicción sobre la clase a la que pertenece el animal.

El objetivo es demostrar el desarrollo de un flujo de clasificación de imágenes, desde la preparación del dataset y el entrenamiento del modelo hasta su exportación al formato ONNX y su integración en una aplicación web.

### 2. Dataset

El dataset original contiene 204 imágenes distribuidas en tres clases:

| Clase | Imágenes |
|---|---:|
| Ovejas | 72 |
| Cabras | 85 |
| Cerdos | 47 |
| **Total** | **204** |

Fuente del dataset original:

https://github.com/AgroTecnicoChillan/clasificador-animales

Se utilizó Roboflow para organizar el conjunto de datos y preparar la versión de clasificación.

**Versión 1 de Roboflow:**

| Conjunto | Imágenes |
|---|---:|
| Entrenamiento | 143 |
| Validación | 41 |
| Prueba | 20 |
| **Total** | **204** |

Preprocesamiento:
- Auto-Orient.
- Redimensionamiento a 224 × 224 píxeles.
- Método Stretch.
- Aumento de datos desactivado.

### 3. Modelo de Machine Learning

Se utilizó MobileNetV2 mediante Transfer Learning, aprovechando los pesos preentrenados de ImageNet.

El proceso contempló:
- Congelación inicial de la base preentrenada.
- Entrenamiento de la capa clasificadora.
- Ajuste fino de las últimas capas del modelo.
- Clasificación multiclase mediante Softmax.

Parámetros principales:
- Optimizador inicial: Adam.
- Tasa de aprendizaje inicial: 0.0001.
- Ajuste fino: tasa de aprendizaje 0.00001.
- Función de pérdida: Sparse Categorical Crossentropy.

### 4. Evaluación

El resultado final registrado sobre el conjunto de prueba fue:

**Accuracy: 95 % (19 predicciones correctas de 20 imágenes).**

Este resultado corresponde al conjunto de prueba disponible. Debido a su tamaño reducido, debe interpretarse con cautela y no garantiza el mismo rendimiento sobre cualquier imagen nueva.

### 5. Exportación ONNX

El modelo entrenado fue exportado al formato ONNX para permitir su utilización fuera del entorno original de entrenamiento.

Archivos incluidos:
- `modelo.onnx`: modelo de clasificación exportado.
- `config.json`: configuración de entrada, dimensiones, formato de imagen y orden de las clases.

Configuración:
- Entrada: 224 × 224 píxeles.
- Formato: RGB.
- Distribución: NHWC.
- Clases: cabras, cerdos y ovejas.
- Preprocesamiento: integrado en el modelo ONNX.

Se realizó una comparación de las predicciones entre TensorFlow y ONNX, obteniendo resultados numéricamente equivalentes en la prueba realizada.

### 6. Aplicación web

Se incluye una aplicación web desarrollada para permitir la selección de una imagen y presentar la predicción del clasificador.

La aplicación está organizada en:
- `index.html`
- `app.mjs`
- `styles.css`
- `LEEME.md`

La ejecución y validación funcional de la inferencia web se encuentran sujetas a las pruebas finales de integración.

### 7. Estructura de entrega

```text
EVA4_ML/
│
├── 01_Notebook/
│   └── Evaluacion4_MachineLearning.ipynb
│
├── 02_Modelo_ONNX/
│   ├── modelo.onnx
│   └── config.json
│
├── 03_Aplicacion_Web/
│   ├── index.html
│   ├── app.mjs
│   ├── styles.css
│   └── LEEME.md
│
├── 04_Evidencias/
│   └── Capturas del desarrollo y resultados
│
├── 05_Video/
│   └── Video de presentación
│
└── README.md
```

### 8. Ejecución de la aplicación

La aplicación está preparada para ejecutarse mediante un servidor HTTP local, ya que utiliza recursos web y carga el modelo ONNX desde archivos.

Una vez instalada una herramienta compatible con Node.js, se puede iniciar un servidor desde la carpeta principal del proyecto:

```cmd
npx --yes http-server -p 8000 -c-1
```

Luego, abrir en el navegador:

`http://localhost:8000/03_Aplicacion_Web/`

La ejecución funcional debe comprobarse en el entorno donde se realice la demostración.

### 9. Entregables

Esta entrega organiza los siguientes componentes:

- Notebook de desarrollo y entrenamiento.
- Modelo exportado en formato ONNX.
- Archivo de configuración del modelo.
- Código fuente de la aplicación web.
- Evidencias del proceso y resultados.
- Video de presentación.

**Proyecto académico – Evaluación 4 de Machine Learning.**
