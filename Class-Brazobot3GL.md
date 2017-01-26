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
**Constructor** | Crea un nuevo objeto tipo Articulación para ello le pasaremos el objeto `Puerto Serie` y la identificación de la articulación. Ejemplo ```Brazo = Articulacion(sp, 'a')```
**defArticulacion(vAbertura, vEje, vLong)** | Una vez creado el objeto `Articulacion`con este método completamos su descripción definiendo su **abertura**, el **eje de rotación** y su **longitud**.
**setAng(pAng)** | Mediante este método, asignamos el nuevo valor del ángulo a esta articulación. Es en este método donde se envía al puerto serie el comando correspondiente para actuar en ese servo.
**minAng()** | Devuelve el ángulo menor de la abertura de la articulación.
**maxAng()** | Devuelve el ángulo mayor de la abertura de la articulación.

El resto de métodos definidos en la clase son los correspondientes setter y getter de los atributos de la misma.
