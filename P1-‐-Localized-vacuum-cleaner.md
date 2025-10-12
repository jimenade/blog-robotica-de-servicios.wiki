This is the blog of the first project: A localized vacuum cleaner.

## 1ª fase: Register the map

En esta fase necesitamos registrar el mapa, es decir correlacionar cada conjunto de coordenadas del mundo con cada pixel del mapa, en esta transformación genérica tenemos 4 incognitas, x, y, alfa y la escala, en nuestro caso z es irrelevante ya que la aspiradora esta siempre al nivel del suelo, para sacar la correspondencia usamos la siguiente formula: 

<img width="640" height="162" alt="image" src="https://github.com/user-attachments/assets/4ac713da-d1b6-496b-82ad-96f267439b64" />

He tomado 10 puntos tanto en el mundo como los correspondientes en el mapa, he optado por tomar tantos puntos para intentar minimizar lo máximo posible el error que pueda haber al tomar los puntos de forma no exacta en el mapa.

El cálculo de la matriz de traslacion y rotacion he decidido hacerlo en otro fichero con todos los puntos declarados y resolviendolo por mínimos cuadrados y el resultado de ejecutar ese código es el siguiente:

<img width="881" height="45" alt="image" src="https://github.com/user-attachments/assets/7e26b58d-62ed-49ef-bec3-5b14de01ed24" />

Donde a es s*cos(alfa), b es s*sen(alfa), mientras que tx y ty son la traslación en x y en y respectivamente.
  
En un principio asumimos alfa como pi/2 rad, para asi tener una rotación nula.
Teóricamente esos son los valores que deberñian fucnionar, pero prácticamente y debido a errores de medición van mejor los valores tx = 680 y ty = 580.

## 2ª fase: Making the cell grid

Primero dilatamos el mapa que hemos obtenido para poder tomar al robot como un punto y tener un margen de seguridad frente a obstáculos, la dilatación la hacemos con la función dilate() de OpenCV, donde tomamos la medida como un poco mas del radio del robot, en nuestro caso hemos tomado el tamaño de la rejilla como 25 px; por lo que he decidido que el margen sea de 13 px.

Para crear el mapa de rejilla calculamos el nº de filas y columnas dividiendo el número de pixeles entre el tamaño de celdas y quedándonos con el número entero, luego creamos una matriz nueva y rellena de 0 y por último con dos bucles for recorremos todo el mapa engrosado y el valor más frecuente en cada celda, es el valor que asignamos a cada celda.

Por ultimo pintamos de azul la celda en la que esta el robot.


## 3ª fase: BSA algorithm

Primero declaramos las direcciones prioritarias siendo en este orden: Norte, Este, Oeste y Sur. También creamos dos listas de visitados y puntos de retorno.

Luego creamos una funcion para ver si el siguiente punto al que ir es válido, es decir tiene valor 127 (no obstaculo y no visitado).

Lo siguiente es crear el algortimo BSA, donde creamos una pila de posiciones a explorar, de esta pila sacamos cada uno de las posiciones. De estas posiciones sacadas de la pila primero comprobamos si está en la lista de visitados y si está ahi y en la lista de puntos de retorno lo eliminamos de la lista de punto de retorno ya que nos interesa retornar a puntos no visitados.

Si el punto no está en la lista de visitados lo añadimos y buscamos los vecinos disponibles que hay para visitar, es decir, los que están en las direcciones predeterminadas y no han sido visitados y se añaden a un array auxiliar de vecinos.

Si el array vecinos tiene varios componentes y el punto no está en el array punto de retorno, ya que es un buen punto de retorno aquel que tiene varios vecinos a los que ir.

Por último si el array vecinos no está vacio se añaden a puntos a los que visitar en orden inverso para que se siga el orden de direccones prioritarias y si el array vecinos está vacío, es decir no hay ningun punto válido al que ir se va al último punto de retorno, es decir el más cercano.

Para ir a ese punto de retorno se debe generar una ruta con otro algoritmo de BSA donde se añade el punto de origen (donde está el robot) y el punto de destino (el punto de retorno).

## 4ª fase: Navigate
Para la navegacion creamos una fucnióny en ella declaramos unos valores de ganancias tanto para el movimiento en lineal como el movimiento angular, tambien calculamos la diferencia entre la casilla actual y la siguiente para ver en que direccion ir y por lo tanto si hay que girar, los giros en este caso son de pi/2 en pi/2.
Luego hay un bucle en el que se mide constantemente el error entre la orientacion actual y la desada y en otro bucle la posicion actual y deseada.
En esta funcion tambien pintamos por donde se va moviendo el robot.

