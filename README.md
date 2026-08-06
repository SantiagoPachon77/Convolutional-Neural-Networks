# Convolutional Neural Networks

Recorrido práctico por visión por computador con redes convolucionales: desde implementar convolución y pooling con NumPy hasta resolver clasificación, detección de objetos, segmentación, reconocimiento facial y transferencia de estilo.

> Un laboratorio de aprendizaje para entender no solo cómo usar una CNN, sino qué ocurre dentro de ella.

## Contenido por semana

| Semana | Tema | Proyectos y técnicas |
|---|---|---|
| `week1` | Fundamentos de CNN | Convolution y pooling desde cero; modelos con TensorFlow/Keras; clasificación de imágenes |
| `week2` | Arquitecturas profundas | Residual blocks y ResNet; transfer learning y data augmentation con MobileNetV2 |
| `week3` | Visión avanzada | Detección de vehículos con YOLO; IoU y non-max suppression; segmentación semántica con U-Net |
| `week4` | Representaciones visuales | Face verification/recognition con FaceNet; triplet loss; neural style transfer con VGG19 |

## Capacidades desarrolladas

- Implementar el forward pass de capas convolution y pooling.
- Diseñar modelos con las APIs Sequential y Functional de Keras.
- Entrenar redes profundas con skip connections.
- Reutilizar modelos preentrenados mediante transfer learning.
- Aplicar postprocesamiento de detecciones con IoU y non-max suppression.
- Construir una U-Net para clasificación a nivel de píxel.
- Trabajar con embeddings faciales y triplet loss.
- Optimizar content loss y style loss para generación artística.

## Estructura

```text
.
├── week1
│   ├── W1A1  CNN Step by Step
│   └── W1A2  CNN Application
├── week2
│   ├── W2A1  Residual Networks
│   └── W2A2  Transfer Learning with MobileNetV2
├── week3
│   ├── W3A1  Car Detection with YOLO
│   └── W3A2  Image Segmentation with U-Net
└── week4
    ├── W4A1  Face Recognition
    └── W4A2  Neural Style Transfer
```

Los directorios incluyen notebooks, datasets de práctica, pesos preentrenados, imágenes, videos y funciones auxiliares.

## Stack

- Python y Jupyter Notebook
- NumPy y Matplotlib
- TensorFlow / Keras
- Modelos y conceptos: ResNet, MobileNetV2, YOLO, U-Net, FaceNet y VGG19

## Cómo explorarlo

```bash
git clone https://github.com/SantiagoPachon77/Convolutional-Neural-Networks.git
cd Convolutional-Neural-Networks

python3 -m venv .venv
source .venv/bin/activate
pip install numpy matplotlib h5py pillow tensorflow jupyter
jupyter lab
```

Recomendación: sigue el orden semanal. Los notebooks más avanzados reutilizan pesos y datasets incluidos en sus carpetas; ejecutarlos desde el directorio del assignment evita problemas con rutas relativas.

## Nota sobre compatibilidad

Parte del material utiliza modelos y APIs de versiones anteriores de TensorFlow/Keras. El contenido se mantiene cercano al assignment original para conservar su valor didáctico, por lo que un entorno moderno puede requerir ajustes menores de compatibilidad.

## Autor

**Santiago Pachón** — Data Scientist interesado en machine learning aplicado, sistemas de recomendación y representación de datos complejos.

## Créditos

Material basado en los assignments del curso **Convolutional Neural Networks** de DeepLearning.AI. Los datasets, enunciados y recursos originales pertenecen a sus respectivos autores.
