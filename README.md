# animacion_2d

Introducción
-

En este ejercicio se desarrolló una animación 2D utilizando Blender y Grease Pencil, tomando como base el dibujo de un dragón. A partir de una imagen de referencia colocada en la escena, se realizó el trazado del personaje y posteriormente se implementó un sistema de rig (esqueleto) para permitir su animación mediante la técnica de Puppet Animation.

se tomo como referencia a un video: https://youtu.be/_OBpZDl44hg?si=VCzkOh0bybx7bMvX

Creación del dibujo
-

Se comenzó insertando una imagen de referencia del dragón, la cual sirvió como guía para:

![descarga (4)](https://github.com/user-attachments/assets/c589d6f1-fc66-44e7-bfd3-58559e8f4ebe)

- Dibujar el contorno del personaje
- Definir proporciones y detalles

El dibujo se realizó en 2D utilizando:

- Líneas (contorno)
- Rellenos de color

Aplicación de materiales
-

Se utilizaron diferentes materiales para dar color y forma al dragón:

- Trazo negro (Stroke): para los contornos
quedando asi:

<img width="1154" height="330" alt="image" src="https://github.com/user-attachments/assets/1079170a-6702-4b5d-9f3c-cdb9be03d99d" />

- Rellenos (Fill):
  - Verde → cuerpo
  - Beige/amarillo → parte interna
  - Otros colores → detalles (cuernos, ojos, etc.)
quedando asi:

<img width="1158" height="331" alt="image" src="https://github.com/user-attachments/assets/923e04ad-fce7-47e8-bc9c-e9078bb21248" />

Esto permitió obtener un estilo tipo ilustración como el que se observa en la imagen.

Organización por capas
-

El personaje se dividió en varias capas para facilitar la animación:

- Cabeza
- Cuerpo
- Cola
- Extremidades

Cada una con:

- Línea (stroke)
- Relleno (fill)

Esto permite manipular cada parte de forma independiente.

<img width="361" height="122" alt="Captura de pantalla 2026-04-12 184356" src="https://github.com/user-attachments/assets/7289c81f-6819-42d6-9fa1-4665428f3b60" />

<img width="337" height="273" alt="Captura de pantalla 2026-04-12 184417" src="https://github.com/user-attachments/assets/352e1bf8-ac10-4f61-817d-109d98ae8451" />

Creación del rig (esqueleto)
- 

Se agregó una armadura (Armature) al personaje:

- Se colocaron huesos a lo largo del cuerpo del dragón
- Especialmente en:
  - Columna (cuerpo largo)
  - Cola
  - Cabeza

Esto permite que el dragón se pueda deformar de manera natural.

<img width="662" height="453" alt="image" src="https://github.com/user-attachments/assets/aad950d4-d349-4eac-ad13-c1b4f7dea8ef" />

<img width="341" height="179" alt="image" src="https://github.com/user-attachments/assets/3b92ae0c-409f-4536-a482-a3c9598f6fc8" />

Vinculación (Parenting)
-

El dibujo se conectó con los huesos:

Se usó:
```Ctrl + P → With Empty Groups```

Luego se asignaron los vértices a cada hueso (Vertex Groups)

Esto permite que cada parte del cuerpo siga el movimiento del hueso correspondiente.

Control de movimiento
-

Se utilizó el Pose Mode para manipular los huesos:
- Rotación (R)
- Movimiento (G)

Animación
-

La animación se realizó siguiendo la referencia visible en la imagen:

El dragón:
- Parte desde una posición base
- Se eleva y curva su cuerpo
- Genera un movimiento fluido tipo serpiente
- Sigue la forma de la imagen guía colocada debajo

Este movimiento se logra:

- Ajustando los huesos del cuerpo
- Creando keyframes en la línea de tiempo
quedando asi al final:

<img width="1918" height="589" alt="image" src="https://github.com/user-attachments/assets/b9d312ea-ec81-4122-a61b-03ec575beab2" />

Resultado final
-

<img width="831" height="570" alt="Captura de pantalla 2026-04-12 185726" src="https://github.com/user-attachments/assets/20c20884-0ed7-42a9-8cd8-4f14417bc616" />

<img width="850" height="631" alt="Captura de pantalla 2026-04-12 185805" src="https://github.com/user-attachments/assets/6e5ee155-a977-423e-bc1c-23a28a6dfadd" />

<img width="906" height="570" alt="Captura de pantalla 2026-04-12 185811" src="https://github.com/user-attachments/assets/2963fafa-4bbc-44ad-837c-0de8160a3c63" />

<img width="938" height="547" alt="Captura de pantalla 2026-04-12 185817" src="https://github.com/user-attachments/assets/b7347e7d-5a11-4c57-98f3-54493a3d5183" />

![descarga (4)](https://github.com/user-attachments/assets/6d7465ec-381c-4116-ad91-d2bbda433d7f)
<img width="897" height="448" alt="Captura de pantalla 2026-04-12 185822" src="https://github.com/user-attachments/assets/d0bc2a10-a23d-44d2-8efc-3e512d17788c" />
