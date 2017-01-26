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
**Constructor** | Crea un nuevo objeto tipo Articulación para ello le pasaremos el objeto `Puerto Serie` y la identificación de la articulación. Ejemplo ```python
Brazo = Articulacion(sp, 'a')
'''
