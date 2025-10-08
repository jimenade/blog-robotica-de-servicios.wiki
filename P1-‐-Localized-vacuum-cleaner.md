This is the blog of the first project: A localized vacuum cleaner.

Firstly We need to do the correspondence between the world coordinates and the map ones, we use this formule 

<img width="640" height="162" alt="image" src="https://github.com/user-attachments/assets/4ac713da-d1b6-496b-82ad-96f267439b64" />

and if we make a code and execute it the result of the coordinates we took is this:

<img width="576" height="162" alt="image" src="https://github.com/user-attachments/assets/9781cd7f-f3bc-4ca4-b2d3-11d90d3d5e47" />
  

## 2ª fase: Making the cell grid

Primero dilatamos el mapa que hemos obtenido para poder tomar al robot como un punto y tener un margen de seguridad frente a obstáculos, la dilatación la hacemos con la función dilate() de OpenCV.

Después creamos una matriz auxiliar del mismo tamaño en blanco, lo pponemos a 1 y multiplicamos por 127, ya que es el valor asignado al blanco, luego pintamos los pixeles de negro en la matriz aux que están en negro en el mapa

Luego calculamos el tamaño de otra matriz nueva, dividiendo el ancho y el alto del mapa entre el tamaño que hemos asigando la celda, cogemos el valor entero.

Luego en la nueva matriz de celdas con dos bucles for cogemos el bloque de cada celda, y definimos el valor de la celda como el mas frecuente en todos los piexeles que la componen.

Por ultimo pintamos de azul la celda en la que esta el robot.
