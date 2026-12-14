# Whitted Ray Tracing
Implementa el algoritmo para ray tracing de Whitted en CPU, como parte del laboratorio de la materia Computación Gráfica.

<img width="2000" height="2000" alt="Imagen renderizada con el proyecto" src="https://github.com/user-attachments/assets/de1a7f04-8711-43eb-ab01-7976a7f37317" />

Para ejecutarlo, compilar el proyecto con `make` y correr el ejecutable resultante con `./main`. Al ejecutarlo se van a crear tres archivos: `foto.png` con la imagen resultante, `transparencia.png` que muesta qué puntos de la imagen presentan transparencia y `reflexion.png` que es análogo pero para reflexión.

La escena es configurable desde el archivo `escena.json`.
Se permite activar aliasing con cantidad de muestras por píxel configurable, cambiar la resolución de la imagen, configurar la cantidad de hilos a usar en el renderizado y la posición de cada objeto y fuente de luz, así como sus colores.

La imagen de arriba fue renderizada con 16 muestras por pixel, y con 2000x2000 píxeles. El archivo de escena para generarla es el que está en el repositorio.
