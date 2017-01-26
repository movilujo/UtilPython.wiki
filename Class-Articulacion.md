Con esta clase se describe y controla las articulaciones de un brazo robótico, encargándose de enviar, a través del puerto serie, los comandos apropiados para mover los servos. Para ello, debe cargarse el firmware apropiado en la placa Arduino, capaz de interpretar dichos comandos.

### Inspiración

**Oscillator.py** -- Juan Gonzalez-Gomez (obijuan) [GitHub](https://github.com/Obijuan/ArduSnake/blob/master/python/Oscillator.py)

## Atributos

Atributo | Descripción
-------- | --------
**sp** | Objeto Serial Port
**Dir** | Identifica la articulación y se envía como parte del comando, para identificar el servo que hay que mover. Se utilizan las letras minúsculas empezando por la 'a' (a, b, c...).
**abertura** | Objeto tipo lista con los valores del menor y mayor ángulo que puede tomar el servor.
**eje** | Identifica el eje de un sistema de 3D alrededor del cual se produce el giro de esa articulación.
**ang** | Almacena el ángulo en el que se encuentra la articulación
**lng** | Longitud de la articulación

## Métodos

Método | Descripción
-------- | --------
**Constructor** | Crea un nuevo objeto tipo Articulación para ello le pasaremos el objeto `Puerto Serie` y la identificación de la articulación. Ejemplo ```Brazo = Articulacion(sp, 'a')```
**defArticulacion(vAbertura, vEje, vLong)** | Una vez creado el objeto `Articulacion`con este método completamos su descripción definiendo su **abertura**, el **eje de rotación** y su **longitud**.
**setAng(pAng)** | Mediante este método, asignamos el nuevo valor del ángulo a esta articulación. Es en este método donde se envía al puerto serie el comando correspondiente para actuar en ese servo.
**minAng()** | Devuelve el ángulo menor de la abertura de la articulación.
**maxAng()** | Devuelve el ángulo mayor de la abertura de la articulación.

El resto de métodos definidos en la clase son los correspondientes setter y getter de los atributos de la misma.
