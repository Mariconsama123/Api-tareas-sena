
# Semana 3 – Redes neuronales y Transfer Learning

En esta semana se desarrolló un modelo de clasificación de imágenes para identificar enfermedades en hojas de fríjol mediante Transfer Learning, utilizando una arquitectura Vision Transformer (ViT).

## Evidencias

- Notebook de Google Colab: [Ver trabajo](https://colab.research.google.com/drive/1rHezji1ysnBpBpBr_8BTlt5ZHBKohWij?usp=sharing)
- Modelo publicado en Hugging Face: [Ver modelo](https://huggingface.co/Juan1273/vit-frijol)

## Dataset

Se utilizó el conjunto de datos AI-Lab-Makerere/beans, con 1.295 imágenes distribuidas en tres categorías: mancha angular, roya y hojas sanas.

## Resultados del modelo original (3 épocas)

- Exactitud en validación: 98,50 %.
- Exactitud en prueba: 98,44 %.
- Pérdida en prueba: 0.073626.
- Tiempo de entrenamiento: aproximadamente 52 segundos.
- GPU utilizada: Tesla T4.

## Reto propio: 5 épocas

Se realizó un segundo entrenamiento modificando el número de épocas de 3 a 5.

- Exactitud en validación: 100 %.
- Exactitud en prueba: 97,66 %.
- Pérdida en prueba: 0.098405.
- Tiempo de entrenamiento: aproximadamente 104 segundos.

## Conclusión

Aumentar el número de épocas no siempre mejora los resultados en datos que el modelo no ha visto. Aunque el modelo de 5 épocas alcanzó un 100 % de exactitud en validación, obtuvo una exactitud menor en prueba y tardó aproximadamente el doble de tiempo.
