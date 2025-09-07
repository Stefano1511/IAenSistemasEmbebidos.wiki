# Inteligencia Artificial (IA) en Sistemas Embebidos

## Raspberry Pi  

### Arquitectura 
- CPU ARM Cortex-A, GPU VideoCore, memoria y buses  
- Periféricos: CSI, GPIO, USB, I2C, SPI
- Limitaciones: disipación, energía, costo  

### Sistema Operativo y Librerías
- Sistemas operativos: Raspberry Pi OS, Ubuntu, Yocto  
- Librerías: OpenCV, Pytorch, TensorFlow Lite  

### IA en Raspberry Pi I  
- TensorFlow Lite y ONNX Runtime  
- CNNs ligeras (MobileNet, ResNet-lite)  
- Clasificación de imágenes  

### IA en Raspberry Pi II  
- RNN, LSTM, GRU para audio/tiempo  
- Reconocimiento de voz y vibraciones  
- Optimización

## ESP32  

### Arquitectura
- Núcleos Xtensa/RISC-V  
- Subsistemas: Wi-Fi, BLE, ADC/DAC  
- Modos de bajo consumo y duty-cycle
- Integración con micrófonos, IMU y cámara  
- Limitaciones de RAM/Flash  

### Sistema Operativo
  
- FreeRTOS y multitarea  

### IA en ESP32 I  
- TensorFlow Lite Micro y esp-nn  
- DS-CNN para Keyword Spotting  
- CNN-1D y GRU para gestos  

### IA en ESP32 II  
- Person Detection en ESP32-CAM  
- Cuantización y pruning agresivo  
- Comunicación ESP32 → Raspberry Pi (MQTT)  

## ARM - Android  

### Arquitectura y Sistema Operativo
- Capas de Android: kernel, HAL, runtime  
- CPU ARM big.LITTLE  
- Aceleradores: GPU, DSP, NPU  
- NNAPI, ML Kit, TensorFlow Lite Task Library  
- Gestión de batería y permisos  
- Acceso a sensores, cámara y audio  

### IA en Android 
- CNNs para clasificación y detección  
- NLP básico en móvil  
- Integración con CameraX y audio  
- Redes multimodales (visión + voz + texto)  
- Inferencia con NNAPI y GPU/DSP  

