Fichero Python que contiene las siguientes funciones:

Función | Descripción
--- | --- 
**mapeo(v, fl, fh, tl, th)** | realiza la misma tarea que la función map() de Arduino, o sea, reasigna un valor de entrada, desde un rango a otro. Toma el valor **v**, que estará comprendido entre los valores **fl** y **fh** y lo reasigna dentro del rango **tl** y **th**
**mapServo(val)** | Convierte un valor **val** que está comprendido entre **0** y **180** y lo reasigna dentro del rango **-90** y **90**
**getSPArduino()** | Devuelve el nombre del puerto Serie en el que se encuentra conectado una placa Arduino