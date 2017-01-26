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
**esCabeceo** | pendiente
**cabeceo** | pendiente.

## Métodos

Método | Descripción
-------- | --------
**setBrazo(pAbertura, pLong)** | pendiente
**setAnteBrazo(pAbertura, pLong)** | pendiente
**setMuneca(pAbertura, pLong)** | pendiente
**posDK(ang1, ang2, ang3)** | pendiente
**posIK(vX, vY)** | pendiente
**posXYTray(vX, vY)** | pendiente
**getIK()** | pendiente


El resto de métodos definidos en la clase son los correspondientes setter y getter de los atributos de la misma.
