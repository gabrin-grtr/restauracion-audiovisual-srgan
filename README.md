# Restauración de video y audio mediante SRGAN

Proyecto experimental desarrollado en el marco del curso de **Computación Gráfica** de la carrera de **Ciencia de la Computación** en la **Facultad de Ciencias de la Universidad Nacional de Ingeniería (UNI, Perú)**.

---

## Descripción general

El proyecto implementa un flujo completo de restauración audiovisual compuesto por dos cuadernos independientes:

1. **Superresolución visual (4x):** generador residual basado en SRResNet/SRGAN sin capas de *Batch Normalization* y con escalado residual (`0.2`), entrenado en dos fases (preentrenamiento MSE seguido de ajuste adversarial con discriminador PatchGAN y pérdida perceptual VGG-19 normalizada). En inferencia incorpora estabilización temporal adaptativa entre cuadros consecutivos y codificación directa con `ffmpeg` (`libx264` y `aac`).
2. **Realce espectral de audio (`48 kHz`):** red convolucional 2D con dilataciones progresivas sobre el eje de frecuencias (`dilation_rate` de `2` a `16`) y conexión residual global sobre espectrogramas `log1p(STFT)`, preservando el nivel RMS y el rango dinámico original del video.

---

## Estructura del repositorio

```text
.
├── 01_Entrenamiento_SRGAN_Video_Audio.ipynb   # Preparación de parches, entrenamiento MSE/GAN y audio
├── 02_Inferencia_Banco_Pruebas_SRGAN.ipynb    # Superresolución 4x, audio 48 kHz y métricas PSNR/SSIM
├── .gitignore                                 # Exclusión de videos, parches y pesos binarios
└── README.md
```

---

## Requisitos e inicio rápido

### Dependencias principales

* Python 3.10+
* TensorFlow / Keras
* OpenCV (`opencv-python`), `scikit-image`, `librosa`, `soundfile`, `matplotlib`
* `ffmpeg` disponible en el `PATH` del sistema (los cuadernos lo instalan automáticamente si detectan Google Colab)

### Flujo de ejecución

1. **Entrenamiento:** abrir `01_Entrenamiento_SRGAN_Video_Audio.ipynb`, colocar al menos un video de referencia en `SRGAN/videos_origen/` y ejecutar las celdas en orden. El cuaderno extraerá parches de `128x128`, entrenará el generador (MSE y GAN) y el modelo de audio, guardando los pesos en `SRGAN/`.
2. **Inferencia y evaluación:** colocar los videos a restaurar en `SRGAN/videos_prueba/` y ejecutar `02_Inferencia_Banco_Pruebas_SRGAN.ipynb`. El cuaderno calculará métricas comparativas (PSNR y SSIM) frente a interpolación bicúbica y exportará los videos restaurados en `SRGAN/videos_restaurados/`.
