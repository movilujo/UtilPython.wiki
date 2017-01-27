Define y controla un brazo robótico de 3 Grados de Libertad (3GL)

Esta clase hace uso de las clases `Articulacion`, `bresenham2D` y también los métodos descritos en misUtilidades.py

## Atributos

Atributo | Descripción
-------- | --------
**Brazo** | Objeto `Articulacion`
**Antebrazo** | Objeto `Articulacion`
**Muneca** | Objeto `Articulacion`
**X** | Posición actual en el eje X
**Y** | Posición actual en el eje Y
**H** | Altura en Z en la que se encuentra la primera articulación
**esCabeceo** | Indica si tiene cabeceo o no (Boolean). ¿Qué es el cabeceo? Si queremos que una extremidad,por ejemplo, la muñeca o última extremidad, su posición permanezca constante desde el punto de vista del observador, por ejemplo, que permanezca siempre paralela a la base.
**cabeceo** | En este atributo asignamos el angulo que queremos asignar al cabeceo de la muñeca.

## Métodos

Método | Descripción
-------- | --------
**Brazobot3GL(sp, alt, conCab='Y', angCab = 90)**| Constructor de la clase con el que creamos un Objeto Brazo de 3 Grados de libertad. Lo creamos pasandole el puerto serie y la Altura a la que se encuentra la primera articulación, el resto de parámetros están por defecto y solo los pasaremos si queremos cambiarlos.
**setBrazo(pAbertura, pLong)** | Definimos el Objeto Articulación llamado Brazo pasando su Abertura y longitud
**setAnteBrazo(pAbertura, pLong)** | Definimos el Objeto Articulación llamado Antebrazo pasando su Abertura y longitud
**setMuneca(pAbertura, pLong)** | Definimos el Objeto Articulación llamado Muneca pasando su Abertura y longitud
**posDK(ang1, ang2, ang3)** | Posiciona el brazo por Cinemática Directa, por lo que pasamos los 3 ángulos correspondientes a las tres articulaciones (angBrazo, angAntebrazo, angMuneca)
**posIK(vX, vY)** | Posicionamos el brazo por Cinemática Directa, por lo que pasamos las coordenadas X e Y de la posición a la que queremos que vaya el brazo. Lo hace directamente, por lo que el movimiento es brusco.
**posXYTray(vX, vY)** | Posicionamos el brazo por Cinemática Directa, igual que en el método anterior, pero lo realiza calculando trayectorias, por lo que los movimientos son mas suaves.
**getIK()** | Calcula los angulos que hay que poner en cada una de las articulaciones para mover el brazo a la posición que marca los atributos X e Y del Objeto. 


El resto de métodos definidos en la clase son los correspondientes setter y getter de los atributos de la misma.
