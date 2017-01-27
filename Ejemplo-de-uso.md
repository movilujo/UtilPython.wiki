
# Uso Librería para Brazos Roboticos con 3 Grados de Libertad
## Ejemplo uso de trayectorias bresenham2D con Cinemática Inversa
Cargamos las librerias que vamos a usar:
- **Brazobot3GL** es la librería que queremos probar
- **miUtilidades** es una librería en las que incluyo eso, métodos y utilidades para varias cosas


```python
from Brazobot3GL import Brazobot3GL
from serial import Serial
from ipywidgets import interact
import misUtilidades
import math
```

Obtenemos la conexión a nuestro Arduino
- Esta librería se ha hecho para que le pasemos la conexión al puerto serie donde esté nuestro arduino conectado, por lo que debemos tener uno.
- Con la función **misUtilidades.getSPArduino()** obtenemos automáticamente el puerto donde está conectado el arduino. Si, si, automáticamente, sin mirar puertos ni nada y está probado en MAC y Windows y con arduino UNO y Nano. 
    
**¡¡¡Completamente Plug&Play!!!**


```python
puertoSP = misUtilidades.getSPArduino()
sp = Serial(puertoSP, 19200)
```

    Conectado!!!
    

Creamos nuestro objeto <BrazoRobotico>. En el constructor le pasamos el puerto serie del arduino, la altura a la que se encuentra la primera articulación, Si hay cabeceo, y el angulo del cabeceo


```python
RA3GL = Brazobot3GL(sp, 514, 'Y', 0)
```

**Definimos las articulaciones** del Brazo Robotico


```python
RA3GL.setBrazo([0, 160],546)
RA3GL.setAnteBrazo([20, 180],854)
RA3GL.setMuneca([0, 180],455)
```

**Posicionamos el brazo robotico** en una posición cualquiera mediante Cinemática Inversa (X, Y)


```python
RA3GL.posIK(455, 1914)
```

    a0
    Grados Brazo: 0
    b90
    Grados AnteBrazo: 90
    c-90
    Grados Muneca: -90
    

Movemos el brazo a otra posición mediante **trayectorias de Bresenham de 2D** e IK


```python
RA3GL.posXYTray(882, 0)
```

    1915
    X: 455 Y: 1914
    a3
    Grados Brazo: 3
    b86
    Grados AnteBrazo: 86
    c-88
    Grados Muneca: -88
    X: 455 Y: 1913
    a4
    Grados Brazo: 4
    b84
    Grados AnteBrazo: 84
    c-88
    Grados Muneca: -88
    X: 455 Y: 1912
    a5
    Grados Brazo: 5
    b82
    Grados AnteBrazo: 82
    c-87
    Grados Muneca: -87
    X: 456 Y: 1911
    a5
    Grados Brazo: 5
    b81
    Grados AnteBrazo: 81
    c-86
    Grados Muneca: -86
    X: 456 Y: 1910
    a6
    Grados Brazo: 6
    b80
    Grados AnteBrazo: 80
    c-86
    Grados Muneca: -86
    X: 456 Y: 1909
    a7
    Grados Brazo: 7
    b79
    Grados AnteBrazo: 79
    c-86
    Grados Muneca: -86
    X: 456 Y: 1908
    a7
    Grados Brazo: 7
    b78
    Grados AnteBrazo: 78
    c-85
    Grados Muneca: -85
    X: 457 Y: 1907
    a8
    Grados Brazo: 8
    b77
    Grados AnteBrazo: 77
    c-85
    Grados Muneca: -85
    X: 457 Y: 1906
    a8
    Grados Brazo: 8
    b77
    Grados AnteBrazo: 77
    c-85
    Grados Muneca: -85
    X: 457 Y: 1905
    a8
    Grados Brazo: 8
    b76
    Grados AnteBrazo: 76
    c-84
    Grados Muneca: -84
    X: 457 Y: 1904
    a9
    Grados Brazo: 9
    b75
    Grados AnteBrazo: 75
    c-84
    Grados Muneca: -84
    X: 457 Y: 1903
    a9
    Grados Brazo: 9
    b75
    Grados AnteBrazo: 75
    c-84
    Grados Muneca: -84
    X: 458 Y: 1902
    a10
    Grados Brazo: 10
    b74
    Grados AnteBrazo: 74
    c-84
    Grados Muneca: -84
    X: 458 Y: 1901
    a10
    Grados Brazo: 10
    b73
    Grados AnteBrazo: 73
    c-83
    Grados Muneca: -83
    X: 458 Y: 1900
    a10
    Grados Brazo: 10
    b73
    Grados AnteBrazo: 73
    c-83
    Grados Muneca: -83
    X: 458 Y: 1899
    a11
    Grados Brazo: 11
    b72
    Grados AnteBrazo: 72
    c-83
    Grados Muneca: -83
    X: 459 Y: 1898
    a11
    Grados Brazo: 11
    b72
    Grados AnteBrazo: 72
    c-83
    Grados Muneca: -83
    X: 459 Y: 1897
    a11
    Grados Brazo: 11
    b71
    Grados AnteBrazo: 71
    c-82
    Grados Muneca: -82
    X: 459 Y: 1896
    a12
    Grados Brazo: 12
    b71
    Grados AnteBrazo: 71
    c-82
    Grados Muneca: -82
    X: 459 Y: 1895
    a12
    Grados Brazo: 12
    b70
    Grados AnteBrazo: 70
    c-82
    Grados Muneca: -82
    X: 459 Y: 1894
    a12
    Grados Brazo: 12
    b70
    Grados AnteBrazo: 70
    c-82
    Grados Muneca: -82
    X: 460 Y: 1893
    a13
    Grados Brazo: 13
    b69
    Grados AnteBrazo: 69
    c-82
    Grados Muneca: -82
    X: 460 Y: 1892
    a13
    Grados Brazo: 13
    b69
    Grados AnteBrazo: 69
    c-82
    Grados Muneca: -82
    X: 460 Y: 1891
    a13
    Grados Brazo: 13
    b68
    Grados AnteBrazo: 68
    c-81
    Grados Muneca: -81
    X: 460 Y: 1890
    a13
    Grados Brazo: 13
    b68
    Grados AnteBrazo: 68
    c-81
    Grados Muneca: -81
    X: 461 Y: 1889
    a14
    Grados Brazo: 14
    b67
    Grados AnteBrazo: 67
    c-81
    Grados Muneca: -81
    X: 461 Y: 1888
    a14
    Grados Brazo: 14
    b67
    Grados AnteBrazo: 67
    c-81
    Grados Muneca: -81
    X: 461 Y: 1887
    a14
    Grados Brazo: 14
    b66
    Grados AnteBrazo: 66
    c-81
    Grados Muneca: -81
    X: 461 Y: 1886
    a14
    Grados Brazo: 14
    b66
    Grados AnteBrazo: 66
    c-80
    Grados Muneca: -80
    X: 461 Y: 1885
    a15
    Grados Brazo: 15
    b66
    Grados AnteBrazo: 66
    c-80
    Grados Muneca: -80
    X: 462 Y: 1884
    a15
    Grados Brazo: 15
    b65
    Grados AnteBrazo: 65
    c-80
    Grados Muneca: -80
    X: 462 Y: 1883
    a15
    Grados Brazo: 15
    b65
    Grados AnteBrazo: 65
    c-80
    Grados Muneca: -80
    X: 462 Y: 1882
    a15
    Grados Brazo: 15
    b64
    Grados AnteBrazo: 64
    c-80
    Grados Muneca: -80
    X: 462 Y: 1881
    a16
    Grados Brazo: 16
    b64
    Grados AnteBrazo: 64
    c-80
    Grados Muneca: -80
    X: 463 Y: 1880
    a16
    Grados Brazo: 16
    b64
    Grados AnteBrazo: 64
    c-79
    Grados Muneca: -79
    X: 463 Y: 1879
    a16
    Grados Brazo: 16
    b63
    Grados AnteBrazo: 63
    c-79
    Grados Muneca: -79
    X: 463 Y: 1878
    a16
    Grados Brazo: 16
    b63
    Grados AnteBrazo: 63
    c-79
    Grados Muneca: -79
    X: 463 Y: 1877
    a16
    Grados Brazo: 16
    b63
    Grados AnteBrazo: 63
    c-79
    Grados Muneca: -79
    X: 463 Y: 1876
    a17
    Grados Brazo: 17
    b62
    Grados AnteBrazo: 62
    c-79
    Grados Muneca: -79
    X: 464 Y: 1875
    a17
    Grados Brazo: 17
    b62
    Grados AnteBrazo: 62
    c-79
    Grados Muneca: -79
    X: 464 Y: 1874
    a17
    Grados Brazo: 17
    b61
    Grados AnteBrazo: 61
    c-79
    Grados Muneca: -79
    X: 464 Y: 1873
    a17
    Grados Brazo: 17
    b61
    Grados AnteBrazo: 61
    c-78
    Grados Muneca: -78
    X: 464 Y: 1872
    a17
    Grados Brazo: 17
    b61
    Grados AnteBrazo: 61
    c-78
    Grados Muneca: -78
    X: 465 Y: 1871
    a18
    Grados Brazo: 18
    b60
    Grados AnteBrazo: 60
    c-78
    Grados Muneca: -78
    X: 465 Y: 1870
    a18
    Grados Brazo: 18
    b60
    Grados AnteBrazo: 60
    c-78
    Grados Muneca: -78
    X: 465 Y: 1869
    a18
    Grados Brazo: 18
    b60
    Grados AnteBrazo: 60
    c-78
    Grados Muneca: -78
    X: 465 Y: 1868
    a18
    Grados Brazo: 18
    b59
    Grados AnteBrazo: 59
    c-78
    Grados Muneca: -78
    X: 465 Y: 1867
    a18
    Grados Brazo: 18
    b59
    Grados AnteBrazo: 59
    c-78
    Grados Muneca: -78
    X: 466 Y: 1866
    a19
    Grados Brazo: 19
    b59
    Grados AnteBrazo: 59
    c-77
    Grados Muneca: -77
    X: 466 Y: 1865
    a19
    Grados Brazo: 19
    b59
    Grados AnteBrazo: 59
    c-77
    Grados Muneca: -77
    X: 466 Y: 1864
    a19
    Grados Brazo: 19
    b58
    Grados AnteBrazo: 58
    c-77
    Grados Muneca: -77
    X: 466 Y: 1863
    a19
    Grados Brazo: 19
    b58
    Grados AnteBrazo: 58
    c-77
    Grados Muneca: -77
    X: 467 Y: 1862
    a19
    Grados Brazo: 19
    b58
    Grados AnteBrazo: 58
    c-77
    Grados Muneca: -77
    X: 467 Y: 1861
    a20
    Grados Brazo: 20
    b57
    Grados AnteBrazo: 57
    c-77
    Grados Muneca: -77
    X: 467 Y: 1860
    a20
    Grados Brazo: 20
    b57
    Grados AnteBrazo: 57
    c-77
    Grados Muneca: -77
    X: 467 Y: 1859
    a20
    Grados Brazo: 20
    b57
    Grados AnteBrazo: 57
    c-77
    Grados Muneca: -77
    X: 467 Y: 1858
    a20
    Grados Brazo: 20
    b56
    Grados AnteBrazo: 56
    c-76
    Grados Muneca: -76
    X: 468 Y: 1857
    a20
    Grados Brazo: 20
    b56
    Grados AnteBrazo: 56
    c-76
    Grados Muneca: -76
    X: 468 Y: 1856
    a20
    Grados Brazo: 20
    b56
    Grados AnteBrazo: 56
    c-76
    Grados Muneca: -76
    X: 468 Y: 1855
    a21
    Grados Brazo: 21
    b55
    Grados AnteBrazo: 55
    c-76
    Grados Muneca: -76
    X: 468 Y: 1854
    a21
    Grados Brazo: 21
    b55
    Grados AnteBrazo: 55
    c-76
    Grados Muneca: -76
    X: 469 Y: 1853
    a21
    Grados Brazo: 21
    b55
    Grados AnteBrazo: 55
    c-76
    Grados Muneca: -76
    X: 469 Y: 1852
    a21
    Grados Brazo: 21
    b55
    Grados AnteBrazo: 55
    c-76
    Grados Muneca: -76
    X: 469 Y: 1851
    a21
    Grados Brazo: 21
    b54
    Grados AnteBrazo: 54
    c-76
    Grados Muneca: -76
    X: 469 Y: 1850
    a21
    Grados Brazo: 21
    b54
    Grados AnteBrazo: 54
    c-75
    Grados Muneca: -75
    X: 470 Y: 1849
    a22
    Grados Brazo: 22
    b54
    Grados AnteBrazo: 54
    c-75
    Grados Muneca: -75
    X: 470 Y: 1848
    a22
    Grados Brazo: 22
    b54
    Grados AnteBrazo: 54
    c-75
    Grados Muneca: -75
    X: 470 Y: 1847
    a22
    Grados Brazo: 22
    b53
    Grados AnteBrazo: 53
    c-75
    Grados Muneca: -75
    X: 470 Y: 1846
    a22
    Grados Brazo: 22
    b53
    Grados AnteBrazo: 53
    c-75
    Grados Muneca: -75
    X: 470 Y: 1845
    a22
    Grados Brazo: 22
    b53
    Grados AnteBrazo: 53
    c-75
    Grados Muneca: -75
    X: 471 Y: 1844
    a22
    Grados Brazo: 22
    b52
    Grados AnteBrazo: 52
    c-75
    Grados Muneca: -75
    X: 471 Y: 1843
    a23
    Grados Brazo: 23
    b52
    Grados AnteBrazo: 52
    c-75
    Grados Muneca: -75
    X: 471 Y: 1842
    a23
    Grados Brazo: 23
    b52
    Grados AnteBrazo: 52
    c-75
    Grados Muneca: -75
    X: 471 Y: 1841
    a23
    Grados Brazo: 23
    b52
    Grados AnteBrazo: 52
    c-74
    Grados Muneca: -74
    X: 472 Y: 1840
    a23
    Grados Brazo: 23
    b51
    Grados AnteBrazo: 51
    c-74
    Grados Muneca: -74
    X: 472 Y: 1839
    a23
    Grados Brazo: 23
    b51
    Grados AnteBrazo: 51
    c-74
    Grados Muneca: -74
    X: 472 Y: 1838
    a23
    Grados Brazo: 23
    b51
    Grados AnteBrazo: 51
    c-74
    Grados Muneca: -74
    X: 472 Y: 1837
    a23
    Grados Brazo: 23
    b51
    Grados AnteBrazo: 51
    c-74
    Grados Muneca: -74
    X: 472 Y: 1836
    a24
    Grados Brazo: 24
    b50
    Grados AnteBrazo: 50
    c-74
    Grados Muneca: -74
    X: 473 Y: 1835
    a24
    Grados Brazo: 24
    b50
    Grados AnteBrazo: 50
    c-74
    Grados Muneca: -74
    X: 473 Y: 1834
    a24
    Grados Brazo: 24
    b50
    Grados AnteBrazo: 50
    c-74
    Grados Muneca: -74
    X: 473 Y: 1833
    a24
    Grados Brazo: 24
    b50
    Grados AnteBrazo: 50
    c-74
    Grados Muneca: -74
    X: 473 Y: 1832
    a24
    Grados Brazo: 24
    b49
    Grados AnteBrazo: 49
    c-74
    Grados Muneca: -74
    X: 474 Y: 1831
    a24
    Grados Brazo: 24
    b49
    Grados AnteBrazo: 49
    c-73
    Grados Muneca: -73
    X: 474 Y: 1830
    a24
    Grados Brazo: 24
    b49
    Grados AnteBrazo: 49
    c-73
    Grados Muneca: -73
    X: 474 Y: 1829
    a25
    Grados Brazo: 25
    b49
    Grados AnteBrazo: 49
    c-73
    Grados Muneca: -73
    X: 474 Y: 1828
    a25
    Grados Brazo: 25
    b48
    Grados AnteBrazo: 48
    c-73
    Grados Muneca: -73
    X: 474 Y: 1827
    a25
    Grados Brazo: 25
    b48
    Grados AnteBrazo: 48
    c-73
    Grados Muneca: -73
    X: 475 Y: 1826
    a25
    Grados Brazo: 25
    b48
    Grados AnteBrazo: 48
    c-73
    Grados Muneca: -73
    X: 475 Y: 1825
    a25
    Grados Brazo: 25
    b48
    Grados AnteBrazo: 48
    c-73
    Grados Muneca: -73
    X: 475 Y: 1824
    a25
    Grados Brazo: 25
    b47
    Grados AnteBrazo: 47
    c-73
    Grados Muneca: -73
    X: 475 Y: 1823
    a25
    Grados Brazo: 25
    b47
    Grados AnteBrazo: 47
    c-73
    Grados Muneca: -73
    X: 476 Y: 1822
    a26
    Grados Brazo: 26
    b47
    Grados AnteBrazo: 47
    c-73
    Grados Muneca: -73
    X: 476 Y: 1821
    a26
    Grados Brazo: 26
    b47
    Grados AnteBrazo: 47
    c-72
    Grados Muneca: -72
    X: 476 Y: 1820
    a26
    Grados Brazo: 26
    b46
    Grados AnteBrazo: 46
    c-72
    Grados Muneca: -72
    X: 476 Y: 1819
    a26
    Grados Brazo: 26
    b46
    Grados AnteBrazo: 46
    c-72
    Grados Muneca: -72
    X: 476 Y: 1818
    a26
    Grados Brazo: 26
    b46
    Grados AnteBrazo: 46
    c-72
    Grados Muneca: -72
    X: 477 Y: 1817
    a26
    Grados Brazo: 26
    b46
    Grados AnteBrazo: 46
    c-72
    Grados Muneca: -72
    X: 477 Y: 1816
    a26
    Grados Brazo: 26
    
    Grados AnteBrazo: 46
    c-72
    Grados Muneca: -72
    X: 477 Y: 1815
    a27
    Grados Brazo: 27
    b45
    Grados AnteBrazo: 45
    c-72
    Grados Muneca: -72
    X: 477 Y: 1814
    a27
    Grados Brazo: 27
    b45
    Grados AnteBrazo: 45
    c-72
    Grados Muneca: -72
    X: 478 Y: 1813
    a27
    Grados Brazo: 27
    b45
    Grados AnteBrazo: 45
    c-72
    Grados Muneca: -72
    X: 478 Y: 1812
    a27
    Grados Brazo: 27
    b45
    Grados AnteBrazo: 45
    c-72
    Grados Muneca: -72
    X: 478 Y: 1811
    a27
    Grados Brazo: 27
    b44
    Grados AnteBrazo: 44
    c-71
    Grados Muneca: -71
    X: 478 Y: 1810
    a27
    Grados Brazo: 27
    b44
    Grados AnteBrazo: 44
    c-71
    Grados Muneca: -71
    X: 478 Y: 1809
    a27
    Grados Brazo: 27
    b44
    Grados AnteBrazo: 44
    c-71
    Grados Muneca: -71
    X: 479 Y: 1808
    a27
    Grados Brazo: 27
    b44
    Grados AnteBrazo: 44
    c-71
    Grados Muneca: -71
    X: 479 Y: 1807
    a28
    Grados Brazo: 28
    b44
    Grados AnteBrazo: 44
    c-71
    Grados Muneca: -71
    X: 479 Y: 1806
    a28
    Grados Brazo: 28
    b43
    Grados AnteBrazo: 43
    c-71
    Grados Muneca: -71
    X: 479 Y: 1805
    a28
    Grados Brazo: 28
    b43
    Grados AnteBrazo: 43
    c-71
    Grados Muneca: -71
    X: 480 Y: 1804
    a28
    Grados Brazo: 28
    b43
    Grados AnteBrazo: 43
    c-71
    Grados Muneca: -71
    X: 480 Y: 1803
    a28
    Grados Brazo: 28
    b43
    Grados AnteBrazo: 43
    c-71
    Grados Muneca: -71
    X: 480 Y: 1802
    a28
    Grados Brazo: 28
    b42
    Grados AnteBrazo: 42
    c-71
    Grados Muneca: -71
    X: 480 Y: 1801
    a28
    Grados Brazo: 28
    b42
    Grados AnteBrazo: 42
    c-71
    Grados Muneca: -71
    X: 480 Y: 1800
    a28
    Grados Brazo: 28
    b42
    Grados AnteBrazo: 42
    c-70
    Grados Muneca: -70
    X: 481 Y: 1799
    a29
    Grados Brazo: 29
    b42
    Grados AnteBrazo: 42
    c-70
    Grados Muneca: -70
    X: 481 Y: 1798
    a29
    Grados Brazo: 29
    b42
    Grados AnteBrazo: 42
    c-70
    Grados Muneca: -70
    X: 481 Y: 1797
    a29
    Grados Brazo: 29
    b41
    Grados AnteBrazo: 41
    c-70
    Grados Muneca: -70
    X: 481 Y: 1796
    a29
    Grados Brazo: 29
    b41
    Grados AnteBrazo: 41
    c-70
    Grados Muneca: -70
    X: 482 Y: 1795
    a29
    Grados Brazo: 29
    b41
    Grados AnteBrazo: 41
    c-70
    Grados Muneca: -70
    X: 482 Y: 1794
    a29
    Grados Brazo: 29
    b41
    Grados AnteBrazo: 41
    c-70
    Grados Muneca: -70
    X: 482 Y: 1793
    a29
    Grados Brazo: 29
    b41
    Grados AnteBrazo: 41
    c-70
    Grados Muneca: -70
    X: 482 Y: 1792
    a29
    Grados Brazo: 29
    b40
    Grados AnteBrazo: 40
    c-70
    Grados Muneca: -70
    X: 482 Y: 1791
    a29
    Grados Brazo: 29
    b40
    Grados AnteBrazo: 40
    c-70
    Grados Muneca: -70
    X: 483 Y: 1790
    a30
    Grados Brazo: 30
    b40
    Grados AnteBrazo: 40
    c-70
    Grados Muneca: -70
    X: 483 Y: 1789
    a30
    Grados Brazo: 30
    b40
    Grados AnteBrazo: 40
    c-70
    Grados Muneca: -70
    X: 483 Y: 1788
    a30
    Grados Brazo: 30
    b40
    Grados AnteBrazo: 40
    c-69
    Grados Muneca: -69
    X: 483 Y: 1787
    a30
    Grados Brazo: 30
    b39
    Grados AnteBrazo: 39
    c-69
    Grados Muneca: -69
    X: 484 Y: 1786
    a30
    Grados Brazo: 30
    b39
    Grados AnteBrazo: 39
    c-69
    Grados Muneca: -69
    X: 484 Y: 1785
    a30
    Grados Brazo: 30
    b39
    Grados AnteBrazo: 39
    c-69
    Grados Muneca: -69
    X: 484 Y: 1784
    a30
    Grados Brazo: 30
    b39
    Grados AnteBrazo: 39
    c-69
    Grados Muneca: -69
    X: 484 Y: 1783
    a30
    Grados Brazo: 30
    b39
    Grados AnteBrazo: 39
    c-69
    Grados Muneca: -69
    X: 484 Y: 1782
    a31
    Grados Brazo: 31
    b38
    Grados AnteBrazo: 38
    c-69
    Grados Muneca: -69
    X: 485 Y: 1781
    a31
    Grados Brazo: 31
    b38
    Grados AnteBrazo: 38
    c-69
    Grados Muneca: -69
    X: 485 Y: 1780
    a31
    Grados Brazo: 31
    b38
    Grados AnteBrazo: 38
    c-69
    Grados Muneca: -69
    X: 485 Y: 1779
    a31
    Grados Brazo: 31
    b38
    Grados AnteBrazo: 38
    c-69
    Grados Muneca: -69
    X: 485 Y: 1778
    a31
    Grados Brazo: 31
    b38
    Grados AnteBrazo: 38
    c-69
    Grados Muneca: -69
    X: 486 Y: 1777
    a31
    Grados Brazo: 31
    b37
    Grados AnteBrazo: 37
    c-68
    Grados Muneca: -68
    X: 486 Y: 1776
    a31
    Grados Brazo: 31
    b37
    Grados AnteBrazo: 37
    c-68
    Grados Muneca: -68
    X: 486 Y: 1775
    a31
    Grados Brazo: 31
    b37
    Grados AnteBrazo: 37
    c-68
    Grados Muneca: -68
    X: 486 Y: 1774
    a31
    Grados Brazo: 31
    b37
    Grados AnteBrazo: 37
    c-68
    Grados Muneca: -68
    X: 486 Y: 1773
    a32
    Grados Brazo: 32
    b37
    Grados AnteBrazo: 37
    c-68
    Grados Muneca: -68
    X: 487 Y: 1772
    a32
    Grados Brazo: 32
    b36
    Grados AnteBrazo: 36
    c-68
    Grados Muneca: -68
    X: 487 Y: 1771
    a32
    Grados Brazo: 32
    b36
    Grados AnteBrazo: 36
    c-68
    Grados Muneca: -68
    X: 487 Y: 1770
    a32
    Grados Brazo: 32
    b36
    Grados AnteBrazo: 36
    c-68
    Grados Muneca: -68
    X: 487 Y: 1769
    a32
    Grados Brazo: 32
    b36
    Grados AnteBrazo: 36
    c-68
    Grados Muneca: -68
    X: 488 Y: 1768
    a32
    Grados Brazo: 32
    b36
    Grados AnteBrazo: 36
    c-68
    Grados Muneca: -68
    X: 488 Y: 1767
    a32
    Grados Brazo: 32
    b35
    Grados AnteBrazo: 35
    c-68
    Grados Muneca: -68
    X: 488 Y: 1766
    a32
    Grados Brazo: 32
    b35
    Grados AnteBrazo: 35
    c-68
    Grados Muneca: -68
    X: 488 Y: 1765
    a32
    Grados Brazo: 32
    b35
    Grados AnteBrazo: 35
    c-68
    Grados Muneca: -68
    X: 488 Y: 1764
    a33
    Grados Brazo: 33
    b35
    Grados AnteBrazo: 35
    c-67
    Grados Muneca: -67
    X: 489 Y: 1763
    a33
    Grados Brazo: 33
    b35
    Grados AnteBrazo: 35
    c-67
    Grados Muneca: -67
    X: 489 Y: 1762
    a33
    Grados Brazo: 33
    b35
    Grados AnteBrazo: 35
    c-67
    Grados Muneca: -67
    X: 489 Y: 1761
    a33
    Grados Brazo: 33
    b34
    Grados AnteBrazo: 34
    c-67
    Grados Muneca: -67
    X: 489 Y: 1760
    a33
    Grados Brazo: 33
    b34
    Grados AnteBrazo: 34
    c-67
    Grados Muneca: -67
    X: 490 Y: 1759
    a33
    Grados Brazo: 33
    b34
    Grados AnteBrazo: 34
    c-67
    Grados Muneca: -67
    X: 490 Y: 1758
    a33
    Grados Brazo: 33
    b34
    Grados AnteBrazo: 34
    c-67
    Grados Muneca: -67
    X: 490 Y: 1757
    a33
    Grados Brazo: 33
    b34
    Grados AnteBrazo: 34
    c-67
    Grados Muneca: -67
    X: 490 Y: 1756
    a33
    Grados Brazo: 33
    b33
    Grados AnteBrazo: 33
    c-67
    Grados Muneca: -67
    X: 490 Y: 1755
    a33
    Grados Brazo: 33
    b33
    Grados AnteBrazo: 33
    c-67
    Grados Muneca: -67
    X: 491 Y: 1754
    a34
    Grados Brazo: 34
    b33
    Grados AnteBrazo: 33
    c-67
    Grados Muneca: -67
    X: 491 Y: 1753
    a34
    Grados Brazo: 34
    b33
    Grados AnteBrazo: 33
    c-67
    Grados Muneca: -67
    X: 491 Y: 1752
    a34
    Grados Brazo: 34
    b33
    Grados AnteBrazo: 33
    c-67
    Grados Muneca: -67
    X: 491 Y: 1751
    a34
    Grados Brazo: 34
    b33
    Grados AnteBrazo: 33
    c-66
    Grados Muneca: -66
    X: 492 Y: 1750
    a34
    Grados Brazo: 34
    b32
    Grados AnteBrazo: 32
    c-66
    Grados Muneca: -66
    X: 492 Y: 1749
    a34
    Grados Brazo: 34
    b32
    Grados AnteBrazo: 32
    c-66
    Grados Muneca: -66
    X: 492 Y: 1748
    a34
    Grados Brazo: 34
    b32
    Grados AnteBrazo: 32
    c-66
    Grados Muneca: -66
    X: 492 Y: 1747
    a34
    Grados Brazo: 34
    b32
    Grados AnteBrazo: 32
    c-66
    Grados Muneca: -66
    X: 492 Y: 1746
    a34
    Grados Brazo: 34
    b32
    Grados AnteBrazo: 32
    c-66
    Grados Muneca: -66
    X: 493 Y: 1745
    a35
    Grados Brazo: 35
    b31
    Grados AnteBrazo: 31
    c-66
    Grados Muneca: -66
    X: 493 Y: 1744
    a35
    Grados Brazo: 35
    b31
    Grados AnteBrazo: 31
    c-66
    Grados Muneca: -66
    X: 493 Y: 1743
    a35
    Grados Brazo: 35
    b31
    Grados AnteBrazo: 31
    c-66
    Grados Muneca: -66
    X: 493 Y: 1742
    a35
    Grados Brazo: 35
    b31
    Grados AnteBrazo: 31
    c-66
    Grados Muneca: -66
    X: 494 Y: 1741
    a35
    Grados Brazo: 35
    b31
    Grados AnteBrazo: 31
    c-66
    Grados Muneca: -66
    X: 494 Y: 1740
    a35
    Grados Brazo: 35
    b31
    Grados AnteBrazo: 31
    c-66
    Grados Muneca: -66
    X: 494 Y: 1739
    a35
    Grados Brazo: 35
    b30
    Grados AnteBrazo: 30
    c-66
    Grados Muneca: -66
    X: 494 Y: 1738
    a35
    Grados Brazo: 35
    b30
    Grados AnteBrazo: 30
    c-66
    Grados Muneca: -66
    X: 494 Y: 1737
    a35
    Grados Brazo: 35
    b30
    Grados AnteBrazo: 30
    c-65
    Grados Muneca: -65
    X: 495 Y: 1736
    a35
    Grados Brazo: 35
    b30
    Grados AnteBrazo: 30
    c-65
    Grados Muneca: -65
    X: 495 Y: 1735
    a36
    Grados Brazo: 36
    b30
    Grados AnteBrazo: 30
    c-65
    Grados Muneca: -65
    X: 495 Y: 1734
    a36
    Grados Brazo: 36
    b30
    Grados AnteBrazo: 30
    c-65
    Grados Muneca: -65
    X: 495 Y: 1733
    a36
    Grados Brazo: 36
    b29
    Grados AnteBrazo: 29
    c-65
    Grados Muneca: -65
    X: 496 Y: 1732
    a36
    Grados Brazo: 36
    b29
    Grados AnteBrazo: 29
    c-65
    Grados Muneca: -65
    X: 496 Y: 1731
    a36
    Grados Brazo: 36
    b29
    Grados AnteBrazo: 29
    c-65
    Grados Muneca: -65
    X: 496 Y: 1730
    a36
    Grados Brazo: 36
    b29
    Grados AnteBrazo: 29
    c-65
    Grados Muneca: -65
    X: 496 Y: 1729
    a36
    Grados Brazo: 36
    b29
    Grados AnteBrazo: 29
    c-65
    Grados Muneca: -65
    X: 496 Y: 1728
    a36
    Grados Brazo: 36
    b29
    Grados AnteBrazo: 29
    c-65
    Grados Muneca: -65
    X: 497 Y: 1727
    a36
    Grados Brazo: 36
    b28
    Grados AnteBrazo: 28
    c-65
    Grados Muneca: -65
    X: 497 Y: 1726
    a36
    Grados Brazo: 36
    b28
    Grados AnteBrazo: 28
    c-65
    Grados Muneca: -65
    X: 497 Y: 1725
    a37
    Grados Brazo: 37
    b28
    Grados AnteBrazo: 28
    c-65
    Grados Muneca: -65
    X: 497 Y: 1724
    a37
    Grados Brazo: 37
    b28
    Grados AnteBrazo: 28
    c-64
    Grados Muneca: -64
    X: 498 Y: 1723
    a37
    Grados Brazo: 37
    b28
    Grados AnteBrazo: 28
    c-64
    Grados Muneca: -64
    X: 498 Y: 1722
    a37
    Grados Brazo: 37
    b28
    Grados AnteBrazo: 28
    c-64
    Grados Muneca: -64
    X: 498 Y: 1721
    a37
    Grados Brazo: 37
    b27
    Grados AnteBrazo: 27
    c-64
    Grados Muneca: -64
    X: 498 Y: 1720
    a37
    Grados Brazo: 37
    b27
    Grados AnteBrazo: 27
    c-64
    Grados Muneca: -64
    X: 499 Y: 1719
    a37
    Grados Brazo: 37
    b27
    Grados AnteBrazo: 27
    c-64
    Grados Muneca: -64
    X: 499 Y: 1718
    a37
    Grados Brazo: 37
    b27
    Grados AnteBrazo: 27
    c-64
    Grados Muneca: -64
    X: 499 Y: 1717
    a37
    Grados Brazo: 37
    b27
    Grados AnteBrazo: 27
    c-64
    Grados Muneca: -64
    X: 499 Y: 1716
    a37
    Grados Brazo: 37
    b27
    Grados AnteBrazo: 27
    c-64
    Grados Muneca: -64
    X: 499 Y: 1715
    a37
    Grados Brazo: 37
    b26
    Grados AnteBrazo: 26
    c-64
    Grados Muneca: -64
    X: 500 Y: 1714
    a38
    Grados Brazo: 38
    b26
    Grados AnteBrazo: 26
    c-64
    Grados Muneca: -64
    X: 500 Y: 1713
    a38
    Grados Brazo: 38
    b26
    Grados AnteBrazo: 26
    c-64
    Grados Muneca: -64
    X: 500 Y: 1712
    a38
    Grados Brazo: 38
    b26
    Grados AnteBrazo: 26
    c-64
    Grados Muneca: -64
    X: 500 Y: 1711
    a38
    Grados Brazo: 38
    b26
    Grados AnteBrazo: 26
    c-64
    Grados Muneca: -64
    X: 501 Y: 1710
    a38
    Grados Brazo: 38
    b26
    Grados AnteBrazo: 26
    c-63
    Grados Muneca: -63
    X: 501 Y: 1709
    a38
    Grados Brazo: 38
    b25
    Grados AnteBrazo: 25
    c-63
    Grados Muneca: -63
    X: 501 Y: 1708
    a38
    Grados Brazo: 38
    b25
    Grados AnteBrazo: 25
    c-63
    Grados Muneca: -63
    X: 501 Y: 1707
    a38
    Grados Brazo: 38
    b25
    Grados AnteBrazo: 25
    c-63
    Grados Muneca: -63
    X: 501 Y: 1706
    a38
    Grados Brazo: 38
    b25
    Grados AnteBrazo: 25
    c-63
    Grados Muneca: -63
    X: 502 Y: 1705
    a38
    Grados Brazo: 38
    b25
    Grados AnteBrazo: 25
    c-63
    Grados Muneca: -63
    X: 502 Y: 1704
    a38
    Grados Brazo: 38
    b25
    Grados AnteBrazo: 25
    c-63
    Grados Muneca: -63
    X: 502 Y: 1703
    a39
    Grados Brazo: 39
    b24
    Grados AnteBrazo: 24
    c-63
    Grados Muneca: -63
    X: 502 Y: 1702
    a39
    Grados Brazo: 39
    b24
    Grados AnteBrazo: 24
    c-63
    Grados Muneca: -63
    X: 503 Y: 1701
    a39
    Grados Brazo: 39
    b24
    Grados AnteBrazo: 24
    c-63
    Grados Muneca: -63
    X: 503 Y: 1700
    a39
    Grados Brazo: 39
    b24
    Grados AnteBrazo: 24
    c-63
    Grados Muneca: -63
    X: 503 Y: 1699
    a39
    Grados Brazo: 39
    b24
    Grados AnteBrazo: 24
    c-63
    Grados Muneca: -63
    X: 503 Y: 1698
    a39
    Grados Brazo: 39
    b24
    Grados AnteBrazo: 24
    c-63
    Grados Muneca: -63
    X: 503 Y: 1697
    a39
    Grados Brazo: 39
    b24
    Grados AnteBrazo: 24
    c-63
    Grados Muneca: -63
    X: 504 Y: 1696
    a39
    Grados Brazo: 39
    b23
    Grados AnteBrazo: 23
    c-63
    Grados Muneca: -63
    X: 504 Y: 1695
    a39
    Grados Brazo: 39
    b23
    Grados AnteBrazo: 23
    c-62
    Grados Muneca: -62
    X: 504 Y: 1694
    a39
    Grados Brazo: 39
    b23
    Grados AnteBrazo: 23
    c-62
    Grados Muneca: -62
    X: 504 Y: 1693
    a39
    Grados Brazo: 39
    b23
    Grados AnteBrazo: 23
    c-62
    Grados Muneca: -62
    X: 505 Y: 1692
    a40
    Grados Brazo: 40
    b23
    Grados AnteBrazo: 23
    c-62
    Grados Muneca: -62
    X: 505 Y: 1691
    a40
    Grados Brazo: 40
    b23
    Grados AnteBrazo: 23
    c-62
    Grados Muneca: -62
    X: 505 Y: 1690
    a40
    Grados Brazo: 40
    b22
    Grados AnteBrazo: 22
    c-62
    Grados Muneca: -62
    X: 505 Y: 1689
    a40
    Grados Brazo: 40
    b22
    Grados AnteBrazo: 22
    c-62
    Grados Muneca: -62
    X: 505 Y: 1688
    a40
    Grados Brazo: 40
    b22
    Grados AnteBrazo: 22
    c-62
    Grados Muneca: -62
    X: 506 Y: 1687
    a40
    Grados Brazo: 40
    b22
    Grados AnteBrazo: 22
    c-62
    Grados Muneca: -62
    X: 506 Y: 1686
    a40
    Grados Brazo: 40
    b22
    Grados AnteBrazo: 22
    c-62
    Grados Muneca: -62
    X: 506 Y: 1685
    a40
    Grados Brazo: 40
    b22
    Grados AnteBrazo: 22
    c-62
    Grados Muneca: -62
    X: 506 Y: 1684
    a40
    Grados Brazo: 40
    b22
    Grados AnteBrazo: 22
    c-62
    Grados Muneca: -62
    X: 507 Y: 1683
    a40
    Grados Brazo: 40
    b21
    Grados AnteBrazo: 21
    c-62
    Grados Muneca: -62
    X: 507 Y: 1682
    a40
    Grados Brazo: 40
    b21
    Grados AnteBrazo: 21
    c-62
    Grados Muneca: -62
    X: 507 Y: 1681
    a41
    Grados Brazo: 41
    b21
    Grados AnteBrazo: 21
    c-62
    Grados Muneca: -62
    X: 507 Y: 1680
    a41
    Grados Brazo: 41
    b21
    Grados AnteBrazo: 21
    c-62
    Grados Muneca: -62
    X: 507 Y: 1679
    a41
    Grados Brazo: 41
    b21
    Grados AnteBrazo: 21
    c-61
    Grados Muneca: -61
    X: 508 Y: 1678
    a41
    Grados Brazo: 41
    b21
    Grados AnteBrazo: 21
    c-61
    Grados Muneca: -61
    X: 508 Y: 1677
    a41
    Grados Brazo: 41
    b20
    Grados AnteBrazo: 20
    c-61
    Grados Muneca: -61
    X: 508 Y: 1676
    a41
    Grados Brazo: 41
    b20
    Grados AnteBrazo: 20
    c-61
    Grados Muneca: -61
    X: 508 Y: 1675
    a41
    Grados Brazo: 41
    b20
    Grados AnteBrazo: 20
    c-61
    Grados Muneca: -61
    X: 509 Y: 1674
    a41
    Grados Brazo: 41
    b20
    Grados AnteBrazo: 20
    c-61
    Grados Muneca: -61
    X: 509 Y: 1673
    a41
    Grados Brazo: 41
    b20
    Grados AnteBrazo: 20
    c-61
    Grados Muneca: -61
    X: 509 Y: 1672
    a41
    Grados Brazo: 41
    b20
    Grados AnteBrazo: 20
    c-61
    Grados Muneca: -61
    X: 509 Y: 1671
    a41
    Grados Brazo: 41
    b20
    Grados AnteBrazo: 20
    c-61
    Grados Muneca: -61
    X: 509 Y: 1670
    a41
    Grados Brazo: 41
    b19
    Grados AnteBrazo: 19
    c-61
    Grados Muneca: -61
    X: 510 Y: 1669
    a42
    Grados Brazo: 42
    b19
    Grados AnteBrazo: 19
    c-61
    Grados Muneca: -61
    X: 510 Y: 1668
    a42
    Grados Brazo: 42
    b19
    Grados AnteBrazo: 19
    c-61
    Grados Muneca: -61
    X: 510 Y: 1667
    a42
    Grados Brazo: 42
    b19
    Grados AnteBrazo: 19
    c-61
    Grados Muneca: -61
    X: 510 Y: 1666
    a42
    Grados Brazo: 42
    b19
    Grados AnteBrazo: 19
    c-61
    Grados Muneca: -61
    X: 511 Y: 1665
    a42
    Grados Brazo: 42
    b19
    Grados AnteBrazo: 19
    c-61
    Grados Muneca: -61
    X: 511 Y: 1664
    a42
    Grados Brazo: 42
    b18
    Grados AnteBrazo: 18
    c-60
    Grados Muneca: -60
    X: 511 Y: 1663
    a42
    Grados Brazo: 42
    b18
    Grados AnteBrazo: 18
    c-60
    Grados Muneca: -60
    X: 511 Y: 1662
    a42
    Grados Brazo: 42
    b18
    Grados AnteBrazo: 18
    c-60
    Grados Muneca: -60
    X: 511 Y: 1661
    a42
    Grados Brazo: 42
    b18
    Grados AnteBrazo: 18
    c-60
    Grados Muneca: -60
    X: 512 Y: 1660
    a42
    Grados Brazo: 42
    b18
    Grados AnteBrazo: 18
    c-60
    Grados Muneca: -60
    X: 512 Y: 1659
    a42
    Grados Brazo: 42
    b18
    Grados AnteBrazo: 18
    c-60
    Grados Muneca: -60
    X: 512 Y: 1658
    a42
    Grados Brazo: 42
    b18
    Grados AnteBrazo: 18
    c-60
    Grados Muneca: -60
    X: 512 Y: 1657
    a43
    Grados Brazo: 43
    b17
    Grados AnteBrazo: 17
    c-60
    Grados Muneca: -60
    X: 513 Y: 1656
    a43
    Grados Brazo: 43
    b17
    Grados AnteBrazo: 17
    c-60
    Grados Muneca: -60
    X: 513 Y: 1655
    a43
    Grados Brazo: 43
    b17
    Grados AnteBrazo: 17
    c-60
    Grados Muneca: -60
    X: 513 Y: 1654
    a43
    Grados Brazo: 43
    b17
    Grados AnteBrazo: 17
    c-60
    Grados Muneca: -60
    X: 513 Y: 1653
    a43
    Grados Brazo: 43
    b17
    Grados AnteBrazo: 17
    c-60
    Grados Muneca: -60
    X: 513 Y: 1652
    a43
    Grados Brazo: 43
    b17
    Grados AnteBrazo: 17
    c-60
    Grados Muneca: -60
    X: 514 Y: 1651
    a43
    Grados Brazo: 43
    b17
    Grados AnteBrazo: 17
    c-60
    Grados Muneca: -60
    X: 514 Y: 1650
    a43
    Grados Brazo: 43
    b16
    Grados AnteBrazo: 16
    c-60
    Grados Muneca: -60
    X: 514 Y: 1649
    a43
    Grados Brazo: 43
    b16
    Grados AnteBrazo: 16
    c-60
    Grados Muneca: -60
    X: 514 Y: 1648
    a43
    Grados Brazo: 43
    b16
    Grados AnteBrazo: 16
    c-59
    Grados Muneca: -59
    X: 515 Y: 1647
    a43
    Grados Brazo: 43
    b16
    Grados AnteBrazo: 16
    c-59
    Grados Muneca: -59
    X: 515 Y: 1646
    a43
    Grados Brazo: 43
    b16
    Grados AnteBrazo: 16
    c-59
    Grados Muneca: -59
    X: 515 Y: 1645
    a44
    Grados Brazo: 44
    b16
    Grados AnteBrazo: 16
    c-59
    Grados Muneca: -59
    X: 515 Y: 1644
    a44
    Grados Brazo: 44
    b16
    Grados AnteBrazo: 16
    c-59
    Grados Muneca: -59
    X: 515 Y: 1643
    a44
    Grados Brazo: 44
    b15
    Grados AnteBrazo: 15
    c-59
    Grados Muneca: -59
    X: 516 Y: 1642
    a44
    Grados Brazo: 44
    b15
    Grados AnteBrazo: 15
    c-59
    Grados Muneca: -59
    X: 516 Y: 1641
    a44
    Grados Brazo: 44
    b15
    Grados AnteBrazo: 15
    c-59
    Grados Muneca: -59
    X: 516 Y: 1640
    a44
    Grados Brazo: 44
    b15
    Grados AnteBrazo: 15
    c-59
    Grados Muneca: -59
    X: 516 Y: 1639
    a44
    Grados Brazo: 44
    b15
    Grados AnteBrazo: 15
    c-59
    Grados Muneca: -59
    X: 517 Y: 1638
    a44
    Grados Brazo: 44
    b15
    Grados AnteBrazo: 15
    c-59
    Grados Muneca: -59
    X: 517 Y: 1637
    a44
    Grados Brazo: 44
    b15
    Grados AnteBrazo: 15
    c-59
    Grados Muneca: -59
    X: 517 Y: 1636
    a44
    Grados Brazo: 44
    b14
    Grados AnteBrazo: 14
    c-59
    Grados Muneca: -59
    X: 517 Y: 1635
    a44
    Grados Brazo: 44
    b14
    Grados AnteBrazo: 14
    c-59
    Grados Muneca: -59
    X: 517 Y: 1634
    a44
    Grados Brazo: 44
    b14
    Grados AnteBrazo: 14
    c-59
    Grados Muneca: -59
    X: 518 Y: 1633
    a44
    Grados Brazo: 44
    b14
    Grados AnteBrazo: 14
    c-59
    Grados Muneca: -59
    X: 518 Y: 1632
    a45
    Grados Brazo: 45
    b14
    Grados AnteBrazo: 14
    c-58
    Grados Muneca: -58
    X: 518 Y: 1631
    a45
    Grados Brazo: 45
    b14
    Grados AnteBrazo: 14
    c-58
    Grados Muneca: -58
    X: 518 Y: 1630
    a45
    Grados Brazo: 45
    b14
    Grados AnteBrazo: 14
    c-58
    Grados Muneca: -58
    X: 519 Y: 1629
    a45
    Grados Brazo: 45
    b13
    Grados AnteBrazo: 13
    c-58
    Grados Muneca: -58
    X: 519 Y: 1628
    a45
    Grados Brazo: 45
    b13
    Grados AnteBrazo: 13
    c-58
    Grados Muneca: -58
    X: 519 Y: 1627
    a45
    Grados Brazo: 45
    b13
    Grados AnteBrazo: 13
    c-58
    Grados Muneca: -58
    X: 519 Y: 1626
    a45
    Grados Brazo: 45
    b13
    Grados AnteBrazo: 13
    c-58
    Grados Muneca: -58
    X: 519 Y: 1625
    a45
    Grados Brazo: 45
    b13
    Grados AnteBrazo: 13
    c-58
    Grados Muneca: -58
    X: 520 Y: 1624
    a45
    Grados Brazo: 45
    b13
    Grados AnteBrazo: 13
    c-58
    Grados Muneca: -58
    X: 520 Y: 1623
    a45
    Grados Brazo: 45
    b13
    Grados AnteBrazo: 13
    c-58
    Grados Muneca: -58
    X: 520 Y: 1622
    a45
    Grados Brazo: 45
    b13
    Grados AnteBrazo: 13
    c-58
    Grados Muneca: -58
    X: 520 Y: 1621
    a45
    Grados Brazo: 45
    b12
    Grados AnteBrazo: 12
    c-58
    Grados Muneca: -58
    X: 521 Y: 1620
    a46
    Grados Brazo: 46
    b12
    Grados AnteBrazo: 12
    c-58
    Grados Muneca: -58
    X: 521 Y: 1619
    a46
    Grados Brazo: 46
    b12
    Grados AnteBrazo: 12
    c-58
    Grados Muneca: -58
    X: 521 Y: 1618
    a46
    Grados Brazo: 46
    b12
    Grados AnteBrazo: 12
    c-58
    Grados Muneca: -58
    X: 521 Y: 1617
    a46
    Grados Brazo: 46
    b12
    Grados AnteBrazo: 12
    c-58
    Grados Muneca: -58
    X: 521 Y: 1616
    a46
    Grados Brazo: 46
    b12
    Grados AnteBrazo: 12
    c-58
    Grados Muneca: -58
    X: 522 Y: 1615
    a46
    Grados Brazo: 46
    b12
    Grados AnteBrazo: 12
    c-57
    Grados Muneca: -57
    X: 522 Y: 1614
    a46
    Grados Brazo: 46
    b11
    Grados AnteBrazo: 11
    c-57
    Grados Muneca: -57
    X: 522 Y: 1613
    a46
    Grados Brazo: 46
    b11
    Grados AnteBrazo: 11
    c-57
    Grados Muneca: -57
    X: 522 Y: 1612
    a46
    Grados Brazo: 46
    b11
    Grados AnteBrazo: 11
    c-57
    Grados Muneca: -57
    X: 523 Y: 1611
    a46
    Grados Brazo: 46
    b11
    Grados AnteBrazo: 11
    c-57
    Grados Muneca: -57
    X: 523 Y: 1610
    a46
    Grados Brazo: 46
    b11
    Grados AnteBrazo: 11
    c-57
    Grados Muneca: -57
    X: 523 Y: 1609
    a46
    Grados Brazo: 46
    b11
    Grados AnteBrazo: 11
    c-57
    Grados Muneca: -57
    X: 523 Y: 1608
    a46
    Grados Brazo: 46
    b11
    Grados AnteBrazo: 11
    c-57
    Grados Muneca: -57
    X: 523 Y: 1607
    a47
    Grados Brazo: 47
    b10
    Grados AnteBrazo: 10
    c-57
    Grados Muneca: -57
    X: 524 Y: 1606
    a47
    Grados Brazo: 47
    b10
    Grados AnteBrazo: 10
    c-57
    Grados Muneca: -57
    X: 524 Y: 1605
    a47
    Grados Brazo: 47
    b10
    Grados AnteBrazo: 10
    c-57
    Grados Muneca: -57
    X: 524 Y: 1604
    a47
    Grados Brazo: 47
    b10
    Grados AnteBrazo: 10
    c-57
    Grados Muneca: -57
    X: 524 Y: 1603
    a47
    Grados Brazo: 47
    b10
    Grados AnteBrazo: 10
    c-57
    Grados Muneca: -57
    X: 525 Y: 1602
    a47
    Grados Brazo: 47
    b10
    Grados AnteBrazo: 10
    c-57
    Grados Muneca: -57
    X: 525 Y: 1601
    a47
    Grados Brazo: 47
    b10
    Grados AnteBrazo: 10
    c-57
    Grados Muneca: -57
    X: 525 Y: 1600
    a47
    Grados Brazo: 47
    b10
    Grados AnteBrazo: 10
    c-57
    Grados Muneca: -57
    X: 525 Y: 1599
    a47
    Grados Brazo: 47
    b9
    Grados AnteBrazo: 9
    c-57
    Grados Muneca: -57
    X: 525 Y: 1598
    a47
    Grados Brazo: 47
    b9
    Grados AnteBrazo: 9
    c-56
    Grados Muneca: -56
    X: 526 Y: 1597
    a47
    Grados Brazo: 47
    b9
    Grados AnteBrazo: 9
    c-56
    Grados Muneca: -56
    X: 526 Y: 1596
    a47
    Grados Brazo: 47
    b9
    Grados AnteBrazo: 9
    c-56
    Grados Muneca: -56
    X: 526 Y: 1595
    a47
    Grados Brazo: 47
    b9
    Grados AnteBrazo: 9
    c-56
    Grados Muneca: -56
    X: 526 Y: 1594
    a47
    Grados Brazo: 47
    b9
    Grados AnteBrazo: 9
    c-56
    Grados Muneca: -56
    X: 527 Y: 1593
    a48
    Grados Brazo: 48
    b9
    Grados AnteBrazo: 9
    c-56
    Grados Muneca: -56
    X: 527 Y: 1592
    a48
    Grados Brazo: 48
    b8
    Grados AnteBrazo: 8
    c-56
    Grados Muneca: -56
    X: 527 Y: 1591
    a48
    Grados Brazo: 48
    b8
    Grados AnteBrazo: 8
    c-56
    Grados Muneca: -56
    X: 527 Y: 1590
    a48
    Grados Brazo: 48
    b8
    Grados AnteBrazo: 8
    c-56
    Grados Muneca: -56
    X: 528 Y: 1589
    a48
    Grados Brazo: 48
    b8
    Grados AnteBrazo: 8
    c-56
    Grados Muneca: -56
    X: 528 Y: 1588
    a48
    Grados Brazo: 48
    b8
    Grados AnteBrazo: 8
    c-56
    Grados Muneca: -56
    X: 528 Y: 1587
    a48
    Grados Brazo: 48
    b8
    Grados AnteBrazo: 8
    c-56
    Grados Muneca: -56
    X: 528 Y: 1586
    a48
    Grados Brazo: 48
    b8
    Grados AnteBrazo: 8
    c-56
    Grados Muneca: -56
    X: 528 Y: 1585
    a48
    Grados Brazo: 48
    b8
    Grados AnteBrazo: 8
    c-56
    Grados Muneca: -56
    X: 529 Y: 1584
    a48
    Grados Brazo: 48
    b7
    Grados AnteBrazo: 7
    c-56
    Grados Muneca: -56
    X: 529 Y: 1583
    a48
    Grados Brazo: 48
    b7
    Grados AnteBrazo: 7
    c-56
    Grados Muneca: -56
    X: 529 Y: 1582
    a48
    Grados Brazo: 48
    b7
    Grados AnteBrazo: 7
    c-56
    Grados Muneca: -56
    X: 529 Y: 1581
    a48
    Grados Brazo: 48
    b7
    Grados AnteBrazo: 7
    c-56
    Grados Muneca: -56
    X: 530 Y: 1580
    a49
    Grados Brazo: 49
    b7
    Grados AnteBrazo: 7
    c-55
    Grados Muneca: -55
    X: 530 Y: 1579
    a49
    Grados Brazo: 49
    b7
    Grados AnteBrazo: 7
    c-55
    Grados Muneca: -55
    X: 530 Y: 1578
    a49
    Grados Brazo: 49
    b7
    Grados AnteBrazo: 7
    c-55
    Grados Muneca: -55
    X: 530 Y: 1577
    a49
    Grados Brazo: 49
    b7
    Grados AnteBrazo: 7
    c-55
    Grados Muneca: -55
    X: 530 Y: 1576
    a49
    Grados Brazo: 49
    b6
    Grados AnteBrazo: 6
    c-55
    Grados Muneca: -55
    X: 531 Y: 1575
    a49
    Grados Brazo: 49
    b6
    Grados AnteBrazo: 6
    c-55
    Grados Muneca: -55
    X: 531 Y: 1574
    a49
    Grados Brazo: 49
    b6
    Grados AnteBrazo: 6
    c-55
    Grados Muneca: -55
    X: 531 Y: 1573
    a49
    Grados Brazo: 49
    b6
    Grados AnteBrazo: 6
    c-55
    Grados Muneca: -55
    X: 531 Y: 1572
    a49
    Grados Brazo: 49
    b6
    Grados AnteBrazo: 6
    c-55
    Grados Muneca: -55
    X: 532 Y: 1571
    a49
    Grados Brazo: 49
    b6
    Grados AnteBrazo: 6
    c-55
    Grados Muneca: -55
    X: 532 Y: 1570
    a49
    Grados Brazo: 49
    b6
    Grados AnteBrazo: 6
    c-55
    Grados Muneca: -55
    X: 532 Y: 1569
    a49
    Grados Brazo: 49
    b6
    Grados AnteBrazo: 6
    c-55
    Grados Muneca: -55
    X: 532 Y: 1568
    a49
    Grados Brazo: 49
    b5
    Grados AnteBrazo: 5
    c-55
    Grados Muneca: -55
    X: 532 Y: 1567
    a49
    Grados Brazo: 49
    b5
    Grados AnteBrazo: 5
    c-55
    Grados Muneca: -55
    X: 533 Y: 1566
    a50
    Grados Brazo: 50
    b5
    Grados AnteBrazo: 5
    c-55
    Grados Muneca: -55
    X: 533 Y: 1565
    a50
    Grados Brazo: 50
    b5
    Grados AnteBrazo: 5
    c-55
    Grados Muneca: -55
    X: 533 Y: 1564
    a50
    Grados Brazo: 50
    b5
    Grados AnteBrazo: 5
    c-55
    Grados Muneca: -55
    X: 533 Y: 1563
    a50
    Grados Brazo: 50
    b5
    Grados AnteBrazo: 5
    c-55
    Grados Muneca: -55
    X: 534 Y: 1562
    a50
    Grados Brazo: 50
    b5
    Grados AnteBrazo: 5
    c-54
    Grados Muneca: -54
    X: 534 Y: 1561
    a50
    Grados Brazo: 50
    b4
    Grados AnteBrazo: 4
    c-54
    Grados Muneca: -54
    X: 534 Y: 1560
    a50
    Grados Brazo: 50
    b4
    Grados AnteBrazo: 4
    c-54
    Grados Muneca: -54
    X: 534 Y: 1559
    a50
    Grados Brazo: 50
    b4
    Grados AnteBrazo: 4
    c-54
    Grados Muneca: -54
    X: 534 Y: 1558
    a50
    Grados Brazo: 50
    b4
    Grados AnteBrazo: 4
    c-54
    Grados Muneca: -54
    X: 535 Y: 1557
    a50
    Grados Brazo: 50
    b4
    Grados AnteBrazo: 4
    c-54
    Grados Muneca: -54
    X: 535 Y: 1556
    a50
    Grados Brazo: 50
    b4
    Grados AnteBrazo: 4
    c-54
    Grados Muneca: -54
    X: 535 Y: 1555
    a50
    Grados Brazo: 50
    b4
    Grados AnteBrazo: 4
    c-54
    Grados Muneca: -54
    X: 535 Y: 1554
    a50
    Grados Brazo: 50
    b4
    Grados AnteBrazo: 4
    c-54
    Grados Muneca: -54
    X: 536 Y: 1553
    a50
    Grados Brazo: 50
    b3
    Grados AnteBrazo: 3
    c-54
    Grados Muneca: -54
    X: 536 Y: 1552
    a51
    Grados Brazo: 51
    b3
    Grados AnteBrazo: 3
    c-54
    Grados Muneca: -54
    X: 536 Y: 1551
    a51
    Grados Brazo: 51
    b3
    Grados AnteBrazo: 3
    c-54
    Grados Muneca: -54
    X: 536 Y: 1550
    a51
    Grados Brazo: 51
    b3
    Grados AnteBrazo: 3
    c-54
    Grados Muneca: -54
    X: 536 Y: 1549
    a51
    Grados Brazo: 51
    b3
    Grados AnteBrazo: 3
    c-54
    Grados Muneca: -54
    X: 537 Y: 1548
    a51
    Grados Brazo: 51
    b3
    Grados AnteBrazo: 3
    c-54
    Grados Muneca: -54
    X: 537 Y: 1547
    a51
    Grados Brazo: 51
    b3
    Grados AnteBrazo: 3
    c-54
    Grados Muneca: -54
    X: 537 Y: 1546
    a51
    Grados Brazo: 51
    b3
    Grados AnteBrazo: 3
    c-54
    Grados Muneca: -54
    X: 537 Y: 1545
    a51
    Grados Brazo: 51
    b2
    Grados AnteBrazo: 2
    c-54
    Grados Muneca: -54
    X: 538 Y: 1544
    a51
    Grados Brazo: 51
    b2
    Grados AnteBrazo: 2
    c-53
    Grados Muneca: -53
    X: 538 Y: 1543
    a51
    Grados Brazo: 51
    b2
    Grados AnteBrazo: 2
    c-53
    Grados Muneca: -53
    X: 538 Y: 1542
    a51
    Grados Brazo: 51
    b2
    Grados AnteBrazo: 2
    c-53
    Grados Muneca: -53
    X: 538 Y: 1541
    a51
    Grados Brazo: 51
    b2
    Grados AnteBrazo: 2
    c-53
    Grados Muneca: -53
    X: 538 Y: 1540
    a51
    Grados Brazo: 51
    b2
    Grados AnteBrazo: 2
    c-53
    Grados Muneca: -53
    X: 539 Y: 1539
    a51
    Grados Brazo: 51
    b2
    Grados AnteBrazo: 2
    c-53
    Grados Muneca: -53
    X: 539 Y: 1538
    a52
    Grados Brazo: 52
    b2
    Grados AnteBrazo: 2
    c-53
    Grados Muneca: -53
    X: 539 Y: 1537
    a52
    Grados Brazo: 52
    b1
    Grados AnteBrazo: 1
    c-53
    Grados Muneca: -53
    X: 539 Y: 1536
    a52
    Grados Brazo: 52
    b1
    Grados AnteBrazo: 1
    c-53
    Grados Muneca: -53
    X: 540 Y: 1535
    a52
    Grados Brazo: 52
    b1
    Grados AnteBrazo: 1
    c-53
    Grados Muneca: -53
    X: 540 Y: 1534
    a52
    Grados Brazo: 52
    b1
    Grados AnteBrazo: 1
    c-53
    Grados Muneca: -53
    X: 540 Y: 1533
    a52
    Grados Brazo: 52
    b1
    Grados AnteBrazo: 1
    c-53
    Grados Muneca: -53
    X: 540 Y: 1532
    a52
    Grados Brazo: 52
    b1
    Grados AnteBrazo: 1
    c-53
    Grados Muneca: -53
    X: 540 Y: 1531
    a52
    Grados Brazo: 52
    b1
    Grados AnteBrazo: 1
    c-53
    Grados Muneca: -53
    X: 541 Y: 1530
    a52
    Grados Brazo: 52
    b1
    Grados AnteBrazo: 1
    c-53
    Grados Muneca: -53
    X: 541 Y: 1529
    a52
    Grados Brazo: 52
    b1
    Grados AnteBrazo: 1
    c-53
    Grados Muneca: -53
    X: 541 Y: 1528
    a52
    Grados Brazo: 52
    b0
    Grados AnteBrazo: 0
    c-53
    Grados Muneca: -53
    X: 541 Y: 1527
    a52
    Grados Brazo: 52
    b0
    Grados AnteBrazo: 0
    c-53
    Grados Muneca: -53
    X: 542 Y: 1526
    a52
    Grados Brazo: 52
    b0
    Grados AnteBrazo: 0
    c-53
    Grados Muneca: -53
    X: 542 Y: 1525
    a52
    Grados Brazo: 52
    b0
    Grados AnteBrazo: 0
    c-52
    Grados Muneca: -52
    X: 542 Y: 1524
    a53
    Grados Brazo: 53
    b0
    Grados AnteBrazo: 0
    c-52
    Grados Muneca: -52
    X: 542 Y: 1523
    a53
    Grados Brazo: 53
    b0
    Grados AnteBrazo: 0
    c-52
    Grados Muneca: -52
    X: 542 Y: 1522
    a53
    Grados Brazo: 53
    b0
    Grados AnteBrazo: 0
    c-52
    Grados Muneca: -52
    X: 543 Y: 1521
    a53
    Grados Brazo: 53
    b0
    Grados AnteBrazo: 0
    c-52
    Grados Muneca: -52
    X: 543 Y: 1520
    a53
    Grados Brazo: 53
    b-1
    Grados AnteBrazo: -1
    c-52
    Grados Muneca: -52
    X: 543 Y: 1519
    a53
    Grados Brazo: 53
    b-1
    Grados AnteBrazo: -1
    c-52
    Grados Muneca: -52
    X: 543 Y: 1518
    a53
    Grados Brazo: 53
    b-1
    Grados AnteBrazo: -1
    c-52
    Grados Muneca: -52
    X: 544 Y: 1517
    a53
    Grados Brazo: 53
    b-1
    Grados AnteBrazo: -1
    c-52
    Grados Muneca: -52
    X: 544 Y: 1516
    a53
    Grados Brazo: 53
    b-1
    Grados AnteBrazo: -1
    c-52
    Grados Muneca: -52
    X: 544 Y: 1515
    a53
    Grados Brazo: 53
    b-1
    Grados AnteBrazo: -1
    c-52
    Grados Muneca: -52
    X: 544 Y: 1514
    a53
    Grados Brazo: 53
    b-1
    Grados AnteBrazo: -1
    c-52
    Grados Muneca: -52
    X: 544 Y: 1513
    a53
    Grados Brazo: 53
    b-1
    Grados AnteBrazo: -1
    c-52
    Grados Muneca: -52
    X: 545 Y: 1512
    a53
    Grados Brazo: 53
    b-2
    Grados AnteBrazo: -2
    c-52
    Grados Muneca: -52
    X: 545 Y: 1511
    a53
    Grados Brazo: 53
    b-2
    Grados AnteBrazo: -2
    c-52
    Grados Muneca: -52
    X: 545 Y: 1510
    a54
    Grados Brazo: 54
    b-2
    Grados AnteBrazo: -2
    c-52
    Grados Muneca: -52
    X: 545 Y: 1509
    a54
    Grados Brazo: 54
    b-2
    Grados AnteBrazo: -2
    c-52
    Grados Muneca: -52
    X: 546 Y: 1508
    a54
    Grados Brazo: 54
    b-2
    Grados AnteBrazo: -2
    c-52
    Grados Muneca: -52
    X: 546 Y: 1507
    a54
    Grados Brazo: 54
    b-2
    Grados AnteBrazo: -2
    c-52
    Grados Muneca: -52
    X: 546 Y: 1506
    a54
    Grados Brazo: 54
    b-2
    Grados AnteBrazo: -2
    c-52
    Grados Muneca: -52
    X: 546 Y: 1505
    a54
    Grados Brazo: 54
    b-2
    Grados AnteBrazo: -2
    c-51
    Grados Muneca: -51
    X: 546 Y: 1504
    a54
    Grados Brazo: 54
    b-3
    Grados AnteBrazo: -3
    c-51
    Grados Muneca: -51
    X: 547 Y: 1503
    a54
    Grados Brazo: 54
    b-3
    Grados AnteBrazo: -3
    c-51
    Grados Muneca: -51
    X: 547 Y: 1502
    a54
    Grados Brazo: 54
    b-3
    Grados AnteBrazo: -3
    c-51
    Grados Muneca: -51
    X: 547 Y: 1501
    a54
    Grados Brazo: 54
    b-3
    Grados AnteBrazo: -3
    c-51
    Grados Muneca: -51
    X: 547 Y: 1500
    a54
    Grados Brazo: 54
    b-3
    Grados AnteBrazo: -3
    c-51
    Grados Muneca: -51
    X: 548 Y: 1499
    a54
    Grados Brazo: 54
    b-3
    Grados AnteBrazo: -3
    c-51
    Grados Muneca: -51
    X: 548 Y: 1498
    a54
    Grados Brazo: 54
    b-3
    Grados AnteBrazo: -3
    c-51
    Grados Muneca: -51
    X: 548 Y: 1497
    a54
    Grados Brazo: 54
    b-3
    Grados AnteBrazo: -3
    c-51
    Grados Muneca: -51
    X: 548 Y: 1496
    a54
    Grados Brazo: 54
    b-3
    Grados AnteBrazo: -3
    c-51
    Grados Muneca: -51
    X: 548 Y: 1495
    a54
    Grados Brazo: 54
    b-4
    Grados AnteBrazo: -4
    c-51
    Grados Muneca: -51
    X: 549 Y: 1494
    a55
    Grados Brazo: 55
    b-4
    Grados AnteBrazo: -4
    c-51
    Grados Muneca: -51
    X: 549 Y: 1493
    a55
    Grados Brazo: 55
    b-4
    Grados AnteBrazo: -4
    c-51
    Grados Muneca: -51
    X: 549 Y: 1492
    a55
    Grados Brazo: 55
    b-4
    Grados AnteBrazo: -4
    c-51
    Grados Muneca: -51
    X: 549 Y: 1491
    a55
    Grados Brazo: 55
    b-4
    Grados AnteBrazo: -4
    c-51
    Grados Muneca: -51
    X: 550 Y: 1490
    a55
    Grados Brazo: 55
    b-4
    Grados AnteBrazo: -4
    c-51
    Grados Muneca: -51
    X: 550 Y: 1489
    a55
    Grados Brazo: 55
    b-4
    Grados AnteBrazo: -4
    c-51
    Grados Muneca: -51
    X: 550 Y: 1488
    a55
    Grados Brazo: 55
    b-4
    Grados AnteBrazo: -4
    c-51
    Grados Muneca: -51
    X: 550 Y: 1487
    a55
    Grados Brazo: 55
    b-5
    Grados AnteBrazo: -5
    c-51
    Grados Muneca: -51
    X: 550 Y: 1486
    a55
    Grados Brazo: 55
    b-5
    Grados AnteBrazo: -5
    c-50
    Grados Muneca: -50
    X: 551 Y: 1485
    a55
    Grados Brazo: 55
    b-5
    Grados AnteBrazo: -5
    c-50
    Grados Muneca: -50
    X: 551 Y: 1484
    a55
    Grados Brazo: 55
    b-5
    Grados AnteBrazo: -5
    c-50
    Grados Muneca: -50
    X: 551 Y: 1483
    a55
    Grados Brazo: 55
    b-5
    Grados AnteBrazo: -5
    c-50
    Grados Muneca: -50
    X: 551 Y: 1482
    a55
    Grados Brazo: 55
    b-5
    Grados AnteBrazo: -5
    c-50
    Grados Muneca: -50
    X: 552 Y: 1481
    a55
    Grados Brazo: 55
    b-5
    Grados AnteBrazo: -5
    c-50
    Grados Muneca: -50
    X: 552 Y: 1480
    a56
    Grados Brazo: 56
    b-5
    Grados AnteBrazo: -5
    c-50
    Grados Muneca: -50
    X: 552 Y: 1479
    a56
    Grados Brazo: 56
    b-5
    Grados AnteBrazo: -5
    c-50
    Grados Muneca: -50
    X: 552 Y: 1478
    a56
    Grados Brazo: 56
    b-6
    Grados AnteBrazo: -6
    c-50
    Grados Muneca: -50
    X: 552 Y: 1477
    a56
    Grados Brazo: 56
    b-6
    Grados AnteBrazo: -6
    c-50
    Grados Muneca: -50
    X: 553 Y: 1476
    a56
    Grados Brazo: 56
    b-6
    Grados AnteBrazo: -6
    c-50
    Grados Muneca: -50
    X: 553 Y: 1475
    a56
    Grados Brazo: 56
    b-6
    Grados AnteBrazo: -6
    c-50
    Grados Muneca: -50
    X: 553 Y: 1474
    a56
    Grados Brazo: 56
    b-6
    Grados AnteBrazo: -6
    c-50
    Grados Muneca: -50
    X: 553 Y: 1473
    a56
    Grados Brazo: 56
    b-6
    Grados AnteBrazo: -6
    c-50
    Grados Muneca: -50
    X: 554 Y: 1472
    a56
    Grados Brazo: 56
    b-6
    Grados AnteBrazo: -6
    c-50
    Grados Muneca: -50
    X: 554 Y: 1471
    a56
    Grados Brazo: 56
    b-6
    Grados AnteBrazo: -6
    c-50
    Grados Muneca: -50
    X: 554 Y: 1470
    a56
    Grados Brazo: 56
    b-7
    Grados AnteBrazo: -7
    c-50
    Grados Muneca: -50
    X: 554 Y: 1469
    a56
    Grados Brazo: 56
    b-7
    Grados AnteBrazo: -7
    c-50
    Grados Muneca: -50
    X: 554 Y: 1468
    a56
    Grados Brazo: 56
    b-7
    Grados AnteBrazo: -7
    c-50
    Grados Muneca: -50
    X: 555 Y: 1467
    a56
    Grados Brazo: 56
    b-7
    Grados AnteBrazo: -7
    c-50
    Grados Muneca: -50
    X: 555 Y: 1466
    a56
    Grados Brazo: 56
    b-7
    Grados AnteBrazo: -7
    c-49
    Grados Muneca: -49
    X: 555 Y: 1465
    a57
    Grados Brazo: 57
    b-7
    Grados AnteBrazo: -7
    c-49
    Grados Muneca: -49
    X: 555 Y: 1464
    a57
    Grados Brazo: 57
    b-7
    Grados AnteBrazo: -7
    c-49
    Grados Muneca: -49
    X: 556 Y: 1463
    a57
    Grados Brazo: 57
    b-7
    Grados AnteBrazo: -7
    c-49
    Grados Muneca: -49
    X: 556 Y: 1462
    a57
    Grados Brazo: 57
    b-7
    Grados AnteBrazo: -7
    c-49
    Grados Muneca: -49
    X: 556 Y: 1461
    a57
    Grados Brazo: 57
    b-8
    Grados AnteBrazo: -8
    c-49
    Grados Muneca: -49
    X: 556 Y: 1460
    a57
    Grados Brazo: 57
    b-8
    Grados AnteBrazo: -8
    c-49
    Grados Muneca: -49
    X: 557 Y: 1459
    a57
    Grados Brazo: 57
    b-8
    Grados AnteBrazo: -8
    c-49
    Grados Muneca: -49
    X: 557 Y: 1458
    a57
    Grados Brazo: 57
    b-8
    Grados AnteBrazo: -8
    c-49
    Grados Muneca: -49
    X: 557 Y: 1457
    a57
    Grados Brazo: 57
    b-8
    Grados AnteBrazo: -8
    c-49
    Grados Muneca: -49
    X: 557 Y: 1456
    a57
    Grados Brazo: 57
    b-8
    Grados AnteBrazo: -8
    c-49
    Grados Muneca: -49
    X: 557 Y: 1455
    a57
    Grados Brazo: 57
    b-8
    Grados AnteBrazo: -8
    c-49
    Grados Muneca: -49
    X: 558 Y: 1454
    a57
    Grados Brazo: 57
    b-8
    Grados AnteBrazo: -8
    c-49
    Grados Muneca: -49
    X: 558 Y: 1453
    a57
    Grados Brazo: 57
    b-8
    Grados AnteBrazo: -8
    c-49
    Grados Muneca: -49
    X: 558 Y: 1452
    a57
    Grados Brazo: 57
    b-9
    Grados AnteBrazo: -9
    c-49
    Grados Muneca: -49
    X: 558 Y: 1451
    a57
    Grados Brazo: 57
    b-9
    Grados AnteBrazo: -9
    c-49
    Grados Muneca: -49
    X: 559 Y: 1450
    a57
    Grados Brazo: 57
    b-9
    Grados AnteBrazo: -9
    c-49
    Grados Muneca: -49
    X: 559 Y: 1449
    a58
    Grados Brazo: 58
    b-9
    Grados AnteBrazo: -9
    c-49
    Grados Muneca: -49
    X: 559 Y: 1448
    a58
    Grados Brazo: 58
    b-9
    Grados AnteBrazo: -9
    c-49
    Grados Muneca: -49
    X: 559 Y: 1447
    a58
    Grados Brazo: 58
    b-9
    Grados AnteBrazo: -9
    c-49
    Grados Muneca: -49
    X: 559 Y: 1446
    a58
    Grados Brazo: 58
    b-9
    Grados AnteBrazo: -9
    c-48
    Grados Muneca: -48
    X: 560 Y: 1445
    a58
    Grados Brazo: 58
    b-9
    Grados AnteBrazo: -9
    c-48
    Grados Muneca: -48
    X: 560 Y: 1444
    a58
    Grados Brazo: 58
    b-9
    Grados AnteBrazo: -9
    c-48
    Grados Muneca: -48
    X: 560 Y: 1443
    a58
    Grados Brazo: 58
    b-10
    Grados AnteBrazo: -10
    c-48
    Grados Muneca: -48
    X: 560 Y: 1442
    a58
    Grados Brazo: 58
    b-10
    Grados AnteBrazo: -10
    c-48
    Grados Muneca: -48
    X: 561 Y: 1441
    a58
    Grados Brazo: 58
    b-10
    Grados AnteBrazo: -10
    c-48
    Grados Muneca: -48
    X: 561 Y: 1440
    a58
    Grados Brazo: 58
    b-10
    Grados AnteBrazo: -10
    c-48
    Grados Muneca: -48
    X: 561 Y: 1439
    a58
    Grados Brazo: 58
    b-10
    Grados AnteBrazo: -10
    c-48
    Grados Muneca: -48
    X: 561 Y: 1438
    a58
    Grados Brazo: 58
    b-10
    Grados AnteBrazo: -10
    c-48
    Grados Muneca: -48
    X: 561 Y: 1437
    a58
    Grados Brazo: 58
    b-10
    Grados AnteBrazo: -10
    c-48
    Grados Muneca: -48
    X: 562 Y: 1436
    a58
    Grados Brazo: 58
    b-10
    Grados AnteBrazo: -10
    c-48
    Grados Muneca: -48
    X: 562 Y: 1435
    a58
    Grados Brazo: 58
    b-10
    Grados AnteBrazo: -10
    c-48
    Grados Muneca: -48
    X: 562 Y: 1434
    a58
    Grados Brazo: 58
    b-11
    Grados AnteBrazo: -11
    c-48
    Grados Muneca: -48
    X: 562 Y: 1433
    a59
    Grados Brazo: 59
    b-11
    Grados AnteBrazo: -11
    c-48
    Grados Muneca: -48
    X: 563 Y: 1432
    a59
    Grados Brazo: 59
    b-11
    Grados AnteBrazo: -11
    c-48
    Grados Muneca: -48
    X: 563 Y: 1431
    a59
    Grados Brazo: 59
    b-11
    Grados AnteBrazo: -11
    c-48
    Grados Muneca: -48
    X: 563 Y: 1430
    a59
    Grados Brazo: 59
    b-11
    Grados AnteBrazo: -11
    c-48
    Grados Muneca: -48
    X: 563 Y: 1429
    a59
    Grados Brazo: 59
    b-11
    Grados AnteBrazo: -11
    c-48
    Grados Muneca: -48
    X: 563 Y: 1428
    a59
    Grados Brazo: 59
    b-11
    Grados AnteBrazo: -11
    c-48
    Grados Muneca: -48
    X: 564 Y: 1427
    a59
    Grados Brazo: 59
    b-11
    Grados AnteBrazo: -11
    c-48
    Grados Muneca: -48
    X: 564 Y: 1426
    a59
    Grados Brazo: 59
    b-11
    Grados AnteBrazo: -11
    c-48
    Grados Muneca: -48
    X: 564 Y: 1425
    a59
    Grados Brazo: 59
    b-12
    Grados AnteBrazo: -12
    c-47
    Grados Muneca: -47
    X: 564 Y: 1424
    a59
    Grados Brazo: 59
    b-12
    Grados AnteBrazo: -12
    c-47
    Grados Muneca: -47
    X: 565 Y: 1423
    a59
    Grados Brazo: 59
    b-12
    Grados AnteBrazo: -12
    c-47
    Grados Muneca: -47
    X: 565 Y: 1422
    a59
    Grados Brazo: 59
    b-12
    Grados AnteBrazo: -12
    c-47
    Grados Muneca: -47
    X: 565 Y: 1421
    a59
    Grados Brazo: 59
    b-12
    Grados AnteBrazo: -12
    c-47
    Grados Muneca: -47
    X: 565 Y: 1420
    a59
    Grados Brazo: 59
    b-12
    Grados AnteBrazo: -12
    c-47
    Grados Muneca: -47
    X: 565 Y: 1419
    a59
    Grados Brazo: 59
    b-12
    Grados AnteBrazo: -12
    c-47
    Grados Muneca: -47
    X: 566 Y: 1418
    a59
    Grados Brazo: 59
    b-12
    Grados AnteBrazo: -12
    c-47
    Grados Muneca: -47
    X: 566 Y: 1417
    a60
    Grados Brazo: 60
    b-12
    Grados AnteBrazo: -12
    c-47
    Grados Muneca: -47
    X: 566 Y: 1416
    a60
    Grados Brazo: 60
    b-13
    Grados AnteBrazo: -13
    c-47
    Grados Muneca: -47
    X: 566 Y: 1415
    a60
    Grados Brazo: 60
    b-13
    Grados AnteBrazo: -13
    c-47
    Grados Muneca: -47
    X: 567 Y: 1414
    a60
    Grados Brazo: 60
    b-13
    Grados AnteBrazo: -13
    c-47
    Grados Muneca: -47
    X: 567 Y: 1413
    
    Grados Brazo: 60
    b-13
    Grados AnteBrazo: -13
    c-47
    Grados Muneca: -47
    X: 567 Y: 1412
    a60
    Grados Brazo: 60
    b-13
    Grados AnteBrazo: -13
    c-47
    Grados Muneca: -47
    X: 567 Y: 1411
    a60
    Grados Brazo: 60
    b-13
    Grados AnteBrazo: -13
    c-47
    Grados Muneca: -47
    X: 567 Y: 1410
    a60
    Grados Brazo: 60
    b-13
    Grados AnteBrazo: -13
    c-47
    Grados Muneca: -47
    X: 568 Y: 1409
    a60
    Grados Brazo: 60
    b-13
    Grados AnteBrazo: -13
    c-47
    Grados Muneca: -47
    X: 568 Y: 1408
    a60
    Grados Brazo: 60
    b-13
    Grados AnteBrazo: -13
    c-47
    Grados Muneca: -47
    X: 568 Y: 1407
    a60
    Grados Brazo: 60
    b-14
    Grados AnteBrazo: -14
    c-47
    Grados Muneca: -47
    X: 568 Y: 1406
    a60
    Grados Brazo: 60
    b-14
    Grados AnteBrazo: -14
    c-47
    Grados Muneca: -47
    X: 569 Y: 1405
    a60
    Grados Brazo: 60
    b-14
    Grados AnteBrazo: -14
    c-46
    Grados Muneca: -46
    X: 569 Y: 1404
    a60
    Grados Brazo: 60
    b-14
    Grados AnteBrazo: -14
    c-46
    Grados Muneca: -46
    X: 569 Y: 1403
    a60
    Grados Brazo: 60
    b-14
    Grados AnteBrazo: -14
    c-46
    Grados Muneca: -46
    X: 569 Y: 1402
    a61
    Grados Brazo: 61
    b-14
    Grados AnteBrazo: -14
    c-46
    Grados Muneca: -46
    X: 569 Y: 1401
    a61
    Grados Brazo: 61
    b-14
    Grados AnteBrazo: -14
    c-46
    Grados Muneca: -46
    X: 570 Y: 1400
    a61
    Grados Brazo: 61
    b-14
    Grados AnteBrazo: -14
    c-46
    Grados Muneca: -46
    X: 570 Y: 1399
    a61
    Grados Brazo: 61
    b-14
    Grados AnteBrazo: -14
    c-46
    Grados Muneca: -46
    X: 570 Y: 1398
    a61
    Grados Brazo: 61
    b-15
    Grados AnteBrazo: -15
    c-46
    Grados Muneca: -46
    X: 570 Y: 1397
    a61
    Grados Brazo: 61
    b-15
    Grados AnteBrazo: -15
    c-46
    Grados Muneca: -46
    X: 571 Y: 1396
    a61
    Grados Brazo: 61
    b-15
    Grados AnteBrazo: -15
    c-46
    Grados Muneca: -46
    X: 571 Y: 1395
    a61
    Grados Brazo: 61
    b-15
    Grados AnteBrazo: -15
    c-46
    Grados Muneca: -46
    X: 571 Y: 1394
    a61
    Grados Brazo: 61
    b-15
    Grados AnteBrazo: -15
    c-46
    Grados Muneca: -46
    X: 571 Y: 1393
    a61
    Grados Brazo: 61
    b-15
    Grados AnteBrazo: -15
    c-46
    Grados Muneca: -46
    X: 571 Y: 1392
    a61
    Grados Brazo: 61
    b-15
    Grados AnteBrazo: -15
    c-46
    Grados Muneca: -46
    X: 572 Y: 1391
    a61
    Grados Brazo: 61
    b-15
    Grados AnteBrazo: -15
    c-46
    Grados Muneca: -46
    X: 572 Y: 1390
    a61
    Grados Brazo: 61
    b-15
    Grados AnteBrazo: -15
    c-46
    Grados Muneca: -46
    X: 572 Y: 1389
    a61
    Grados Brazo: 61
    b-16
    Grados AnteBrazo: -16
    c-46
    Grados Muneca: -46
    X: 572 Y: 1388
    a61
    Grados Brazo: 61
    b-16
    Grados AnteBrazo: -16
    c-46
    Grados Muneca: -46
    X: 573 Y: 1387
    a61
    Grados Brazo: 61
    b-16
    Grados AnteBrazo: -16
    c-46
    Grados Muneca: -46
    X: 573 Y: 1386
    a61
    Grados Brazo: 61
    b-16
    Grados AnteBrazo: -16
    c-46
    Grados Muneca: -46
    X: 573 Y: 1385
    a62
    Grados Brazo: 62
    b-16
    Grados AnteBrazo: -16
    c-46
    Grados Muneca: -46
    X: 573 Y: 1384
    a62
    Grados Brazo: 62
    b-16
    Grados AnteBrazo: -16
    c-46
    Grados Muneca: -46
    X: 573 Y: 1383
    a62
    Grados Brazo: 62
    b-16
    Grados AnteBrazo: -16
    c-45
    Grados Muneca: -45
    X: 574 Y: 1382
    a62
    Grados Brazo: 62
    b-16
    Grados AnteBrazo: -16
    c-45
    Grados Muneca: -45
    X: 574 Y: 1381
    a62
    Grados Brazo: 62
    b-16
    Grados AnteBrazo: -16
    c-45
    Grados Muneca: -45
    X: 574 Y: 1380
    a62
    Grados Brazo: 62
    b-17
    Grados AnteBrazo: -17
    c-45
    Grados Muneca: -45
    X: 574 Y: 1379
    a62
    Grados Brazo: 62
    b-17
    Grados AnteBrazo: -17
    c-45
    Grados Muneca: -45
    X: 575 Y: 1378
    a62
    Grados Brazo: 62
    b-17
    Grados AnteBrazo: -17
    c-45
    Grados Muneca: -45
    X: 575 Y: 1377
    a62
    Grados Brazo: 62
    b-17
    Grados AnteBrazo: -17
    c-45
    Grados Muneca: -45
    X: 575 Y: 1376
    a62
    Grados Brazo: 62
    b-17
    Grados AnteBrazo: -17
    c-45
    Grados Muneca: -45
    X: 575 Y: 1375
    a62
    Grados Brazo: 62
    b-17
    Grados AnteBrazo: -17
    c-45
    Grados Muneca: -45
    X: 575 Y: 1374
    a62
    Grados Brazo: 62
    b-17
    Grados AnteBrazo: -17
    c-45
    Grados Muneca: -45
    X: 576 Y: 1373
    a62
    Grados Brazo: 62
    b-17
    Grados AnteBrazo: -17
    c-45
    Grados Muneca: -45
    X: 576 Y: 1372
    a62
    Grados Brazo: 62
    b-17
    Grados AnteBrazo: -17
    c-45
    Grados Muneca: -45
    X: 576 Y: 1371
    a62
    Grados Brazo: 62
    b-17
    Grados AnteBrazo: -17
    c-45
    Grados Muneca: -45
    X: 576 Y: 1370
    a62
    Grados Brazo: 62
    b-18
    Grados AnteBrazo: -18
    c-45
    Grados Muneca: -45
    X: 577 Y: 1369
    a62
    Grados Brazo: 62
    b-18
    Grados AnteBrazo: -18
    c-45
    Grados Muneca: -45
    X: 577 Y: 1368
    a63
    Grados Brazo: 63
    b-18
    Grados AnteBrazo: -18
    c-45
    Grados Muneca: -45
    X: 577 Y: 1367
    a63
    Grados Brazo: 63
    b-18
    Grados AnteBrazo: -18
    c-45
    Grados Muneca: -45
    X: 577 Y: 1366
    a63
    Grados Brazo: 63
    b-18
    Grados AnteBrazo: -18
    c-45
    Grados Muneca: -45
    X: 577 Y: 1365
    a63
    Grados Brazo: 63
    b-18
    Grados AnteBrazo: -18
    c-45
    Grados Muneca: -45
    X: 578 Y: 1364
    a63
    Grados Brazo: 63
    b-18
    Grados AnteBrazo: -18
    c-45
    Grados Muneca: -45
    X: 578 Y: 1363
    a63
    Grados Brazo: 63
    b-18
    Grados AnteBrazo: -18
    c-45
    Grados Muneca: -45
    X: 578 Y: 1362
    a63
    Grados Brazo: 63
    b-18
    Grados AnteBrazo: -18
    c-44
    Grados Muneca: -44
    X: 578 Y: 1361
    a63
    Grados Brazo: 63
    b-19
    Grados AnteBrazo: -19
    c-44
    Grados Muneca: -44
    X: 579 Y: 1360
    a63
    Grados Brazo: 63
    b-19
    Grados AnteBrazo: -19
    c-44
    Grados Muneca: -44
    X: 579 Y: 1359
    a63
    Grados Brazo: 63
    b-19
    Grados AnteBrazo: -19
    c-44
    Grados Muneca: -44
    X: 579 Y: 1358
    a63
    Grados Brazo: 63
    b-19
    Grados AnteBrazo: -19
    c-44
    Grados Muneca: -44
    X: 579 Y: 1357
    a63
    Grados Brazo: 63
    b-19
    Grados AnteBrazo: -19
    c-44
    Grados Muneca: -44
    X: 579 Y: 1356
    a63
    Grados Brazo: 63
    b-19
    Grados AnteBrazo: -19
    c-44
    Grados Muneca: -44
    X: 580 Y: 1355
    a63
    Grados Brazo: 63
    b-19
    Grados AnteBrazo: -19
    c-44
    Grados Muneca: -44
    X: 580 Y: 1354
    a63
    Grados Brazo: 63
    b-19
    Grados AnteBrazo: -19
    c-44
    Grados Muneca: -44
    X: 580 Y: 1353
    a63
    Grados Brazo: 63
    b-19
    Grados AnteBrazo: -19
    c-44
    Grados Muneca: -44
    X: 580 Y: 1352
    a63
    Grados Brazo: 63
    b-19
    Grados AnteBrazo: -19
    c-44
    Grados Muneca: -44
    X: 581 Y: 1351
    a64
    Grados Brazo: 64
    b-20
    Grados AnteBrazo: -20
    c-44
    Grados Muneca: -44
    X: 581 Y: 1350
    a64
    Grados Brazo: 64
    b-20
    Grados AnteBrazo: -20
    c-44
    Grados Muneca: -44
    X: 581 Y: 1349
    a64
    Grados Brazo: 64
    b-20
    Grados AnteBrazo: -20
    c-44
    Grados Muneca: -44
    X: 581 Y: 1348
    a64
    Grados Brazo: 64
    b-20
    Grados AnteBrazo: -20
    c-44
    Grados Muneca: -44
    X: 581 Y: 1347
    a64
    Grados Brazo: 64
    b-20
    Grados AnteBrazo: -20
    c-44
    Grados Muneca: -44
    X: 582 Y: 1346
    a64
    Grados Brazo: 64
    b-20
    Grados AnteBrazo: -20
    c-44
    Grados Muneca: -44
    X: 582 Y: 1345
    a64
    Grados Brazo: 64
    b-20
    Grados AnteBrazo: -20
    c-44
    Grados Muneca: -44
    X: 582 Y: 1344
    a64
    Grados Brazo: 64
    b-20
    Grados AnteBrazo: -20
    c-44
    Grados Muneca: -44
    X: 582 Y: 1343
    a64
    Grados Brazo: 64
    b-20
    Grados AnteBrazo: -20
    c-44
    Grados Muneca: -44
    X: 583 Y: 1342
    a64
    Grados Brazo: 64
    b-21
    Grados AnteBrazo: -21
    c-44
    Grados Muneca: -44
    X: 583 Y: 1341
    a64
    Grados Brazo: 64
    b-21
    Grados AnteBrazo: -21
    c-44
    Grados Muneca: -44
    X: 583 Y: 1340
    a64
    Grados Brazo: 64
    b-21
    Grados AnteBrazo: -21
    c-43
    Grados Muneca: -43
    X: 583 Y: 1339
    a64
    Grados Brazo: 64
    b-21
    Grados AnteBrazo: -21
    c-43
    Grados Muneca: -43
    X: 584 Y: 1338
    a64
    Grados Brazo: 64
    b-21
    Grados AnteBrazo: -21
    c-43
    Grados Muneca: -43
    X: 584 Y: 1337
    a64
    Grados Brazo: 64
    b-21
    Grados AnteBrazo: -21
    c-43
    Grados Muneca: -43
    X: 584 Y: 1336
    a64
    Grados Brazo: 64
    b-21
    Grados AnteBrazo: -21
    c-43
    Grados Muneca: -43
    X: 584 Y: 1335
    a65
    Grados Brazo: 65
    b-21
    Grados AnteBrazo: -21
    c-43
    Grados Muneca: -43
    X: 584 Y: 1334
    a65
    Grados Brazo: 65
    b-21
    Grados AnteBrazo: -21
    c-43
    Grados Muneca: -43
    X: 585 Y: 1333
    a65
    Grados Brazo: 65
    b-21
    Grados AnteBrazo: -21
    c-43
    Grados Muneca: -43
    X: 585 Y: 1332
    a65
    Grados Brazo: 65
    b-22
    Grados AnteBrazo: -22
    c-43
    Grados Muneca: -43
    X: 585 Y: 1331
    a65
    Grados Brazo: 65
    b-22
    Grados AnteBrazo: -22
    c-43
    Grados Muneca: -43
    X: 585 Y: 1330
    a65
    Grados Brazo: 65
    b-22
    Grados AnteBrazo: -22
    c-43
    Grados Muneca: -43
    X: 586 Y: 1329
    a65
    Grados Brazo: 65
    b-22
    Grados AnteBrazo: -22
    c-43
    Grados Muneca: -43
    X: 586 Y: 1328
    a65
    Grados Brazo: 65
    b-22
    Grados AnteBrazo: -22
    c-43
    Grados Muneca: -43
    X: 586 Y: 1327
    a65
    Grados Brazo: 65
    b-22
    Grados AnteBrazo: -22
    c-43
    Grados Muneca: -43
    X: 586 Y: 1326
    a65
    Grados Brazo: 65
    b-22
    Grados AnteBrazo: -22
    c-43
    Grados Muneca: -43
    X: 586 Y: 1325
    a65
    Grados Brazo: 65
    b-22
    Grados AnteBrazo: -22
    c-43
    Grados Muneca: -43
    X: 587 Y: 1324
    a65
    Grados Brazo: 65
    b-22
    Grados AnteBrazo: -22
    c-43
    Grados Muneca: -43
    X: 587 Y: 1323
    a65
    Grados Brazo: 65
    b-23
    Grados AnteBrazo: -23
    c-43
    Grados Muneca: -43
    X: 587 Y: 1322
    a65
    Grados Brazo: 65
    b-23
    Grados AnteBrazo: -23
    c-43
    Grados Muneca: -43
    X: 587 Y: 1321
    a65
    Grados Brazo: 65
    b-23
    Grados AnteBrazo: -23
    c-43
    Grados Muneca: -43
    X: 588 Y: 1320
    a65
    Grados Brazo: 65
    b-23
    Grados AnteBrazo: -23
    c-43
    Grados Muneca: -43
    X: 588 Y: 1319
    a65
    Grados Brazo: 65
    b-23
    Grados AnteBrazo: -23
    c-43
    Grados Muneca: -43
    X: 588 Y: 1318
    a66
    Grados Brazo: 66
    b-23
    Grados AnteBrazo: -23
    c-42
    Grados Muneca: -42
    X: 588 Y: 1317
    a66
    Grados Brazo: 66
    b-23
    Grados AnteBrazo: -23
    c-42
    Grados Muneca: -42
    X: 588 Y: 1316
    a66
    Grados Brazo: 66
    b-23
    Grados AnteBrazo: -23
    c-42
    Grados Muneca: -42
    X: 589 Y: 1315
    a66
    Grados Brazo: 66
    b-23
    Grados AnteBrazo: -23
    c-42
    Grados Muneca: -42
    X: 589 Y: 1314
    a66
    Grados Brazo: 66
    b-23
    Grados AnteBrazo: -23
    c-42
    Grados Muneca: -42
    X: 589 Y: 1313
    a66
    Grados Brazo: 66
    b-24
    Grados AnteBrazo: -24
    c-42
    Grados Muneca: -42
    X: 589 Y: 1312
    a66
    Grados Brazo: 66
    b-24
    Grados AnteBrazo: -24
    c-42
    Grados Muneca: -42
    X: 590 Y: 1311
    a66
    Grados Brazo: 66
    b-24
    Grados AnteBrazo: -24
    c-42
    Grados Muneca: -42
    X: 590 Y: 1310
    a66
    Grados Brazo: 66
    b-24
    Grados AnteBrazo: -24
    c-42
    Grados Muneca: -42
    X: 590 Y: 1309
    a66
    Grados Brazo: 66
    b-24
    Grados AnteBrazo: -24
    c-42
    Grados Muneca: -42
    X: 590 Y: 1308
    a66
    Grados Brazo: 66
    b-24
    Grados AnteBrazo: -24
    c-42
    Grados Muneca: -42
    X: 590 Y: 1307
    a66
    Grados Brazo: 66
    b-24
    Grados AnteBrazo: -24
    c-42
    Grados Muneca: -42
    X: 591 Y: 1306
    a66
    Grados Brazo: 66
    b-24
    Grados AnteBrazo: -24
    c-42
    Grados Muneca: -42
    X: 591 Y: 1305
    a66
    Grados Brazo: 66
    b-24
    Grados AnteBrazo: -24
    c-42
    Grados Muneca: -42
    X: 591 Y: 1304
    a66
    Grados Brazo: 66
    b-24
    Grados AnteBrazo: -24
    c-42
    Grados Muneca: -42
    X: 591 Y: 1303
    a66
    Grados Brazo: 66
    b-25
    Grados AnteBrazo: -25
    c-42
    Grados Muneca: -42
    X: 592 Y: 1302
    a66
    Grados Brazo: 66
    b-25
    Grados AnteBrazo: -25
    c-42
    Grados Muneca: -42
    X: 592 Y: 1301
    a66
    Grados Brazo: 66
    b-25
    Grados AnteBrazo: -25
    c-42
    Grados Muneca: -42
    X: 592 Y: 1300
    a67
    Grados Brazo: 67
    b-25
    Grados AnteBrazo: -25
    c-42
    Grados Muneca: -42
    X: 592 Y: 1299
    a67
    Grados Brazo: 67
    b-25
    Grados AnteBrazo: -25
    c-42
    Grados Muneca: -42
    X: 592 Y: 1298
    a67
    Grados Brazo: 67
    b-25
    Grados AnteBrazo: -25
    c-42
    Grados Muneca: -42
    X: 593 Y: 1297
    a67
    Grados Brazo: 67
    b-25
    Grados AnteBrazo: -25
    c-42
    Grados Muneca: -42
    X: 593 Y: 1296
    a67
    Grados Brazo: 67
    b-25
    Grados AnteBrazo: -25
    c-41
    Grados Muneca: -41
    X: 593 Y: 1295
    a67
    Grados Brazo: 67
    b-25
    Grados AnteBrazo: -25
    c-41
    Grados Muneca: -41
    X: 593 Y: 1294
    a67
    Grados Brazo: 67
    b-25
    Grados AnteBrazo: -25
    c-41
    Grados Muneca: -41
    X: 594 Y: 1293
    a67
    Grados Brazo: 67
    b-26
    Grados AnteBrazo: -26
    c-41
    Grados Muneca: -41
    X: 594 Y: 1292
    a67
    Grados Brazo: 67
    b-26
    Grados AnteBrazo: -26
    c-41
    Grados Muneca: -41
    X: 594 Y: 1291
    a67
    Grados Brazo: 67
    b-26
    Grados AnteBrazo: -26
    c-41
    Grados Muneca: -41
    X: 594 Y: 1290
    a67
    Grados Brazo: 67
    b-26
    Grados AnteBrazo: -26
    c-41
    Grados Muneca: -41
    X: 594 Y: 1289
    a67
    Grados Brazo: 67
    b-26
    Grados AnteBrazo: -26
    c-41
    Grados Muneca: -41
    X: 595 Y: 1288
    a67
    Grados Brazo: 67
    b-26
    Grados AnteBrazo: -26
    c-41
    Grados Muneca: -41
    X: 595 Y: 1287
    a67
    Grados Brazo: 67
    b-26
    Grados AnteBrazo: -26
    c-41
    Grados Muneca: -41
    X: 595 Y: 1286
    a67
    Grados Brazo: 67
    b-26
    Grados AnteBrazo: -26
    c-41
    Grados Muneca: -41
    X: 595 Y: 1285
    a67
    Grados Brazo: 67
    b-26
    Grados AnteBrazo: -26
    c-41
    Grados Muneca: -41
    X: 596 Y: 1284
    a67
    Grados Brazo: 67
    b-27
    Grados AnteBrazo: -27
    c-41
    Grados Muneca: -41
    X: 596 Y: 1283
    a68
    Grados Brazo: 68
    b-27
    Grados AnteBrazo: -27
    c-41
    Grados Muneca: -41
    X: 596 Y: 1282
    a68
    Grados Brazo: 68
    b-27
    Grados AnteBrazo: -27
    c-41
    Grados Muneca: -41
    X: 596 Y: 1281
    a68
    Grados Brazo: 68
    b-27
    Grados AnteBrazo: -27
    c-41
    Grados Muneca: -41
    X: 596 Y: 1280
    a68
    Grados Brazo: 68
    b-27
    Grados AnteBrazo: -27
    c-41
    Grados Muneca: -41
    X: 597 Y: 1279
    a68
    Grados Brazo: 68
    b-27
    Grados AnteBrazo: -27
    c-41
    Grados Muneca: -41
    X: 597 Y: 1278
    a68
    Grados Brazo: 68
    b-27
    Grados AnteBrazo: -27
    c-41
    Grados Muneca: -41
    X: 597 Y: 1277
    a68
    Grados Brazo: 68
    b-27
    Grados AnteBrazo: -27
    c-41
    Grados Muneca: -41
    X: 597 Y: 1276
    a68
    Grados Brazo: 68
    b-27
    Grados AnteBrazo: -27
    c-41
    Grados Muneca: -41
    X: 598 Y: 1275
    a68
    Grados Brazo: 68
    b-27
    Grados AnteBrazo: -27
    c-41
    Grados Muneca: -41
    X: 598 Y: 1274
    a68
    Grados Brazo: 68
    b-28
    Grados AnteBrazo: -28
    c-41
    Grados Muneca: -41
    X: 598 Y: 1273
    a68
    Grados Brazo: 68
    b-28
    Grados AnteBrazo: -28
    c-40
    Grados Muneca: -40
    X: 598 Y: 1272
    a68
    Grados Brazo: 68
    b-28
    Grados AnteBrazo: -28
    c-40
    Grados Muneca: -40
    X: 598 Y: 1271
    a68
    Grados Brazo: 68
    b-28
    Grados AnteBrazo: -28
    c-40
    Grados Muneca: -40
    X: 599 Y: 1270
    a68
    Grados Brazo: 68
    b-28
    Grados AnteBrazo: -28
    c-40
    Grados Muneca: -40
    X: 599 Y: 1269
    a68
    Grados Brazo: 68
    b-28
    Grados AnteBrazo: -28
    c-40
    Grados Muneca: -40
    X: 599 Y: 1268
    a68
    Grados Brazo: 68
    b-28
    Grados AnteBrazo: -28
    c-40
    Grados Muneca: -40
    X: 599 Y: 1267
    a68
    Grados Brazo: 68
    b-28
    Grados AnteBrazo: -28
    c-40
    Grados Muneca: -40
    X: 600 Y: 1266
    a68
    Grados Brazo: 68
    b-28
    Grados AnteBrazo: -28
    c-40
    Grados Muneca: -40
    X: 600 Y: 1265
    a69
    Grados Brazo: 69
    b-28
    Grados AnteBrazo: -28
    c-40
    Grados Muneca: -40
    X: 600 Y: 1264
    a69
    Grados Brazo: 69
    b-29
    Grados AnteBrazo: -29
    c-40
    Grados Muneca: -40
    X: 600 Y: 1263
    a69
    Grados Brazo: 69
    b-29
    Grados AnteBrazo: -29
    c-40
    Grados Muneca: -40
    X: 600 Y: 1262
    a69
    Grados Brazo: 69
    b-29
    Grados AnteBrazo: -29
    c-40
    Grados Muneca: -40
    X: 601 Y: 1261
    a69
    Grados Brazo: 69
    b-29
    Grados AnteBrazo: -29
    c-40
    Grados Muneca: -40
    X: 601 Y: 1260
    a69
    Grados Brazo: 69
    b-29
    Grados AnteBrazo: -29
    c-40
    Grados Muneca: -40
    X: 601 Y: 1259
    a69
    Grados Brazo: 69
    b-29
    Grados AnteBrazo: -29
    c-40
    Grados Muneca: -40
    X: 601 Y: 1258
    a69
    Grados Brazo: 69
    b-29
    Grados AnteBrazo: -29
    c-40
    Grados Muneca: -40
    X: 602 Y: 1257
    a69
    Grados Brazo: 69
    b-29
    Grados AnteBrazo: -29
    c-40
    Grados Muneca: -40
    X: 602 Y: 1256
    a69
    Grados Brazo: 69
    b-29
    Grados AnteBrazo: -29
    c-40
    Grados Muneca: -40
    X: 602 Y: 1255
    a69
    Grados Brazo: 69
    b-29
    Grados AnteBrazo: -29
    c-40
    Grados Muneca: -40
    X: 602 Y: 1254
    a69
    Grados Brazo: 69
    b-30
    Grados AnteBrazo: -30
    c-40
    Grados Muneca: -40
    X: 602 Y: 1253
    a69
    Grados Brazo: 69
    b-30
    Grados AnteBrazo: -30
    c-40
    Grados Muneca: -40
    X: 603 Y: 1252
    a69
    Grados Brazo: 69
    b-30
    Grados AnteBrazo: -30
    c-40
    Grados Muneca: -40
    X: 603 Y: 1251
    a69
    Grados Brazo: 69
    b-30
    Grados AnteBrazo: -30
    c-40
    Grados Muneca: -40
    X: 603 Y: 1250
    a69
    Grados Brazo: 69
    b-30
    Grados AnteBrazo: -30
    c-39
    Grados Muneca: -39
    X: 603 Y: 1249
    a69
    Grados Brazo: 69
    b-30
    Grados AnteBrazo: -30
    c-39
    Grados Muneca: -39
    X: 604 Y: 1248
    a69
    Grados Brazo: 69
    b-30
    Grados AnteBrazo: -30
    c-39
    Grados Muneca: -39
    X: 604 Y: 1247
    a70
    Grados Brazo: 70
    b-30
    Grados AnteBrazo: -30
    c-39
    Grados Muneca: -39
    X: 604 Y: 1246
    a70
    Grados Brazo: 70
    b-30
    Grados AnteBrazo: -30
    c-39
    Grados Muneca: -39
    X: 604 Y: 1245
    a70
    Grados Brazo: 70
    b-30
    Grados AnteBrazo: -30
    c-39
    Grados Muneca: -39
    X: 604 Y: 1244
    a70
    Grados Brazo: 70
    b-31
    Grados AnteBrazo: -31
    c-39
    Grados Muneca: -39
    X: 605 Y: 1243
    a70
    Grados Brazo: 70
    b-31
    Grados AnteBrazo: -31
    c-39
    Grados Muneca: -39
    X: 605 Y: 1242
    a70
    Grados Brazo: 70
    b-31
    Grados AnteBrazo: -31
    c-39
    Grados Muneca: -39
    X: 605 Y: 1241
    a70
    Grados Brazo: 70
    b-31
    Grados AnteBrazo: -31
    c-39
    Grados Muneca: -39
    X: 605 Y: 1240
    a70
    Grados Brazo: 70
    b-31
    Grados AnteBrazo: -31
    c-39
    Grados Muneca: -39
    X: 606 Y: 1239
    a70
    Grados Brazo: 70
    b-31
    Grados AnteBrazo: -31
    c-39
    Grados Muneca: -39
    X: 606 Y: 1238
    Valores fuera de los limites del Brazo: 606 - 1237
    Grados Brazo: 70
    b-31
    Grados AnteBrazo: -31
    c-39
    Grados Muneca: -39
    X: 606 Y: 1237
    Valores fuera de los limites del Brazo: 606 - 1236
    Grados Brazo: 70
    b-31
    Grados AnteBrazo: -31
    c-39
    Grados Muneca: -39
    X: 606 Y: 1236
    Valores fuera de los limites del Brazo: 606 - 1235
    Grados Brazo: 70
    b-31
    Grados AnteBrazo: -31
    c-39
    Grados Muneca: -39
    X: 606 Y: 1235
    Valores fuera de los limites del Brazo: 607 - 1234
    Grados Brazo: 70
    b-31
    Grados AnteBrazo: -31
    c-39
    Grados Muneca: -39
    X: 607 Y: 1234
    Valores fuera de los limites del Brazo: 607 - 1233
    Grados Brazo: 70
    b-32
    Grados AnteBrazo: -32
    c-39
    Grados Muneca: -39
    X: 607 Y: 1233
    Valores fuera de los limites del Brazo: 607 - 1232
    Grados Brazo: 70
    b-32
    Grados AnteBrazo: -32
    c-39
    Grados Muneca: -39
    X: 607 Y: 1232
    Valores fuera de los limites del Brazo: 607 - 1231
    Grados Brazo: 70
    b-32
    Grados AnteBrazo: -32
    c-39
    Grados Muneca: -39
    X: 607 Y: 1231
    Valores fuera de los limites del Brazo: 608 - 1230
    Grados Brazo: 70
    b-32
    Grados AnteBrazo: -32
    c-39
    Grados Muneca: -39
    X: 608 Y: 1230
    Valores fuera de los limites del Brazo: 608 - 1229
    Grados Brazo: 70
    b-32
    Grados AnteBrazo: -32
    c-39
    Grados Muneca: -39
    X: 608 Y: 1229
    Valores fuera de los limites del Brazo: 608 - 1228
    Grados Brazo: 70
    b-32
    Grados AnteBrazo: -32
    c-39
    Grados Muneca: -39
    X: 608 Y: 1228
    Valores fuera de los limites del Brazo: 608 - 1227
    Grados Brazo: 70
    b-32
    Grados AnteBrazo: -32
    c-39
    Grados Muneca: -39
    X: 608 Y: 1227
    Valores fuera de los limites del Brazo: 608 - 1226
    Grados Brazo: 70
    b-32
    Grados AnteBrazo: -32
    c-39
    Grados Muneca: -39
    X: 608 Y: 1226
    Valores fuera de los limites del Brazo: 609 - 1225
    Grados Brazo: 70
    b-32
    Grados AnteBrazo: -32
    c-38
    Grados Muneca: -38
    X: 609 Y: 1225
    Valores fuera de los limites del Brazo: 609 - 1224
    Grados Brazo: 70
    b-32
    Grados AnteBrazo: -32
    c-38
    Grados Muneca: -38
    X: 609 Y: 1224
    Valores fuera de los limites del Brazo: 609 - 1223
    Grados Brazo: 70
    b-32
    Grados AnteBrazo: -32
    c-38
    Grados Muneca: -38
    X: 609 Y: 1223
    Valores fuera de los limites del Brazo: 609 - 1222
    Grados Brazo: 70
    b-33
    Grados AnteBrazo: -33
    c-38
    Grados Muneca: -38
    X: 609 Y: 1222
    Valores fuera de los limites del Brazo: 610 - 1221
    Grados Brazo: 70
    b-33
    Grados AnteBrazo: -33
    c-38
    Grados Muneca: -38
    X: 610 Y: 1221
    Valores fuera de los limites del Brazo: 610 - 1220
    Grados Brazo: 70
    b-33
    Grados AnteBrazo: -33
    c-38
    Grados Muneca: -38
    X: 610 Y: 1220
    Valores fuera de los limites del Brazo: 610 - 1219
    Grados Brazo: 70
    b-33
    Grados AnteBrazo: -33
    c-38
    Grados Muneca: -38
    X: 610 Y: 1219
    Valores fuera de los limites del Brazo: 610 - 1218
    Grados Brazo: 70
    b-33
    Grados AnteBrazo: -33
    c-38
    Grados Muneca: -38
    X: 610 Y: 1218
    Valores fuera de los limites del Brazo: 610 - 1217
    Grados Brazo: 70
    b-33
    Grados AnteBrazo: -33
    c-38
    Grados Muneca: -38
    X: 610 Y: 1217
    Valores fuera de los limites del Brazo: 611 - 1216
    Grados Brazo: 70
    b-33
    Grados AnteBrazo: -33
    c-38
    Grados Muneca: -38
    X: 611 Y: 1216
    Valores fuera de los limites del Brazo: 611 - 1215
    Grados Brazo: 70
    b-33
    Grados AnteBrazo: -33
    c-38
    Grados Muneca: -38
    X: 611 Y: 1215
    Valores fuera de los limites del Brazo: 611 - 1214
    Grados Brazo: 70
    b-33
    Grados AnteBrazo: -33
    c-38
    Grados Muneca: -38
    X: 611 Y: 1214
    Valores fuera de los limites del Brazo: 611 - 1213
    Grados Brazo: 70
    b-33
    Grados AnteBrazo: -33
    c-38
    Grados Muneca: -38
    X: 611 Y: 1213
    Valores fuera de los limites del Brazo: 612 - 1212
    Grados Brazo: 70
    b-34
    Grados AnteBrazo: -34
    c-38
    Grados Muneca: -38
    X: 612 Y: 1212
    Valores fuera de los limites del Brazo: 612 - 1211
    Grados Brazo: 70
    b-34
    Grados AnteBrazo: -34
    c-38
    Grados Muneca: -38
    X: 612 Y: 1211
    Valores fuera de los limites del Brazo: 612 - 1210
    Grados Brazo: 70
    b-34
    Grados AnteBrazo: -34
    c-38
    Grados Muneca: -38
    X: 612 Y: 1210
    Valores fuera de los limites del Brazo: 612 - 1209
    Grados Brazo: 70
    b-34
    Grados AnteBrazo: -34
    c-38
    Grados Muneca: -38
    X: 612 Y: 1209
    Valores fuera de los limites del Brazo: 613 - 1208
    Grados Brazo: 70
    b-34
    Grados AnteBrazo: -34
    c-38
    Grados Muneca: -38
    X: 613 Y: 1208
    Valores fuera de los limites del Brazo: 613 - 1207
    Grados Brazo: 70
    b-34
    Grados AnteBrazo: -34
    c-38
    Grados Muneca: -38
    X: 613 Y: 1207
    Valores fuera de los limites del Brazo: 613 - 1206
    Grados Brazo: 70
    b-34
    Grados AnteBrazo: -34
    c-38
    Grados Muneca: -38
    X: 613 Y: 1206
    Valores fuera de los limites del Brazo: 613 - 1205
    Grados Brazo: 70
    b-34
    Grados AnteBrazo: -34
    c-38
    Grados Muneca: -38
    X: 613 Y: 1205
    Valores fuera de los limites del Brazo: 613 - 1204
    Grados Brazo: 70
    b-34
    Grados AnteBrazo: -34
    c-38
    Grados Muneca: -38
    X: 613 Y: 1204
    Valores fuera de los limites del Brazo: 614 - 1203
    Grados Brazo: 70
    b-34
    Grados AnteBrazo: -34
    c-37
    Grados Muneca: -37
    X: 614 Y: 1203
    Valores fuera de los limites del Brazo: 614 - 1202
    Grados Brazo: 70
    b-35
    Grados AnteBrazo: -35
    c-37
    Grados Muneca: -37
    X: 614 Y: 1202
    Valores fuera de los limites del Brazo: 614 - 1201
    Grados Brazo: 70
    b-35
    Grados AnteBrazo: -35
    c-37
    Grados Muneca: -37
    X: 614 Y: 1201
    Valores fuera de los limites del Brazo: 614 - 1200
    Grados Brazo: 70
    b-35
    Grados AnteBrazo: -35
    c-37
    Grados Muneca: -37
    X: 614 Y: 1200
    Valores fuera de los limites del Brazo: 615 - 1199
    Grados Brazo: 70
    b-35
    Grados AnteBrazo: -35
    c-37
    Grados Muneca: -37
    X: 615 Y: 1199
    Valores fuera de los limites del Brazo: 615 - 1198
    Grados Brazo: 70
    b-35
    Grados AnteBrazo: -35
    c-37
    Grados Muneca: -37
    X: 615 Y: 1198
    Valores fuera de los limites del Brazo: 615 - 1197
    Grados Brazo: 70
    b-35
    Grados AnteBrazo: -35
    c-37
    Grados Muneca: -37
    X: 615 Y: 1197
    Valores fuera de los limites del Brazo: 615 - 1196
    Grados Brazo: 70
    b-35
    Grados AnteBrazo: -35
    c-37
    Grados Muneca: -37
    X: 615 Y: 1196
    Valores fuera de los limites del Brazo: 615 - 1195
    Grados Brazo: 70
    b-35
    Grados AnteBrazo: -35
    c-37
    Grados Muneca: -37
    X: 615 Y: 1195
    Valores fuera de los limites del Brazo: 616 - 1194
    Grados Brazo: 70
    b-35
    Grados AnteBrazo: -35
    c-37
    Grados Muneca: -37
    X: 616 Y: 1194
    Valores fuera de los limites del Brazo: 616 - 1193
    Grados Brazo: 70
    b-35
    Grados AnteBrazo: -35
    c-37
    Grados Muneca: -37
    X: 616 Y: 1193
    Valores fuera de los limites del Brazo: 616 - 1192
    Grados Brazo: 70
    b-36
    Grados AnteBrazo: -36
    c-37
    Grados Muneca: -37
    X: 616 Y: 1192
    Valores fuera de los limites del Brazo: 616 - 1191
    Grados Brazo: 70
    b-36
    Grados AnteBrazo: -36
    c-37
    Grados Muneca: -37
    X: 616 Y: 1191
    Valores fuera de los limites del Brazo: 617 - 1190
    Grados Brazo: 70
    b-36
    Grados AnteBrazo: -36
    c-37
    Grados Muneca: -37
    X: 617 Y: 1190
    Valores fuera de los limites del Brazo: 617 - 1189
    Grados Brazo: 70
    b-36
    Grados AnteBrazo: -36
    c-37
    Grados Muneca: -37
    X: 617 Y: 1189
    Valores fuera de los limites del Brazo: 617 - 1188
    Grados Brazo: 70
    b-36
    Grados AnteBrazo: -36
    c-37
    Grados Muneca: -37
    X: 617 Y: 1188
    Valores fuera de los limites del Brazo: 617 - 1187
    Grados Brazo: 70
    b-36
    Grados AnteBrazo: -36
    c-37
    Grados Muneca: -37
    X: 617 Y: 1187
    Valores fuera de los limites del Brazo: 617 - 1186
    Grados Brazo: 70
    b-36
    Grados AnteBrazo: -36
    c-37
    Grados Muneca: -37
    X: 617 Y: 1186
    Valores fuera de los limites del Brazo: 618 - 1185
    Grados Brazo: 70
    b-36
    Grados AnteBrazo: -36
    c-37
    Grados Muneca: -37
    X: 618 Y: 1185
    Valores fuera de los limites del Brazo: 618 - 1184
    Grados Brazo: 70
    b-36
    Grados AnteBrazo: -36
    c-37
    Grados Muneca: -37
    X: 618 Y: 1184
    Valores fuera de los limites del Brazo: 618 - 1183
    Grados Brazo: 70
    b-36
    Grados AnteBrazo: -36
    c-37
    Grados Muneca: -37
    X: 618 Y: 1183
    Valores fuera de los limites del Brazo: 618 - 1182
    Grados Brazo: 70
    b-36
    Grados AnteBrazo: -36
    c-37
    Grados Muneca: -37
    X: 618 Y: 1182
    Valores fuera de los limites del Brazo: 619 - 1181
    Grados Brazo: 70
    b-37
    Grados AnteBrazo: -37
    c-37
    Grados Muneca: -37
    X: 619 Y: 1181
    Valores fuera de los limites del Brazo: 619 - 1180
    Grados Brazo: 70
    b-37
    Grados AnteBrazo: -37
    c-36
    Grados Muneca: -36
    X: 619 Y: 1180
    Valores fuera de los limites del Brazo: 619 - 1179
    Grados Brazo: 70
    b-37
    Grados AnteBrazo: -37
    c-36
    Grados Muneca: -36
    X: 619 Y: 1179
    Valores fuera de los limites del Brazo: 619 - 1178
    Grados Brazo: 70
    b-37
    Grados AnteBrazo: -37
    c-36
    Grados Muneca: -36
    X: 619 Y: 1178
    Valores fuera de los limites del Brazo: 619 - 1177
    Grados Brazo: 70
    b-37
    Grados AnteBrazo: -37
    c-36
    Grados Muneca: -36
    X: 619 Y: 1177
    Valores fuera de los limites del Brazo: 620 - 1176
    Grados Brazo: 70
    b-37
    Grados AnteBrazo: -37
    c-36
    Grados Muneca: -36
    X: 620 Y: 1176
    Valores fuera de los limites del Brazo: 620 - 1175
    Grados Brazo: 70
    b-37
    Grados AnteBrazo: -37
    c-36
    Grados Muneca: -36
    X: 620 Y: 1175
    Valores fuera de los limites del Brazo: 620 - 1174
    Grados Brazo: 70
    b-37
    Grados AnteBrazo: -37
    c-36
    Grados Muneca: -36
    X: 620 Y: 1174
    Valores fuera de los limites del Brazo: 620 - 1173
    Grados Brazo: 70
    b-37
    Grados AnteBrazo: -37
    c-36
    Grados Muneca: -36
    X: 620 Y: 1173
    Valores fuera de los limites del Brazo: 621 - 1172
    Grados Brazo: 70
    b-37
    Grados AnteBrazo: -37
    c-36
    Grados Muneca: -36
    X: 621 Y: 1172
    Valores fuera de los limites del Brazo: 621 - 1171
    Grados Brazo: 70
    b-38
    Grados AnteBrazo: -38
    c-36
    Grados Muneca: -36
    X: 621 Y: 1171
    Valores fuera de los limites del Brazo: 621 - 1170
    Grados Brazo: 70
    b-38
    Grados AnteBrazo: -38
    c-36
    Grados Muneca: -36
    X: 621 Y: 1170
    Valores fuera de los limites del Brazo: 621 - 1169
    Grados Brazo: 70
    b-38
    Grados AnteBrazo: -38
    c-36
    Grados Muneca: -36
    X: 621 Y: 1169
    Valores fuera de los limites del Brazo: 621 - 1168
    Grados Brazo: 70
    b-38
    Grados AnteBrazo: -38
    c-36
    Grados Muneca: -36
    X: 621 Y: 1168
    Valores fuera de los limites del Brazo: 622 - 1167
    Grados Brazo: 70
    b-38
    Grados AnteBrazo: -38
    c-36
    Grados Muneca: -36
    X: 622 Y: 1167
    Valores fuera de los limites del Brazo: 622 - 1166
    Grados Brazo: 70
    b-38
    Grados AnteBrazo: -38
    c-36
    Grados Muneca: -36
    X: 622 Y: 1166
    Valores fuera de los limites del Brazo: 622 - 1165
    Grados Brazo: 70
    b-38
    Grados AnteBrazo: -38
    c-36
    Grados Muneca: -36
    X: 622 Y: 1165
    Valores fuera de los limites del Brazo: 622 - 1164
    Grados Brazo: 70
    b-38
    Grados AnteBrazo: -38
    c-36
    Grados Muneca: -36
    X: 622 Y: 1164
    Valores fuera de los limites del Brazo: 623 - 1163
    Grados Brazo: 70
    b-38
    Grados AnteBrazo: -38
    c-36
    Grados Muneca: -36
    X: 623 Y: 1163
    Valores fuera de los limites del Brazo: 623 - 1162
    Grados Brazo: 70
    b-38
    Grados AnteBrazo: -38
    c-36
    Grados Muneca: -36
    X: 623 Y: 1162
    Valores fuera de los limites del Brazo: 623 - 1161
    Grados Brazo: 70
    b-39
    Grados AnteBrazo: -39
    c-36
    Grados Muneca: -36
    X: 623 Y: 1161
    Valores fuera de los limites del Brazo: 623 - 1160
    Grados Brazo: 70
    b-39
    Grados AnteBrazo: -39
    c-36
    Grados Muneca: -36
    X: 623 Y: 1160
    Valores fuera de los limites del Brazo: 623 - 1159
    Grados Brazo: 70
    b-39
    Grados AnteBrazo: -39
    c-36
    Grados Muneca: -36
    X: 623 Y: 1159
    Valores fuera de los limites del Brazo: 624 - 1158
    Grados Brazo: 70
    b-39
    Grados AnteBrazo: -39
    c-36
    Grados Muneca: -36
    X: 624 Y: 1158
    Valores fuera de los limites del Brazo: 624 - 1157
    Grados Brazo: 70
    b-39
    Grados AnteBrazo: -39
    c-36
    Grados Muneca: -36
    X: 624 Y: 1157
    Valores fuera de los limites del Brazo: 624 - 1156
    Grados Brazo: 70
    b-39
    Grados AnteBrazo: -39
    c-36
    Grados Muneca: -36
    X: 624 Y: 1156
    Valores fuera de los limites del Brazo: 624 - 1155
    Grados Brazo: 70
    b-39
    Grados AnteBrazo: -39
    c-35
    Grados Muneca: -35
    X: 624 Y: 1155
    Valores fuera de los limites del Brazo: 625 - 1154
    Grados Brazo: 70
    b-39
    Grados AnteBrazo: -39
    c-35
    Grados Muneca: -35
    X: 625 Y: 1154
    Valores fuera de los limites del Brazo: 625 - 1153
    Grados Brazo: 70
    b-39
    Grados AnteBrazo: -39
    c-35
    Grados Muneca: -35
    X: 625 Y: 1153
    Valores fuera de los limites del Brazo: 625 - 1152
    Grados Brazo: 70
    b-39
    Grados AnteBrazo: -39
    c-35
    Grados Muneca: -35
    X: 625 Y: 1152
    Valores fuera de los limites del Brazo: 625 - 1151
    Grados Brazo: 70
    b-39
    Grados AnteBrazo: -39
    c-35
    Grados Muneca: -35
    X: 625 Y: 1151
    Valores fuera de los limites del Brazo: 625 - 1150
    Grados Brazo: 70
    b-40
    Grados AnteBrazo: -40
    c-35
    Grados Muneca: -35
    X: 625 Y: 1150
    Valores fuera de los limites del Brazo: 626 - 1149
    Grados Brazo: 70
    b-40
    Grados AnteBrazo: -40
    c-35
    Grados Muneca: -35
    X: 626 Y: 1149
    Valores fuera de los limites del Brazo: 626 - 1148
    Grados Brazo: 70
    b-40
    Grados AnteBrazo: -40
    c-35
    Grados Muneca: -35
    X: 626 Y: 1148
    Valores fuera de los limites del Brazo: 626 - 1147
    Grados Brazo: 70
    b-40
    Grados AnteBrazo: -40
    c-35
    Grados Muneca: -35
    X: 626 Y: 1147
    Valores fuera de los limites del Brazo: 626 - 1146
    Grados Brazo: 70
    b-40
    Grados AnteBrazo: -40
    c-35
    Grados Muneca: -35
    X: 626 Y: 1146
    Valores fuera de los limites del Brazo: 627 - 1145
    Grados Brazo: 70
    b-40
    Grados AnteBrazo: -40
    c-35
    Grados Muneca: -35
    X: 627 Y: 1145
    Valores fuera de los limites del Brazo: 627 - 1144
    Grados Brazo: 70
    b-40
    Grados AnteBrazo: -40
    c-35
    Grados Muneca: -35
    X: 627 Y: 1144
    Valores fuera de los limites del Brazo: 627 - 1143
    Grados Brazo: 70
    b-40
    Grados AnteBrazo: -40
    c-35
    Grados Muneca: -35
    X: 627 Y: 1143
    Valores fuera de los limites del Brazo: 627 - 1142
    Grados Brazo: 70
    b-40
    Grados AnteBrazo: -40
    c-35
    Grados Muneca: -35
    X: 627 Y: 1142
    Valores fuera de los limites del Brazo: 627 - 1141
    Grados Brazo: 70
    b-40
    Grados AnteBrazo: -40
    c-35
    Grados Muneca: -35
    X: 627 Y: 1141
    Valores fuera de los limites del Brazo: 628 - 1140
    Grados Brazo: 70
    b-40
    Grados AnteBrazo: -40
    c-35
    Grados Muneca: -35
    X: 628 Y: 1140
    Valores fuera de los limites del Brazo: 628 - 1139
    Grados Brazo: 70
    b-41
    Grados AnteBrazo: -41
    c-35
    Grados Muneca: -35
    X: 628 Y: 1139
    Valores fuera de los limites del Brazo: 628 - 1138
    Grados Brazo: 70
    b-41
    Grados AnteBrazo: -41
    c-35
    Grados Muneca: -35
    X: 628 Y: 1138
    Valores fuera de los limites del Brazo: 628 - 1137
    Grados Brazo: 70
    b-41
    Grados AnteBrazo: -41
    c-35
    Grados Muneca: -35
    X: 628 Y: 1137
    Valores fuera de los limites del Brazo: 629 - 1136
    Grados Brazo: 70
    b-41
    Grados AnteBrazo: -41
    c-35
    Grados Muneca: -35
    X: 629 Y: 1136
    Valores fuera de los limites del Brazo: 629 - 1135
    Grados Brazo: 70
    b-41
    Grados AnteBrazo: -41
    c-35
    Grados Muneca: -35
    X: 629 Y: 1135
    Valores fuera de los limites del Brazo: 629 - 1134
    Grados Brazo: 70
    b-41
    Grados AnteBrazo: -41
    c-35
    Grados Muneca: -35
    X: 629 Y: 1134
    Valores fuera de los limites del Brazo: 629 - 1133
    Grados Brazo: 70
    b-41
    Grados AnteBrazo: -41
    c-35
    Grados Muneca: -35
    X: 629 Y: 1133
    Valores fuera de los limites del Brazo: 629 - 1132
    Grados Brazo: 70
    b-41
    Grados AnteBrazo: -41
    c-35
    Grados Muneca: -35
    X: 629 Y: 1132
    Valores fuera de los limites del Brazo: 630 - 1131
    Grados Brazo: 70
    b-41
    Grados AnteBrazo: -41
    c-34
    Grados Muneca: -34
    X: 630 Y: 1131
    Valores fuera de los limites del Brazo: 630 - 1130
    Grados Brazo: 70
    b-41
    Grados AnteBrazo: -41
    c-34
    Grados Muneca: -34
    X: 630 Y: 1130
    Valores fuera de los limites del Brazo: 630 - 1129
    Grados Brazo: 70
    b-42
    Grados AnteBrazo: -42
    c-34
    Grados Muneca: -34
    X: 630 Y: 1129
    Valores fuera de los limites del Brazo: 630 - 1128
    Grados Brazo: 70
    b-42
    Grados AnteBrazo: -42
    c-34
    Grados Muneca: -34
    X: 630 Y: 1128
    Valores fuera de los limites del Brazo: 631 - 1127
    Grados Brazo: 70
    b-42
    Grados AnteBrazo: -42
    c-34
    Grados Muneca: -34
    X: 631 Y: 1127
    Valores fuera de los limites del Brazo: 631 - 1126
    Grados Brazo: 70
    b-42
    Grados AnteBrazo: -42
    c-34
    Grados Muneca: -34
    X: 631 Y: 1126
    Valores fuera de los limites del Brazo: 631 - 1125
    Grados Brazo: 70
    b-42
    Grados AnteBrazo: -42
    c-34
    Grados Muneca: -34
    X: 631 Y: 1125
    Valores fuera de los limites del Brazo: 631 - 1124
    Grados Brazo: 70
    b-42
    Grados AnteBrazo: -42
    c-34
    Grados Muneca: -34
    X: 631 Y: 1124
    Valores fuera de los limites del Brazo: 631 - 1123
    Grados Brazo: 70
    b-42
    Grados AnteBrazo: -42
    c-34
    Grados Muneca: -34
    X: 631 Y: 1123
    Valores fuera de los limites del Brazo: 632 - 1122
    Grados Brazo: 70
    b-42
    Grados AnteBrazo: -42
    c-34
    Grados Muneca: -34
    X: 632 Y: 1122
    Valores fuera de los limites del Brazo: 632 - 1121
    Grados Brazo: 70
    b-42
    Grados AnteBrazo: -42
    c-34
    Grados Muneca: -34
    X: 632 Y: 1121
    Valores fuera de los limites del Brazo: 632 - 1120
    Grados Brazo: 70
    b-42
    Grados AnteBrazo: -42
    c-34
    Grados Muneca: -34
    X: 632 Y: 1120
    Valores fuera de los limites del Brazo: 632 - 1119
    Grados Brazo: 70
    b-43
    Grados AnteBrazo: -43
    c-34
    Grados Muneca: -34
    X: 632 Y: 1119
    Valores fuera de los limites del Brazo: 633 - 1118
    Grados Brazo: 70
    b-43
    Grados AnteBrazo: -43
    c-34
    Grados Muneca: -34
    X: 633 Y: 1118
    Valores fuera de los limites del Brazo: 633 - 1117
    Grados Brazo: 70
    b-43
    Grados AnteBrazo: -43
    c-34
    Grados Muneca: -34
    X: 633 Y: 1117
    Valores fuera de los limites del Brazo: 633 - 1116
    Grados Brazo: 70
    b-43
    Grados AnteBrazo: -43
    c-34
    Grados Muneca: -34
    X: 633 Y: 1116
    Valores fuera de los limites del Brazo: 633 - 1115
    Grados Brazo: 70
    b-43
    Grados AnteBrazo: -43
    c-34
    Grados Muneca: -34
    X: 633 Y: 1115
    Valores fuera de los limites del Brazo: 633 - 1114
    Grados Brazo: 70
    b-43
    Grados AnteBrazo: -43
    c-34
    Grados Muneca: -34
    X: 633 Y: 1114
    Valores fuera de los limites del Brazo: 634 - 1113
    Grados Brazo: 70
    b-43
    Grados AnteBrazo: -43
    c-34
    Grados Muneca: -34
    X: 634 Y: 1113
    Valores fuera de los limites del Brazo: 634 - 1112
    Grados Brazo: 70
    b-43
    Grados AnteBrazo: -43
    c-34
    Grados Muneca: -34
    X: 634 Y: 1112
    Valores fuera de los limites del Brazo: 634 - 1111
    Grados Brazo: 70
    b-43
    Grados AnteBrazo: -43
    c-34
    Grados Muneca: -34
    X: 634 Y: 1111
    Valores fuera de los limites del Brazo: 634 - 1110
    Grados Brazo: 70
    b-43
    Grados AnteBrazo: -43
    c-34
    Grados Muneca: -34
    X: 634 Y: 1110
    Valores fuera de los limites del Brazo: 635 - 1109
    Grados Brazo: 70
    b-43
    Grados AnteBrazo: -43
    c-34
    Grados Muneca: -34
    X: 635 Y: 1109
    Valores fuera de los limites del Brazo: 635 - 1108
    Grados Brazo: 70
    b-44
    Grados AnteBrazo: -44
    c-34
    Grados Muneca: -34
    X: 635 Y: 1108
    Valores fuera de los limites del Brazo: 635 - 1107
    Grados Brazo: 70
    b-44
    Grados AnteBrazo: -44
    c-33
    Grados Muneca: -33
    X: 635 Y: 1107
    Valores fuera de los limites del Brazo: 635 - 1106
    Grados Brazo: 70
    b-44
    Grados AnteBrazo: -44
    c-33
    Grados Muneca: -33
    X: 635 Y: 1106
    Valores fuera de los limites del Brazo: 635 - 1105
    Grados Brazo: 70
    b-44
    Grados AnteBrazo: -44
    c-33
    Grados Muneca: -33
    X: 635 Y: 1105
    Valores fuera de los limites del Brazo: 636 - 1104
    Grados Brazo: 70
    b-44
    Grados AnteBrazo: -44
    c-33
    Grados Muneca: -33
    X: 636 Y: 1104
    Valores fuera de los limites del Brazo: 636 - 1103
    Grados Brazo: 70
    b-44
    Grados AnteBrazo: -44
    c-33
    Grados Muneca: -33
    X: 636 Y: 1103
    Valores fuera de los limites del Brazo: 636 - 1102
    Grados Brazo: 70
    b-44
    Grados AnteBrazo: -44
    c-33
    Grados Muneca: -33
    X: 636 Y: 1102
    Valores fuera de los limites del Brazo: 636 - 1101
    Grados Brazo: 70
    b-44
    Grados AnteBrazo: -44
    c-33
    Grados Muneca: -33
    X: 636 Y: 1101
    Valores fuera de los limites del Brazo: 637 - 1100
    Grados Brazo: 70
    b-44
    Grados AnteBrazo: -44
    c-33
    Grados Muneca: -33
    X: 637 Y: 1100
    Valores fuera de los limites del Brazo: 637 - 1099
    Grados Brazo: 70
    b-44
    Grados AnteBrazo: -44
    c-33
    Grados Muneca: -33
    X: 637 Y: 1099
    Valores fuera de los limites del Brazo: 637 - 1098
    Grados Brazo: 70
    b-44
    Grados AnteBrazo: -44
    c-33
    Grados Muneca: -33
    X: 637 Y: 1098
    Valores fuera de los limites del Brazo: 637 - 1097
    Grados Brazo: 70
    b-45
    Grados AnteBrazo: -45
    c-33
    Grados Muneca: -33
    X: 637 Y: 1097
    Valores fuera de los limites del Brazo: 637 - 1096
    Grados Brazo: 70
    b-45
    Grados AnteBrazo: -45
    c-33
    Grados Muneca: -33
    X: 637 Y: 1096
    Valores fuera de los limites del Brazo: 638 - 1095
    Grados Brazo: 70
    b-45
    Grados AnteBrazo: -45
    c-33
    Grados Muneca: -33
    X: 638 Y: 1095
    Valores fuera de los limites del Brazo: 638 - 1094
    Grados Brazo: 70
    b-45
    Grados AnteBrazo: -45
    c-33
    Grados Muneca: -33
    X: 638 Y: 1094
    Valores fuera de los limites del Brazo: 638 - 1093
    Grados Brazo: 70
    b-45
    Grados AnteBrazo: -45
    c-33
    Grados Muneca: -33
    X: 638 Y: 1093
    Valores fuera de los limites del Brazo: 638 - 1092
    Grados Brazo: 70
    b-45
    Grados AnteBrazo: -45
    c-33
    Grados Muneca: -33
    X: 638 Y: 1092
    Valores fuera de los limites del Brazo: 639 - 1091
    Grados Brazo: 70
    b-45
    Grados AnteBrazo: -45
    c-33
    Grados Muneca: -33
    X: 639 Y: 1091
    Valores fuera de los limites del Brazo: 639 - 1090
    Grados Brazo: 70
    b-45
    Grados AnteBrazo: -45
    c-33
    Grados Muneca: -33
    X: 639 Y: 1090
    Valores fuera de los limites del Brazo: 639 - 1089
    Grados Brazo: 70
    b-45
    Grados AnteBrazo: -45
    c-33
    Grados Muneca: -33
    X: 639 Y: 1089
    Valores fuera de los limites del Brazo: 639 - 1088
    Grados Brazo: 70
    b-45
    Grados AnteBrazo: -45
    c-33
    Grados Muneca: -33
    X: 639 Y: 1088
    Valores fuera de los limites del Brazo: 639 - 1087
    Grados Brazo: 70
    b-46
    Grados AnteBrazo: -46
    c-33
    Grados Muneca: -33
    X: 639 Y: 1087
    Valores fuera de los limites del Brazo: 640 - 1086
    Grados Brazo: 70
    b-46
    Grados AnteBrazo: -46
    c-33
    Grados Muneca: -33
    X: 640 Y: 1086
    Valores fuera de los limites del Brazo: 640 - 1085
    Grados Brazo: 70
    b-46
    Grados AnteBrazo: -46
    c-33
    Grados Muneca: -33
    X: 640 Y: 1085
    Valores fuera de los limites del Brazo: 640 - 1084
    Grados Brazo: 70
    b-46
    Grados AnteBrazo: -46
    c-33
    Grados Muneca: -33
    X: 640 Y: 1084
    Valores fuera de los limites del Brazo: 640 - 1083
    Grados Brazo: 70
    b-46
    Grados AnteBrazo: -46
    c-33
    Grados Muneca: -33
    X: 640 Y: 1083
    Valores fuera de los limites del Brazo: 641 - 1082
    Grados Brazo: 70
    b-46
    Grados AnteBrazo: -46
    c-32
    Grados Muneca: -32
    X: 641 Y: 1082
    Valores fuera de los limites del Brazo: 641 - 1081
    Grados Brazo: 70
    b-46
    Grados AnteBrazo: -46
    c-32
    Grados Muneca: -32
    X: 641 Y: 1081
    Valores fuera de los limites del Brazo: 641 - 1080
    Grados Brazo: 70
    b-46
    Grados AnteBrazo: -46
    c-32
    Grados Muneca: -32
    X: 641 Y: 1080
    Valores fuera de los limites del Brazo: 641 - 1079
    Grados Brazo: 70
    b-46
    Grados AnteBrazo: -46
    c-32
    Grados Muneca: -32
    X: 641 Y: 1079
    Valores fuera de los limites del Brazo: 642 - 1078
    Grados Brazo: 70
    b-46
    Grados AnteBrazo: -46
    c-32
    Grados Muneca: -32
    X: 642 Y: 1078
    Valores fuera de los limites del Brazo: 642 - 1077
    Grados Brazo: 70
    b-46
    Grados AnteBrazo: -46
    c-32
    Grados Muneca: -32
    X: 642 Y: 1077
    Valores fuera de los limites del Brazo: 642 - 1076
    Grados Brazo: 70
    b-47
    Grados AnteBrazo: -47
    c-32
    Grados Muneca: -32
    X: 642 Y: 1076
    Valores fuera de los limites del Brazo: 642 - 1075
    Grados Brazo: 70
    b-47
    Grados AnteBrazo: -47
    c-32
    Grados Muneca: -32
    X: 642 Y: 1075
    Valores fuera de los limites del Brazo: 642 - 1074
    Grados Brazo: 70
    b-47
    Grados AnteBrazo: -47
    c-32
    Grados Muneca: -32
    X: 642 Y: 1074
    Valores fuera de los limites del Brazo: 643 - 1073
    Grados Brazo: 70
    b-47
    Grados AnteBrazo: -47
    c-32
    Grados Muneca: -32
    X: 643 Y: 1073
    Valores fuera de los limites del Brazo: 643 - 1072
    Grados Brazo: 70
    b-47
    Grados AnteBrazo: -47
    c-32
    Grados Muneca: -32
    X: 643 Y: 1072
    Valores fuera de los limites del Brazo: 643 - 1071
    Grados Brazo: 70
    b-47
    Grados AnteBrazo: -47
    c-32
    Grados Muneca: -32
    X: 643 Y: 1071
    Valores fuera de los limites del Brazo: 643 - 1070
    Grados Brazo: 70
    b-47
    Grados AnteBrazo: -47
    c-32
    Grados Muneca: -32
    X: 643 Y: 1070
    Valores fuera de los limites del Brazo: 644 - 1069
    Grados Brazo: 70
    b-47
    Grados AnteBrazo: -47
    c-32
    Grados Muneca: -32
    X: 644 Y: 1069
    Valores fuera de los limites del Brazo: 644 - 1068
    Grados Brazo: 70
    b-47
    Grados AnteBrazo: -47
    c-32
    Grados Muneca: -32
    X: 644 Y: 1068
    Valores fuera de los limites del Brazo: 644 - 1067
    Grados Brazo: 70
    b-47
    Grados AnteBrazo: -47
    c-32
    Grados Muneca: -32
    X: 644 Y: 1067
    Valores fuera de los limites del Brazo: 644 - 1066
    Grados Brazo: 70
    b-47
    Grados AnteBrazo: -47
    c-32
    Grados Muneca: -32
    X: 644 Y: 1066
    Valores fuera de los limites del Brazo: 644 - 1065
    Grados Brazo: 70
    b-48
    Grados AnteBrazo: -48
    c-32
    Grados Muneca: -32
    X: 644 Y: 1065
    Valores fuera de los limites del Brazo: 645 - 1064
    Grados Brazo: 70
    b-48
    Grados AnteBrazo: -48
    c-32
    Grados Muneca: -32
    X: 645 Y: 1064
    Valores fuera de los limites del Brazo: 645 - 1063
    Grados Brazo: 70
    b-48
    Grados AnteBrazo: -48
    c-32
    Grados Muneca: -32
    X: 645 Y: 1063
    Valores fuera de los limites del Brazo: 645 - 1062
    Grados Brazo: 70
    b-48
    Grados AnteBrazo: -48
    c-32
    Grados Muneca: -32
    X: 645 Y: 1062
    Valores fuera de los limites del Brazo: 645 - 1061
    Grados Brazo: 70
    b-48
    Grados AnteBrazo: -48
    c-32
    Grados Muneca: -32
    X: 645 Y: 1061
    Valores fuera de los limites del Brazo: 646 - 1060
    Grados Brazo: 70
    b-48
    Grados AnteBrazo: -48
    c-32
    Grados Muneca: -32
    X: 646 Y: 1060
    Valores fuera de los limites del Brazo: 646 - 1059
    Grados Brazo: 70
    b-48
    Grados AnteBrazo: -48
    c-32
    Grados Muneca: -32
    X: 646 Y: 1059
    Valores fuera de los limites del Brazo: 646 - 1058
    Grados Brazo: 70
    b-48
    Grados AnteBrazo: -48
    c-31
    Grados Muneca: -31
    X: 646 Y: 1058
    Valores fuera de los limites del Brazo: 646 - 1057
    Grados Brazo: 70
    b-48
    Grados AnteBrazo: -48
    c-31
    Grados Muneca: -31
    X: 646 Y: 1057
    Valores fuera de los limites del Brazo: 646 - 1056
    Grados Brazo: 70
    b-48
    Grados AnteBrazo: -48
    c-31
    Grados Muneca: -31
    X: 646 Y: 1056
    Valores fuera de los limites del Brazo: 647 - 1055
    Grados Brazo: 70
    b-48
    Grados AnteBrazo: -48
    c-31
    Grados Muneca: -31
    X: 647 Y: 1055
    Valores fuera de los limites del Brazo: 647 - 1054
    Grados Brazo: 70
    b-49
    Grados AnteBrazo: -49
    c-31
    Grados Muneca: -31
    X: 647 Y: 1054
    Valores fuera de los limites del Brazo: 647 - 1053
    Grados Brazo: 70
    b-49
    Grados AnteBrazo: -49
    c-31
    Grados Muneca: -31
    X: 647 Y: 1053
    Valores fuera de los limites del Brazo: 647 - 1052
    Grados Brazo: 70
    b-49
    Grados AnteBrazo: -49
    c-31
    Grados Muneca: -31
    X: 647 Y: 1052
    Valores fuera de los limites del Brazo: 648 - 1051
    Grados Brazo: 70
    b-49
    Grados AnteBrazo: -49
    c-31
    Grados Muneca: -31
    X: 648 Y: 1051
    Valores fuera de los limites del Brazo: 648 - 1050
    Grados Brazo: 70
    b-49
    Grados AnteBrazo: -49
    c-31
    Grados Muneca: -31
    X: 648 Y: 1050
    Valores fuera de los limites del Brazo: 648 - 1049
    Grados Brazo: 70
    b-49
    Grados AnteBrazo: -49
    c-31
    Grados Muneca: -31
    X: 648 Y: 1049
    Valores fuera de los limites del Brazo: 648 - 1048
    Grados Brazo: 70
    b-49
    Grados AnteBrazo: -49
    c-31
    Grados Muneca: -31
    X: 648 Y: 1048
    Valores fuera de los limites del Brazo: 648 - 1047
    Grados Brazo: 70
    b-49
    Grados AnteBrazo: -49
    c-31
    Grados Muneca: -31
    X: 648 Y: 1047
    Valores fuera de los limites del Brazo: 649 - 1046
    Grados Brazo: 70
    b-49
    Grados AnteBrazo: -49
    c-31
    Grados Muneca: -31
    X: 649 Y: 1046
    Valores fuera de los limites del Brazo: 649 - 1045
    Grados Brazo: 70
    b-49
    Grados AnteBrazo: -49
    c-31
    Grados Muneca: -31
    X: 649 Y: 1045
    Valores fuera de los limites del Brazo: 649 - 1044
    Grados Brazo: 70
    b-49
    Grados AnteBrazo: -49
    c-31
    Grados Muneca: -31
    X: 649 Y: 1044
    Valores fuera de los limites del Brazo: 649 - 1043
    Grados Brazo: 70
    b-50
    Grados AnteBrazo: -50
    c-31
    Grados Muneca: -31
    X: 649 Y: 1043
    Valores fuera de los limites del Brazo: 650 - 1042
    Grados Brazo: 70
    b-50
    Grados AnteBrazo: -50
    c-31
    Grados Muneca: -31
    X: 650 Y: 1042
    Valores fuera de los limites del Brazo: 650 - 1041
    Grados Brazo: 70
    b-50
    Grados AnteBrazo: -50
    c-31
    Grados Muneca: -31
    X: 650 Y: 1041
    Valores fuera de los limites del Brazo: 650 - 1040
    Grados Brazo: 70
    b-50
    Grados AnteBrazo: -50
    c-31
    Grados Muneca: -31
    X: 650 Y: 1040
    Valores fuera de los limites del Brazo: 650 - 1039
    Grados Brazo: 70
    b-50
    Grados AnteBrazo: -50
    c-31
    Grados Muneca: -31
    X: 650 Y: 1039
    Valores fuera de los limites del Brazo: 650 - 1038
    Grados Brazo: 70
    b-50
    Grados AnteBrazo: -50
    c-31
    Grados Muneca: -31
    X: 650 Y: 1038
    Valores fuera de los limites del Brazo: 651 - 1037
    Grados Brazo: 70
    b-50
    Grados AnteBrazo: -50
    c-31
    Grados Muneca: -31
    X: 651 Y: 1037
    Valores fuera de los limites del Brazo: 651 - 1036
    Grados Brazo: 70
    b-50
    Grados AnteBrazo: -50
    c-31
    Grados Muneca: -31
    X: 651 Y: 1036
    Valores fuera de los limites del Brazo: 651 - 1035
    Grados Brazo: 70
    b-50
    Grados AnteBrazo: -50
    c-31
    Grados Muneca: -31
    X: 651 Y: 1035
    Valores fuera de los limites del Brazo: 651 - 1034
    Grados Brazo: 70
    b-50
    Grados AnteBrazo: -50
    c-31
    Grados Muneca: -31
    X: 651 Y: 1034
    Valores fuera de los limites del Brazo: 652 - 1033
    Grados Brazo: 70
    b-50
    Grados AnteBrazo: -50
    c-30
    Grados Muneca: -30
    X: 652 Y: 1033
    Valores fuera de los limites del Brazo: 652 - 1032
    Grados Brazo: 70
    b-51
    Grados AnteBrazo: -51
    c-30
    Grados Muneca: -30
    X: 652 Y: 1032
    Valores fuera de los limites del Brazo: 652 - 1031
    Grados Brazo: 70
    b-51
    Grados AnteBrazo: -51
    c-30
    Grados Muneca: -30
    X: 652 Y: 1031
    Valores fuera de los limites del Brazo: 652 - 1030
    Grados Brazo: 70
    b-51
    Grados AnteBrazo: -51
    c-30
    Grados Muneca: -30
    X: 652 Y: 1030
    Valores fuera de los limites del Brazo: 652 - 1029
    Grados Brazo: 70
    b-51
    Grados AnteBrazo: -51
    c-30
    Grados Muneca: -30
    X: 652 Y: 1029
    Valores fuera de los limites del Brazo: 653 - 1028
    Grados Brazo: 70
    b-51
    Grados AnteBrazo: -51
    c-30
    Grados Muneca: -30
    X: 653 Y: 1028
    Valores fuera de los limites del Brazo: 653 - 1027
    Grados Brazo: 70
    b-51
    Grados AnteBrazo: -51
    c-30
    Grados Muneca: -30
    X: 653 Y: 1027
    Valores fuera de los limites del Brazo: 653 - 1026
    Grados Brazo: 70
    b-51
    Grados AnteBrazo: -51
    c-30
    Grados Muneca: -30
    X: 653 Y: 1026
    Valores fuera de los limites del Brazo: 653 - 1025
    Grados Brazo: 70
    b-51
    Grados AnteBrazo: -51
    c-30
    Grados Muneca: -30
    X: 653 Y: 1025
    Valores fuera de los limites del Brazo: 654 - 1024
    Grados Brazo: 70
    b-51
    Grados AnteBrazo: -51
    c-30
    Grados Muneca: -30
    X: 654 Y: 1024
    Valores fuera de los limites del Brazo: 654 - 1023
    Grados Brazo: 70
    b-51
    Grados AnteBrazo: -51
    c-30
    Grados Muneca: -30
    X: 654 Y: 1023
    Valores fuera de los limites del Brazo: 654 - 1022
    Grados Brazo: 70
    b-51
    Grados AnteBrazo: -51
    c-30
    Grados Muneca: -30
    X: 654 Y: 1022
    Valores fuera de los limites del Brazo: 654 - 1021
    Grados Brazo: 70
    b-52
    Grados AnteBrazo: -52
    c-30
    Grados Muneca: -30
    X: 654 Y: 1021
    Valores fuera de los limites del Brazo: 654 - 1020
    Grados Brazo: 70
    b-52
    Grados AnteBrazo: -52
    c-30
    Grados Muneca: -30
    X: 654 Y: 1020
    Valores fuera de los limites del Brazo: 655 - 1019
    Grados Brazo: 70
    b-52
    Grados AnteBrazo: -52
    c-30
    Grados Muneca: -30
    X: 655 Y: 1019
    Valores fuera de los limites del Brazo: 655 - 1018
    Grados Brazo: 70
    b-52
    Grados AnteBrazo: -52
    c-30
    Grados Muneca: -30
    X: 655 Y: 1018
    Valores fuera de los limites del Brazo: 655 - 1017
    Grados Brazo: 70
    b-52
    Grados AnteBrazo: -52
    c-30
    Grados Muneca: -30
    X: 655 Y: 1017
    Valores fuera de los limites del Brazo: 655 - 1016
    Grados Brazo: 70
    b-52
    Grados AnteBrazo: -52
    c-30
    Grados Muneca: -30
    X: 655 Y: 1016
    Valores fuera de los limites del Brazo: 656 - 1015
    Grados Brazo: 70
    b-52
    Grados AnteBrazo: -52
    c-30
    Grados Muneca: -30
    X: 656 Y: 1015
    Valores fuera de los limites del Brazo: 656 - 1014
    Grados Brazo: 70
    b-52
    Grados AnteBrazo: -52
    c-30
    Grados Muneca: -30
    X: 656 Y: 1014
    Valores fuera de los limites del Brazo: 656 - 1013
    Grados Brazo: 70
    b-52
    Grados AnteBrazo: -52
    c-30
    Grados Muneca: -30
    X: 656 Y: 1013
    Valores fuera de los limites del Brazo: 656 - 1012
    Grados Brazo: 70
    b-52
    Grados AnteBrazo: -52
    c-30
    Grados Muneca: -30
    X: 656 Y: 1012
    Valores fuera de los limites del Brazo: 656 - 1011
    Grados Brazo: 70
    b-53
    Grados AnteBrazo: -53
    c-30
    Grados Muneca: -30
    X: 656 Y: 1011
    Valores fuera de los limites del Brazo: 657 - 1010
    Grados Brazo: 70
    b-53
    Grados AnteBrazo: -53
    c-30
    Grados Muneca: -30
    X: 657 Y: 1010
    Valores fuera de los limites del Brazo: 657 - 1009
    Grados Brazo: 70
    b-53
    Grados AnteBrazo: -53
    c-30
    Grados Muneca: -30
    X: 657 Y: 1009
    Valores fuera de los limites del Brazo: 657 - 1008
    Grados Brazo: 70
    b-53
    Grados AnteBrazo: -53
    c-30
    Grados Muneca: -30
    X: 657 Y: 1008
    Valores fuera de los limites del Brazo: 657 - 1007
    Grados Brazo: 70
    b-53
    Grados AnteBrazo: -53
    c-30
    Grados Muneca: -30
    X: 657 Y: 1007
    Valores fuera de los limites del Brazo: 658 - 1006
    Grados Brazo: 70
    b-53
    Grados AnteBrazo: -53
    c-29
    Grados Muneca: -29
    X: 658 Y: 1006
    Valores fuera de los limites del Brazo: 658 - 1005
    Grados Brazo: 70
    b-53
    Grados AnteBrazo: -53
    c-29
    Grados Muneca: -29
    X: 658 Y: 1005
    Valores fuera de los limites del Brazo: 658 - 1004
    Grados Brazo: 70
    b-53
    Grados AnteBrazo: -53
    c-29
    Grados Muneca: -29
    X: 658 Y: 1004
    Valores fuera de los limites del Brazo: 658 - 1003
    Grados Brazo: 70
    b-53
    Grados AnteBrazo: -53
    c-29
    Grados Muneca: -29
    X: 658 Y: 1003
    Valores fuera de los limites del Brazo: 658 - 1002
    Grados Brazo: 70
    b-53
    Grados AnteBrazo: -53
    c-29
    Grados Muneca: -29
    X: 658 Y: 1002
    Valores fuera de los limites del Brazo: 659 - 1001
    Grados Brazo: 70
    b-53
    Grados AnteBrazo: -53
    c-29
    Grados Muneca: -29
    X: 659 Y: 1001
    Valores fuera de los limites del Brazo: 659 - 1000
    Grados Brazo: 70
    b-53
    Grados AnteBrazo: -53
    c-29
    Grados Muneca: -29
    X: 659 Y: 1000
    Valores fuera de los limites del Brazo: 659 - 999
    Grados Brazo: 70
    b-54
    Grados AnteBrazo: -54
    c-29
    Grados Muneca: -29
    X: 659 Y: 999
    Valores fuera de los limites del Brazo: 659 - 998
    Grados Brazo: 70
    b-54
    Grados AnteBrazo: -54
    c-29
    Grados Muneca: -29
    X: 659 Y: 998
    Valores fuera de los limites del Brazo: 660 - 997
    Grados Brazo: 70
    b-54
    Grados AnteBrazo: -54
    c-29
    Grados Muneca: -29
    X: 660 Y: 997
    Valores fuera de los limites del Brazo: 660 - 996
    Grados Brazo: 70
    b-54
    Grados AnteBrazo: -54
    c-29
    Grados Muneca: -29
    X: 660 Y: 996
    Valores fuera de los limites del Brazo: 660 - 995
    Grados Brazo: 70
    b-54
    Grados AnteBrazo: -54
    c-29
    Grados Muneca: -29
    X: 660 Y: 995
    Valores fuera de los limites del Brazo: 660 - 994
    Grados Brazo: 70
    b-54
    Grados AnteBrazo: -54
    c-29
    Grados Muneca: -29
    X: 660 Y: 994
    Valores fuera de los limites del Brazo: 660 - 993
    Grados Brazo: 70
    b-54
    Grados AnteBrazo: -54
    c-29
    Grados Muneca: -29
    X: 660 Y: 993
    Valores fuera de los limites del Brazo: 661 - 992
    Grados Brazo: 70
    b-54
    Grados AnteBrazo: -54
    c-29
    Grados Muneca: -29
    X: 661 Y: 992
    Valores fuera de los limites del Brazo: 661 - 991
    Grados Brazo: 70
    b-54
    Grados AnteBrazo: -54
    c-29
    Grados Muneca: -29
    X: 661 Y: 991
    Valores fuera de los limites del Brazo: 661 - 990
    Grados Brazo: 70
    b-54
    Grados AnteBrazo: -54
    c-29
    Grados Muneca: -29
    X: 661 Y: 990
    Valores fuera de los limites del Brazo: 661 - 989
    Grados Brazo: 70
    b-55
    Grados AnteBrazo: -55
    c-29
    Grados Muneca: -29
    X: 661 Y: 989
    Valores fuera de los limites del Brazo: 662 - 988
    Grados Brazo: 70
    b-55
    Grados AnteBrazo: -55
    c-29
    Grados Muneca: -29
    X: 662 Y: 988
    Valores fuera de los limites del Brazo: 662 - 987
    Grados Brazo: 70
    b-55
    Grados AnteBrazo: -55
    c-29
    Grados Muneca: -29
    X: 662 Y: 987
    Valores fuera de los limites del Brazo: 662 - 986
    Grados Brazo: 70
    b-55
    Grados AnteBrazo: -55
    c-29
    Grados Muneca: -29
    X: 662 Y: 986
    Valores fuera de los limites del Brazo: 662 - 985
    Grados Brazo: 70
    b-55
    Grados AnteBrazo: -55
    c-29
    Grados Muneca: -29
    X: 662 Y: 985
    Valores fuera de los limites del Brazo: 662 - 984
    Grados Brazo: 70
    b-55
    Grados AnteBrazo: -55
    c-29
    Grados Muneca: -29
    X: 662 Y: 984
    Valores fuera de los limites del Brazo: 663 - 983
    Grados Brazo: 70
    b-55
    Grados AnteBrazo: -55
    c-28
    Grados Muneca: -28
    X: 663 Y: 983
    Valores fuera de los limites del Brazo: 663 - 982
    Grados Brazo: 70
    b-55
    Grados AnteBrazo: -55
    c-28
    Grados Muneca: -28
    X: 663 Y: 982
    Valores fuera de los limites del Brazo: 663 - 981
    Grados Brazo: 70
    b-55
    Grados AnteBrazo: -55
    c-28
    Grados Muneca: -28
    X: 663 Y: 981
    Valores fuera de los limites del Brazo: 663 - 980
    Grados Brazo: 70
    b-55
    Grados AnteBrazo: -55
    c-28
    Grados Muneca: -28
    X: 663 Y: 980
    Valores fuera de los limites del Brazo: 664 - 979
    Grados Brazo: 70
    b-55
    Grados AnteBrazo: -55
    c-28
    Grados Muneca: -28
    X: 664 Y: 979
    Valores fuera de los limites del Brazo: 664 - 978
    Grados Brazo: 70
    b-55
    Grados AnteBrazo: -55
    c-28
    Grados Muneca: -28
    X: 664 Y: 978
    Valores fuera de los limites del Brazo: 664 - 977
    Grados Brazo: 70
    b-56
    Grados AnteBrazo: -56
    c-28
    Grados Muneca: -28
    X: 664 Y: 977
    Valores fuera de los limites del Brazo: 664 - 976
    Grados Brazo: 70
    b-56
    Grados AnteBrazo: -56
    c-28
    Grados Muneca: -28
    X: 664 Y: 976
    Valores fuera de los limites del Brazo: 664 - 975
    Grados Brazo: 70
    b-56
    Grados AnteBrazo: -56
    c-28
    Grados Muneca: -28
    X: 664 Y: 975
    Valores fuera de los limites del Brazo: 665 - 974
    Grados Brazo: 70
    b-56
    Grados AnteBrazo: -56
    c-28
    Grados Muneca: -28
    X: 665 Y: 974
    Valores fuera de los limites del Brazo: 665 - 973
    Grados Brazo: 70
    b-56
    Grados AnteBrazo: -56
    c-28
    Grados Muneca: -28
    X: 665 Y: 973
    Valores fuera de los limites del Brazo: 665 - 972
    Grados Brazo: 70
    b-56
    Grados AnteBrazo: -56
    c-28
    Grados Muneca: -28
    X: 665 Y: 972
    Valores fuera de los limites del Brazo: 665 - 971
    Grados Brazo: 70
    b-56
    Grados AnteBrazo: -56
    c-28
    Grados Muneca: -28
    X: 665 Y: 971
    Valores fuera de los limites del Brazo: 666 - 970
    Grados Brazo: 70
    b-56
    Grados AnteBrazo: -56
    c-28
    Grados Muneca: -28
    X: 666 Y: 970
    Valores fuera de los limites del Brazo: 666 - 969
    Grados Brazo: 70
    b-56
    Grados AnteBrazo: -56
    c-28
    Grados Muneca: -28
    X: 666 Y: 969
    Valores fuera de los limites del Brazo: 666 - 968
    Grados Brazo: 70
    b-56
    Grados AnteBrazo: -56
    c-28
    Grados Muneca: -28
    X: 666 Y: 968
    Valores fuera de los limites del Brazo: 666 - 967
    Grados Brazo: 70
    b-57
    Grados AnteBrazo: -57
    c-28
    Grados Muneca: -28
    X: 666 Y: 967
    Valores fuera de los limites del Brazo: 666 - 966
    Grados Brazo: 70
    b-57
    Grados AnteBrazo: -57
    c-28
    Grados Muneca: -28
    X: 666 Y: 966
    Valores fuera de los limites del Brazo: 667 - 965
    Grados Brazo: 70
    b-57
    Grados AnteBrazo: -57
    c-28
    Grados Muneca: -28
    X: 667 Y: 965
    Valores fuera de los limites del Brazo: 667 - 964
    Grados Brazo: 70
    b-57
    Grados AnteBrazo: -57
    c-28
    Grados Muneca: -28
    X: 667 Y: 964
    Valores fuera de los limites del Brazo: 667 - 963
    Grados Brazo: 70
    b-57
    Grados AnteBrazo: -57
    c-28
    Grados Muneca: -28
    X: 667 Y: 963
    Valores fuera de los limites del Brazo: 667 - 962
    Grados Brazo: 70
    b-57
    Grados AnteBrazo: -57
    c-28
    Grados Muneca: -28
    X: 667 Y: 962
    Valores fuera de los limites del Brazo: 668 - 961
    Grados Brazo: 70
    b-57
    Grados AnteBrazo: -57
    c-28
    Grados Muneca: -28
    X: 668 Y: 961
    Valores fuera de los limites del Brazo: 668 - 960
    Grados Brazo: 70
    b-57
    Grados AnteBrazo: -57
    c-28
    Grados Muneca: -28
    X: 668 Y: 960
    Valores fuera de los limites del Brazo: 668 - 959
    Grados Brazo: 70
    b-57
    Grados AnteBrazo: -57
    c-28
    Grados Muneca: -28
    X: 668 Y: 959
    Valores fuera de los limites del Brazo: 668 - 958
    Grados Brazo: 70
    b-57
    Grados AnteBrazo: -57
    c-28
    Grados Muneca: -28
    X: 668 Y: 958
    Valores fuera de los limites del Brazo: 669 - 957
    Grados Brazo: 70
    b-57
    Grados AnteBrazo: -57
    c-27
    Grados Muneca: -27
    X: 669 Y: 957
    Valores fuera de los limites del Brazo: 669 - 956
    Grados Brazo: 70
    b-57
    Grados AnteBrazo: -57
    c-27
    Grados Muneca: -27
    X: 669 Y: 956
    Valores fuera de los limites del Brazo: 669 - 955
    Grados Brazo: 70
    b-58
    Grados AnteBrazo: -58
    c-27
    Grados Muneca: -27
    X: 669 Y: 955
    Valores fuera de los limites del Brazo: 669 - 954
    Grados Brazo: 70
    b-58
    Grados AnteBrazo: -58
    c-27
    Grados Muneca: -27
    X: 669 Y: 954
    Valores fuera de los limites del Brazo: 669 - 953
    Grados Brazo: 70
    b-58
    Grados AnteBrazo: -58
    c-27
    Grados Muneca: -27
    X: 669 Y: 953
    Valores fuera de los limites del Brazo: 670 - 952
    Grados Brazo: 70
    b-58
    Grados AnteBrazo: -58
    c-27
    Grados Muneca: -27
    X: 670 Y: 952
    Valores fuera de los limites del Brazo: 670 - 951
    Grados Brazo: 70
    b-58
    Grados AnteBrazo: -58
    c-27
    Grados Muneca: -27
    X: 670 Y: 951
    Valores fuera de los limites del Brazo: 670 - 950
    Grados Brazo: 70
    b-58
    Grados AnteBrazo: -58
    c-27
    Grados Muneca: -27
    X: 670 Y: 950
    Valores fuera de los limites del Brazo: 670 - 949
    Grados Brazo: 70
    b-58
    Grados AnteBrazo: -58
    c-27
    Grados Muneca: -27
    X: 670 Y: 949
    Valores fuera de los limites del Brazo: 671 - 948
    Grados Brazo: 70
    b-58
    Grados AnteBrazo: -58
    c-27
    Grados Muneca: -27
    X: 671 Y: 948
    Valores fuera de los limites del Brazo: 671 - 947
    Grados Brazo: 70
    b-58
    Grados AnteBrazo: -58
    c-27
    Grados Muneca: -27
    X: 671 Y: 947
    Valores fuera de los limites del Brazo: 671 - 946
    Grados Brazo: 70
    b-58
    Grados AnteBrazo: -58
    c-27
    Grados Muneca: -27
    X: 671 Y: 946
    Valores fuera de los limites del Brazo: 671 - 945
    Grados Brazo: 70
    b-58
    Grados AnteBrazo: -58
    c-27
    Grados Muneca: -27
    X: 671 Y: 945
    Valores fuera de los limites del Brazo: 671 - 944
    Grados Brazo: 70
    b-59
    Grados AnteBrazo: -59
    c-27
    Grados Muneca: -27
    X: 671 Y: 944
    Valores fuera de los limites del Brazo: 672 - 943
    Grados Brazo: 70
    b-59
    Grados AnteBrazo: -59
    c-27
    Grados Muneca: -27
    X: 672 Y: 943
    Valores fuera de los limites del Brazo: 672 - 942
    Grados Brazo: 70
    b-59
    Grados AnteBrazo: -59
    c-27
    Grados Muneca: -27
    X: 672 Y: 942
    Valores fuera de los limites del Brazo: 672 - 941
    Grados Brazo: 70
    b-59
    Grados AnteBrazo: -59
    c-27
    Grados Muneca: -27
    X: 672 Y: 941
    Valores fuera de los limites del Brazo: 672 - 940
    Grados Brazo: 70
    b-59
    Grados AnteBrazo: -59
    c-27
    Grados Muneca: -27
    X: 672 Y: 940
    Valores fuera de los limites del Brazo: 673 - 939
    Grados Brazo: 70
    b-59
    Grados AnteBrazo: -59
    c-27
    Grados Muneca: -27
    X: 673 Y: 939
    Valores fuera de los limites del Brazo: 673 - 938
    Grados Brazo: 70
    b-59
    Grados AnteBrazo: -59
    c-27
    Grados Muneca: -27
    X: 673 Y: 938
    Valores fuera de los limites del Brazo: 673 - 937
    Grados Brazo: 70
    b-59
    Grados AnteBrazo: -59
    c-27
    Grados Muneca: -27
    X: 673 Y: 937
    Valores fuera de los limites del Brazo: 673 - 936
    Grados Brazo: 70
    b-59
    Grados AnteBrazo: -59
    c-27
    Grados Muneca: -27
    X: 673 Y: 936
    Valores fuera de los limites del Brazo: 673 - 935
    Grados Brazo: 70
    b-59
    Grados AnteBrazo: -59
    c-27
    Grados Muneca: -27
    X: 673 Y: 935
    Valores fuera de los limites del Brazo: 674 - 934
    Grados Brazo: 70
    b-59
    Grados AnteBrazo: -59
    c-27
    Grados Muneca: -27
    X: 674 Y: 934
    Valores fuera de los limites del Brazo: 674 - 933
    Grados Brazo: 70
    b-60
    Grados AnteBrazo: -60
    c-27
    Grados Muneca: -27
    X: 674 Y: 933
    Valores fuera de los limites del Brazo: 674 - 932
    Grados Brazo: 70
    b-60
    Grados AnteBrazo: -60
    c-27
    Grados Muneca: -27
    X: 674 Y: 932
    Valores fuera de los limites del Brazo: 674 - 931
    Grados Brazo: 70
    b-60
    Grados AnteBrazo: -60
    c-27
    Grados Muneca: -27
    X: 674 Y: 931
    Valores fuera de los limites del Brazo: 675 - 930
    Grados Brazo: 70
    b-60
    Grados AnteBrazo: -60
    c-26
    Grados Muneca: -26
    X: 675 Y: 930
    Valores fuera de los limites del Brazo: 675 - 929
    Grados Brazo: 70
    b-60
    Grados AnteBrazo: -60
    c-26
    Grados Muneca: -26
    X: 675 Y: 929
    Valores fuera de los limites del Brazo: 675 - 928
    Grados Brazo: 70
    b-60
    Grados AnteBrazo: -60
    c-26
    Grados Muneca: -26
    X: 675 Y: 928
    Valores fuera de los limites del Brazo: 675 - 927
    Grados Brazo: 70
    b-60
    Grados AnteBrazo: -60
    c-26
    Grados Muneca: -26
    X: 675 Y: 927
    Valores fuera de los limites del Brazo: 675 - 926
    Grados Brazo: 70
    b-60
    Grados AnteBrazo: -60
    c-26
    Grados Muneca: -26
    X: 675 Y: 926
    Valores fuera de los limites del Brazo: 676 - 925
    Grados Brazo: 70
    b-60
    Grados AnteBrazo: -60
    c-26
    Grados Muneca: -26
    X: 676 Y: 925
    Valores fuera de los limites del Brazo: 676 - 924
    Grados Brazo: 70
    b-60
    Grados AnteBrazo: -60
    c-26
    Grados Muneca: -26
    X: 676 Y: 924
    Valores fuera de los limites del Brazo: 676 - 923
    Grados Brazo: 70
    b-60
    Grados AnteBrazo: -60
    c-26
    Grados Muneca: -26
    X: 676 Y: 923
    Valores fuera de los limites del Brazo: 676 - 922
    Grados Brazo: 70
    b-61
    Grados AnteBrazo: -61
    c-26
    Grados Muneca: -26
    X: 676 Y: 922
    Valores fuera de los limites del Brazo: 677 - 921
    Grados Brazo: 70
    b-61
    Grados AnteBrazo: -61
    c-26
    Grados Muneca: -26
    X: 677 Y: 921
    Valores fuera de los limites del Brazo: 677 - 920
    Grados Brazo: 70
    b-61
    Grados AnteBrazo: -61
    c-26
    Grados Muneca: -26
    X: 677 Y: 920
    Valores fuera de los limites del Brazo: 677 - 919
    Grados Brazo: 70
    b-61
    Grados AnteBrazo: -61
    c-26
    Grados Muneca: -26
    X: 677 Y: 919
    Valores fuera de los limites del Brazo: 677 - 918
    Grados Brazo: 70
    b-61
    Grados AnteBrazo: -61
    c-26
    Grados Muneca: -26
    X: 677 Y: 918
    Valores fuera de los limites del Brazo: 677 - 917
    Grados Brazo: 70
    b-61
    Grados AnteBrazo: -61
    c-26
    Grados Muneca: -26
    X: 677 Y: 917
    Valores fuera de los limites del Brazo: 678 - 916
    Grados Brazo: 70
    b-61
    Grados AnteBrazo: -61
    c-26
    Grados Muneca: -26
    X: 678 Y: 916
    Valores fuera de los limites del Brazo: 678 - 915
    Grados Brazo: 70
    b-61
    Grados AnteBrazo: -61
    c-26
    Grados Muneca: -26
    X: 678 Y: 915
    Valores fuera de los limites del Brazo: 678 - 914
    Grados Brazo: 70
    b-61
    Grados AnteBrazo: -61
    c-26
    Grados Muneca: -26
    X: 678 Y: 914
    Valores fuera de los limites del Brazo: 678 - 913
    Grados Brazo: 70
    b-61
    Grados AnteBrazo: -61
    c-26
    Grados Muneca: -26
    X: 678 Y: 913
    Valores fuera de los limites del Brazo: 679 - 912
    Grados Brazo: 70
    b-61
    Grados AnteBrazo: -61
    c-26
    Grados Muneca: -26
    X: 679 Y: 912
    Valores fuera de los limites del Brazo: 679 - 911
    Grados Brazo: 70
    b-62
    Grados AnteBrazo: -62
    c-26
    Grados Muneca: -26
    X: 679 Y: 911
    Valores fuera de los limites del Brazo: 679 - 910
    Grados Brazo: 70
    b-62
    Grados AnteBrazo: -62
    c-26
    Grados Muneca: -26
    X: 679 Y: 910
    Valores fuera de los limites del Brazo: 679 - 909
    Grados Brazo: 70
    b-62
    Grados AnteBrazo: -62
    c-26
    Grados Muneca: -26
    X: 679 Y: 909
    Valores fuera de los limites del Brazo: 679 - 908
    Grados Brazo: 70
    b-62
    Grados AnteBrazo: -62
    c-26
    Grados Muneca: -26
    X: 679 Y: 908
    Valores fuera de los limites del Brazo: 680 - 907
    Grados Brazo: 70
    b-62
    Grados AnteBrazo: -62
    c-26
    Grados Muneca: -26
    X: 680 Y: 907
    Valores fuera de los limites del Brazo: 680 - 906
    Grados Brazo: 70
    b-62
    Grados AnteBrazo: -62
    c-26
    Grados Muneca: -26
    X: 680 Y: 906
    Valores fuera de los limites del Brazo: 680 - 905
    Grados Brazo: 70
    b-62
    Grados AnteBrazo: -62
    c-26
    Grados Muneca: -26
    X: 680 Y: 905
    Valores fuera de los limites del Brazo: 680 - 904
    Grados Brazo: 70
    b-62
    Grados AnteBrazo: -62
    c-26
    Grados Muneca: -26
    X: 680 Y: 904
    Valores fuera de los limites del Brazo: 681 - 903
    Grados Brazo: 70
    b-62
    Grados AnteBrazo: -62
    c-25
    Grados Muneca: -25
    X: 681 Y: 903
    Valores fuera de los limites del Brazo: 681 - 902
    Grados Brazo: 70
    b-62
    Grados AnteBrazo: -62
    c-25
    Grados Muneca: -25
    X: 681 Y: 902
    Valores fuera de los limites del Brazo: 681 - 901
    Grados Brazo: 70
    b-62
    Grados AnteBrazo: -62
    c-25
    Grados Muneca: -25
    X: 681 Y: 901
    Valores fuera de los limites del Brazo: 681 - 900
    Grados Brazo: 70
    b-63
    Grados AnteBrazo: -63
    c-25
    Grados Muneca: -25
    X: 681 Y: 900
    Valores fuera de los limites del Brazo: 681 - 899
    Grados Brazo: 70
    b-63
    Grados AnteBrazo: -63
    c-25
    Grados Muneca: -25
    X: 681 Y: 899
    Valores fuera de los limites del Brazo: 682 - 898
    Grados Brazo: 70
    b-63
    Grados AnteBrazo: -63
    c-25
    Grados Muneca: -25
    X: 682 Y: 898
    Valores fuera de los limites del Brazo: 682 - 897
    Grados Brazo: 70
    b-63
    Grados AnteBrazo: -63
    c-25
    Grados Muneca: -25
    X: 682 Y: 897
    Valores fuera de los limites del Brazo: 682 - 896
    Grados Brazo: 70
    b-63
    Grados AnteBrazo: -63
    c-25
    Grados Muneca: -25
    X: 682 Y: 896
    Valores fuera de los limites del Brazo: 682 - 895
    Grados Brazo: 70
    b-63
    Grados AnteBrazo: -63
    c-25
    Grados Muneca: -25
    X: 682 Y: 895
    Valores fuera de los limites del Brazo: 683 - 894
    Grados Brazo: 70
    b-63
    Grados AnteBrazo: -63
    c-25
    Grados Muneca: -25
    X: 683 Y: 894
    Valores fuera de los limites del Brazo: 683 - 893
    Grados Brazo: 70
    b-63
    Grados AnteBrazo: -63
    c-25
    Grados Muneca: -25
    X: 683 Y: 893
    Valores fuera de los limites del Brazo: 683 - 892
    Grados Brazo: 70
    b-63
    Grados AnteBrazo: -63
    c-25
    Grados Muneca: -25
    X: 683 Y: 892
    Valores fuera de los limites del Brazo: 683 - 891
    Grados Brazo: 70
    b-63
    Grados AnteBrazo: -63
    c-25
    Grados Muneca: -25
    X: 683 Y: 891
    Valores fuera de los limites del Brazo: 683 - 890
    Grados Brazo: 70
    b-63
    Grados AnteBrazo: -63
    c-25
    Grados Muneca: -25
    X: 683 Y: 890
    Valores fuera de los limites del Brazo: 684 - 889
    Grados Brazo: 70
    b-63
    Grados AnteBrazo: -63
    c-25
    Grados Muneca: -25
    X: 684 Y: 889
    Valores fuera de los limites del Brazo: 684 - 888
    Grados Brazo: 70
    b-64
    Grados AnteBrazo: -64
    c-25
    Grados Muneca: -25
    X: 684 Y: 888
    Valores fuera de los limites del Brazo: 684 - 887
    Grados Brazo: 70
    b-64
    Grados AnteBrazo: -64
    c-25
    Grados Muneca: -25
    X: 684 Y: 887
    Valores fuera de los limites del Brazo: 684 - 886
    Grados Brazo: 70
    b-64
    Grados AnteBrazo: -64
    c-25
    Grados Muneca: -25
    X: 684 Y: 886
    Valores fuera de los limites del Brazo: 685 - 885
    Grados Brazo: 70
    b-64
    Grados AnteBrazo: -64
    c-25
    Grados Muneca: -25
    X: 685 Y: 885
    Valores fuera de los limites del Brazo: 685 - 884
    Grados Brazo: 70
    b-64
    Grados AnteBrazo: -64
    c-25
    Grados Muneca: -25
    X: 685 Y: 884
    Valores fuera de los limites del Brazo: 685 - 883
    Grados Brazo: 70
    b-64
    Grados AnteBrazo: -64
    c-25
    Grados Muneca: -25
    X: 685 Y: 883
    Valores fuera de los limites del Brazo: 685 - 882
    Grados Brazo: 70
    b-64
    Grados AnteBrazo: -64
    c-25
    Grados Muneca: -25
    X: 685 Y: 882
    Valores fuera de los limites del Brazo: 685 - 881
    Grados Brazo: 70
    b-64
    Grados AnteBrazo: -64
    c-25
    Grados Muneca: -25
    X: 685 Y: 881
    Valores fuera de los limites del Brazo: 686 - 880
    Grados Brazo: 70
    b-64
    Grados AnteBrazo: -64
    c-25
    Grados Muneca: -25
    X: 686 Y: 880
    Valores fuera de los limites del Brazo: 686 - 879
    Grados Brazo: 70
    b-64
    Grados AnteBrazo: -64
    c-25
    Grados Muneca: -25
    X: 686 Y: 879
    Valores fuera de los limites del Brazo: 686 - 878
    Grados Brazo: 70
    b-64
    Grados AnteBrazo: -64
    c-25
    Grados Muneca: -25
    X: 686 Y: 878
    Valores fuera de los limites del Brazo: 686 - 877
    Grados Brazo: 70
    b-65
    Grados AnteBrazo: -65
    c-25
    Grados Muneca: -25
    X: 686 Y: 877
    Valores fuera de los limites del Brazo: 687 - 876
    Grados Brazo: 70
    b-65
    Grados AnteBrazo: -65
    c-24
    Grados Muneca: -24
    X: 687 Y: 876
    Valores fuera de los limites del Brazo: 687 - 875
    Grados Brazo: 70
    b-65
    Grados AnteBrazo: -65
    c-24
    Grados Muneca: -24
    X: 687 Y: 875
    Valores fuera de los limites del Brazo: 687 - 874
    Grados Brazo: 70
    b-65
    Grados AnteBrazo: -65
    c-24
    Grados Muneca: -24
    X: 687 Y: 874
    Valores fuera de los limites del Brazo: 687 - 873
    Grados Brazo: 70
    b-65
    Grados AnteBrazo: -65
    c-24
    Grados Muneca: -24
    X: 687 Y: 873
    Valores fuera de los limites del Brazo: 687 - 872
    Grados Brazo: 70
    b-65
    Grados AnteBrazo: -65
    c-24
    Grados Muneca: -24
    X: 687 Y: 872
    Valores fuera de los limites del Brazo: 688 - 871
    Grados Brazo: 70
    b-65
    Grados AnteBrazo: -65
    c-24
    Grados Muneca: -24
    X: 688 Y: 871
    Valores fuera de los limites del Brazo: 688 - 870
    Grados Brazo: 70
    b-65
    Grados AnteBrazo: -65
    c-24
    Grados Muneca: -24
    X: 688 Y: 870
    Valores fuera de los limites del Brazo: 688 - 869
    Grados Brazo: 70
    b-65
    Grados AnteBrazo: -65
    c-24
    Grados Muneca: -24
    X: 688 Y: 869
    Valores fuera de los limites del Brazo: 688 - 868
    Grados Brazo: 70
    b-65
    Grados AnteBrazo: -65
    c-24
    Grados Muneca: -24
    X: 688 Y: 868
    Valores fuera de los limites del Brazo: 689 - 867
    Grados Brazo: 70
    b-65
    Grados AnteBrazo: -65
    c-24
    Grados Muneca: -24
    X: 689 Y: 867
    Valores fuera de los limites del Brazo: 689 - 866
    Grados Brazo: 70
    b-66
    Grados AnteBrazo: -66
    c-24
    Grados Muneca: -24
    X: 689 Y: 866
    Valores fuera de los limites del Brazo: 689 - 865
    Grados Brazo: 70
    b-66
    Grados AnteBrazo: -66
    c-24
    Grados Muneca: -24
    X: 689 Y: 865
    Valores fuera de los limites del Brazo: 689 - 864
    Grados Brazo: 70
    b-66
    Grados AnteBrazo: -66
    c-24
    Grados Muneca: -24
    X: 689 Y: 864
    Valores fuera de los limites del Brazo: 689 - 863
    Grados Brazo: 70
    b-66
    Grados AnteBrazo: -66
    c-24
    Grados Muneca: -24
    X: 689 Y: 863
    Valores fuera de los limites del Brazo: 690 - 862
    Grados Brazo: 70
    b-66
    Grados AnteBrazo: -66
    c-24
    Grados Muneca: -24
    X: 690 Y: 862
    Valores fuera de los limites del Brazo: 690 - 861
    Grados Brazo: 70
    b-66
    Grados AnteBrazo: -66
    c-24
    Grados Muneca: -24
    X: 690 Y: 861
    Valores fuera de los limites del Brazo: 690 - 860
    Grados Brazo: 70
    b-66
    Grados AnteBrazo: -66
    c-24
    Grados Muneca: -24
    X: 690 Y: 860
    Valores fuera de los limites del Brazo: 690 - 859
    Grados Brazo: 70
    b-66
    Grados AnteBrazo: -66
    c-24
    Grados Muneca: -24
    X: 690 Y: 859
    Valores fuera de los limites del Brazo: 691 - 858
    Grados Brazo: 70
    b-66
    Grados AnteBrazo: -66
    c-24
    Grados Muneca: -24
    X: 691 Y: 858
    Valores fuera de los limites del Brazo: 691 - 857
    Grados Brazo: 70
    b-66
    Grados AnteBrazo: -66
    c-24
    Grados Muneca: -24
    X: 691 Y: 857
    Valores fuera de los limites del Brazo: 691 - 856
    Grados Brazo: 70
    b-66
    Grados AnteBrazo: -66
    c-24
    Grados Muneca: -24
    X: 691 Y: 856
    Valores fuera de los limites del Brazo: 691 - 855
    Grados Brazo: 70
    b-67
    Grados AnteBrazo: -67
    c-24
    Grados Muneca: -24
    X: 691 Y: 855
    Valores fuera de los limites del Brazo: 691 - 854
    Grados Brazo: 70
    b-67
    Grados AnteBrazo: -67
    c-24
    Grados Muneca: -24
    X: 691 Y: 854
    Valores fuera de los limites del Brazo: 692 - 853
    Grados Brazo: 70
    b-67
    Grados AnteBrazo: -67
    c-24
    Grados Muneca: -24
    X: 692 Y: 853
    Valores fuera de los limites del Brazo: 692 - 852
    Grados Brazo: 70
    b-67
    Grados AnteBrazo: -67
    c-24
    Grados Muneca: -24
    X: 692 Y: 852
    Valores fuera de los limites del Brazo: 692 - 851
    Grados Brazo: 70
    b-67
    Grados AnteBrazo: -67
    c-24
    Grados Muneca: -24
    X: 692 Y: 851
    Valores fuera de los limites del Brazo: 692 - 850
    Grados Brazo: 70
    b-67
    Grados AnteBrazo: -67
    c-24
    Grados Muneca: -24
    X: 692 Y: 850
    Valores fuera de los limites del Brazo: 693 - 849
    Grados Brazo: 70
    b-67
    Grados AnteBrazo: -67
    c-23
    Grados Muneca: -23
    X: 693 Y: 849
    Valores fuera de los limites del Brazo: 693 - 848
    Grados Brazo: 70
    b-67
    Grados AnteBrazo: -67
    c-23
    Grados Muneca: -23
    X: 693 Y: 848
    Valores fuera de los limites del Brazo: 693 - 847
    Grados Brazo: 70
    b-67
    Grados AnteBrazo: -67
    c-23
    Grados Muneca: -23
    X: 693 Y: 847
    Valores fuera de los limites del Brazo: 693 - 846
    Grados Brazo: 70
    b-67
    Grados AnteBrazo: -67
    c-23
    Grados Muneca: -23
    X: 693 Y: 846
    Valores fuera de los limites del Brazo: 693 - 845
    Grados Brazo: 70
    b-67
    Grados AnteBrazo: -67
    c-23
    Grados Muneca: -23
    X: 693 Y: 845
    Valores fuera de los limites del Brazo: 694 - 844
    Grados Brazo: 70
    b-67
    Grados AnteBrazo: -67
    c-23
    Grados Muneca: -23
    X: 694 Y: 844
    Valores fuera de los limites del Brazo: 694 - 843
    Grados Brazo: 70
    b-68
    Grados AnteBrazo: -68
    c-23
    Grados Muneca: -23
    X: 694 Y: 843
    Valores fuera de los limites del Brazo: 694 - 842
    Grados Brazo: 70
    b-68
    Grados AnteBrazo: -68
    c-23
    Grados Muneca: -23
    X: 694 Y: 842
    Valores fuera de los limites del Brazo: 694 - 841
    Grados Brazo: 70
    b-68
    Grados AnteBrazo: -68
    c-23
    Grados Muneca: -23
    X: 694 Y: 841
    Valores fuera de los limites del Brazo: 695 - 840
    Grados Brazo: 70
    b-68
    Grados AnteBrazo: -68
    c-23
    Grados Muneca: -23
    X: 695 Y: 840
    Valores fuera de los limites del Brazo: 695 - 839
    Grados Brazo: 70
    b-68
    Grados AnteBrazo: -68
    c-23
    Grados Muneca: -23
    X: 695 Y: 839
    Valores fuera de los limites del Brazo: 695 - 838
    Grados Brazo: 70
    b-68
    Grados AnteBrazo: -68
    c-23
    Grados Muneca: -23
    X: 695 Y: 838
    Valores fuera de los limites del Brazo: 695 - 837
    Grados Brazo: 70
    b-68
    Grados AnteBrazo: -68
    c-23
    Grados Muneca: -23
    X: 695 Y: 837
    Valores fuera de los limites del Brazo: 695 - 836
    Grados Brazo: 70
    b-68
    Grados AnteBrazo: -68
    c-23
    Grados Muneca: -23
    X: 695 Y: 836
    Valores fuera de los limites del Brazo: 696 - 835
    Grados Brazo: 70
    b-68
    Grados AnteBrazo: -68
    c-23
    Grados Muneca: -23
    X: 696 Y: 835
    Valores fuera de los limites del Brazo: 696 - 834
    Grados Brazo: 70
    b-68
    Grados AnteBrazo: -68
    c-23
    Grados Muneca: -23
    X: 696 Y: 834
    Valores fuera de los limites del Brazo: 696 - 833
    Grados Brazo: 70
    b-68
    Grados AnteBrazo: -68
    c-23
    Grados Muneca: -23
    X: 696 Y: 833
    Valores fuera de los limites del Brazo: 696 - 832
    Grados Brazo: 70
    b-69
    Grados AnteBrazo: -69
    c-23
    Grados Muneca: -23
    X: 696 Y: 832
    Valores fuera de los limites del Brazo: 697 - 831
    Grados Brazo: 70
    b-69
    Grados AnteBrazo: -69
    c-23
    Grados Muneca: -23
    X: 697 Y: 831
    Valores fuera de los limites del Brazo: 697 - 830
    Grados Brazo: 70
    b-69
    Grados AnteBrazo: -69
    c-23
    Grados Muneca: -23
    X: 697 Y: 830
    Valores fuera de los limites del Brazo: 697 - 829
    Grados Brazo: 70
    b-69
    Grados AnteBrazo: -69
    c-23
    Grados Muneca: -23
    X: 697 Y: 829
    Valores fuera de los limites del Brazo: 697 - 828
    Grados Brazo: 70
    b-69
    Grados AnteBrazo: -69
    c-23
    Grados Muneca: -23
    X: 697 Y: 828
    Valores fuera de los limites del Brazo: 698 - 827
    Grados Brazo: 70
    b-69
    Grados AnteBrazo: -69
    c-23
    Grados Muneca: -23
    X: 698 Y: 827
    Valores fuera de los limites del Brazo: 698 - 826
    Grados Brazo: 70
    b-69
    Grados AnteBrazo: -69
    c-23
    Grados Muneca: -23
    X: 698 Y: 826
    Valores fuera de los limites del Brazo: 698 - 825
    Grados Brazo: 70
    b-69
    Grados AnteBrazo: -69
    c-23
    Grados Muneca: -23
    X: 698 Y: 825
    Valores fuera de los limites del Brazo: 698 - 824
    Grados Brazo: 70
    b-69
    Grados AnteBrazo: -69
    c-23
    Grados Muneca: -23
    X: 698 Y: 824
    Valores fuera de los limites del Brazo: 698 - 823
    Grados Brazo: 70
    b-69
    Grados AnteBrazo: -69
    c-23
    Grados Muneca: -23
    X: 698 Y: 823
    Valores fuera de los limites del Brazo: 699 - 822
    Grados Brazo: 70
    b-69
    Grados AnteBrazo: -69
    c-22
    Grados Muneca: -22
    X: 699 Y: 822
    Valores fuera de los limites del Brazo: 699 - 821
    Grados Brazo: 70
    b-70
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 699 Y: 821
    Valores fuera de los limites del Brazo: 699 - 820
    Grados Brazo: 70
    b-70
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 699 Y: 820
    Valores fuera de los limites del Brazo: 699 - 819
    Grados Brazo: 70
    b-70
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 699 Y: 819
    Valores fuera de los limites del Brazo: 700 - 818
    Grados Brazo: 70
    b-70
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 700 Y: 818
    Valores fuera de los limites del Brazo: 700 - 817
    Grados Brazo: 70
    b-70
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 700 Y: 817
    Valores fuera de los limites del Brazo: 700 - 816
    Grados Brazo: 70
    b-70
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 700 Y: 816
    Valores fuera de los limites del Brazo: 700 - 815
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 700 - 815
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 700 Y: 815
    Valores fuera de los limites del Brazo: 700 - 814
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 700 - 814
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 700 Y: 814
    Valores fuera de los limites del Brazo: 701 - 813
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 701 - 813
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 701 Y: 813
    Valores fuera de los limites del Brazo: 701 - 812
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 701 - 812
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 701 Y: 812
    Valores fuera de los limites del Brazo: 701 - 811
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 701 - 811
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 701 Y: 811
    Valores fuera de los limites del Brazo: 701 - 810
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 701 - 810
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 701 Y: 810
    Valores fuera de los limites del Brazo: 702 - 809
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 702 - 809
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 702 Y: 809
    Valores fuera de los limites del Brazo: 702 - 808
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 702 - 808
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 702 Y: 808
    Valores fuera de los limites del Brazo: 702 - 807
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 702 - 807
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 702 Y: 807
    Valores fuera de los limites del Brazo: 702 - 806
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 702 - 806
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 702 Y: 806
    Valores fuera de los limites del Brazo: 702 - 805
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 702 - 805
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 702 Y: 805
    Valores fuera de los limites del Brazo: 703 - 804
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 703 - 804
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 703 Y: 804
    Valores fuera de los limites del Brazo: 703 - 803
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 703 - 803
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 703 Y: 803
    Valores fuera de los limites del Brazo: 703 - 802
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 703 - 802
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 703 Y: 802
    Valores fuera de los limites del Brazo: 703 - 801
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 703 - 801
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 703 Y: 801
    Valores fuera de los limites del Brazo: 704 - 800
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 704 - 800
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 704 Y: 800
    Valores fuera de los limites del Brazo: 704 - 799
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 704 - 799
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 704 Y: 799
    Valores fuera de los limites del Brazo: 704 - 798
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 704 - 798
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 704 Y: 798
    Valores fuera de los limites del Brazo: 704 - 797
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 704 - 797
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 704 Y: 797
    Valores fuera de los limites del Brazo: 704 - 796
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 704 - 796
    Grados AnteBrazo: -70
    c-22
    Grados Muneca: -22
    X: 704 Y: 796
    Valores fuera de los limites del Brazo: 705 - 795
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 705 - 795
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 705 Y: 795
    Valores fuera de los limites del Brazo: 705 - 794
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 705 - 794
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 705 Y: 794
    Valores fuera de los limites del Brazo: 705 - 793
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 705 - 793
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 705 Y: 793
    Valores fuera de los limites del Brazo: 705 - 792
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 705 - 792
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 705 Y: 792
    Valores fuera de los limites del Brazo: 706 - 791
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 706 - 791
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 706 Y: 791
    Valores fuera de los limites del Brazo: 706 - 790
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 706 - 790
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 706 Y: 790
    Valores fuera de los limites del Brazo: 706 - 789
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 706 - 789
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 706 Y: 789
    Valores fuera de los limites del Brazo: 706 - 788
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 706 - 788
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 706 Y: 788
    Valores fuera de los limites del Brazo: 706 - 787
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 706 - 787
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 706 Y: 787
    Valores fuera de los limites del Brazo: 707 - 786
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 707 - 786
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 707 Y: 786
    Valores fuera de los limites del Brazo: 707 - 785
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 707 - 785
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 707 Y: 785
    Valores fuera de los limites del Brazo: 707 - 784
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 707 - 784
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 707 Y: 784
    Valores fuera de los limites del Brazo: 707 - 783
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 707 - 783
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 707 Y: 783
    Valores fuera de los limites del Brazo: 708 - 782
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 708 - 782
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 708 Y: 782
    Valores fuera de los limites del Brazo: 708 - 781
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 708 - 781
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 708 Y: 781
    Valores fuera de los limites del Brazo: 708 - 780
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 708 - 780
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 708 Y: 780
    Valores fuera de los limites del Brazo: 708 - 779
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 708 - 779
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 708 Y: 779
    Valores fuera de los limites del Brazo: 708 - 778
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 708 - 778
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 708 Y: 778
    Valores fuera de los limites del Brazo: 709 - 777
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 709 - 777
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 709 Y: 777
    Valores fuera de los limites del Brazo: 709 - 776
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 709 - 776
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 709 Y: 776
    Valores fuera de los limites del Brazo: 709 - 775
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 709 - 775
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 709 Y: 775
    Valores fuera de los limites del Brazo: 709 - 774
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 709 - 774
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 709 Y: 774
    Valores fuera de los limites del Brazo: 710 - 773
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 710 - 773
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 710 Y: 773
    Valores fuera de los limites del Brazo: 710 - 772
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 710 - 772
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 710 Y: 772
    Valores fuera de los limites del Brazo: 710 - 771
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 710 - 771
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 710 Y: 771
    Valores fuera de los limites del Brazo: 710 - 770
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 710 - 770
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 710 Y: 770
    Valores fuera de los limites del Brazo: 710 - 769
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 710 - 769
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 710 Y: 769
    Valores fuera de los limites del Brazo: 711 - 768
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 711 - 768
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 711 Y: 768
    Valores fuera de los limites del Brazo: 711 - 767
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 711 - 767
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 711 Y: 767
    Valores fuera de los limites del Brazo: 711 - 766
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 711 - 766
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 711 Y: 766
    Valores fuera de los limites del Brazo: 711 - 765
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 711 - 765
    Grados AnteBrazo: -70
    c-21
    Grados Muneca: -21
    X: 711 Y: 765
    Valores fuera de los limites del Brazo: 712 - 764
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 712 - 764
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 712 Y: 764
    Valores fuera de los limites del Brazo: 712 - 763
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 712 - 763
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 712 Y: 763
    Valores fuera de los limites del Brazo: 712 - 762
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 712 - 762
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 712 Y: 762
    Valores fuera de los limites del Brazo: 712 - 761
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 712 - 761
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 712 Y: 761
    Valores fuera de los limites del Brazo: 712 - 760
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 712 - 760
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 712 Y: 760
    Valores fuera de los limites del Brazo: 713 - 759
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 713 - 759
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 713 Y: 759
    Valores fuera de los limites del Brazo: 713 - 758
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 713 - 758
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 713 Y: 758
    Valores fuera de los limites del Brazo: 713 - 757
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 713 - 757
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 713 Y: 757
    Valores fuera de los limites del Brazo: 713 - 756
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 713 - 756
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 713 Y: 756
    Valores fuera de los limites del Brazo: 714 - 755
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 714 - 755
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 714 Y: 755
    Valores fuera de los limites del Brazo: 714 - 754
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 714 - 754
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 714 Y: 754
    Valores fuera de los limites del Brazo: 714 - 753
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 714 - 753
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 714 Y: 753
    Valores fuera de los limites del Brazo: 714 - 752
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 714 - 752
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 714 Y: 752
    Valores fuera de los limites del Brazo: 714 - 751
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 714 - 751
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 714 Y: 751
    Valores fuera de los limites del Brazo: 715 - 750
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 715 - 750
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 715 Y: 750
    Valores fuera de los limites del Brazo: 715 - 749
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 715 - 749
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 715 Y: 749
    Valores fuera de los limites del Brazo: 715 - 748
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 715 - 748
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 715 Y: 748
    Valores fuera de los limites del Brazo: 715 - 747
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 715 - 747
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 715 Y: 747
    Valores fuera de los limites del Brazo: 716 - 746
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 716 - 746
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 716 Y: 746
    Valores fuera de los limites del Brazo: 716 - 745
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 716 - 745
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 716 Y: 745
    Valores fuera de los limites del Brazo: 716 - 744
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 716 - 744
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 716 Y: 744
    Valores fuera de los limites del Brazo: 716 - 743
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 716 - 743
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 716 Y: 743
    Valores fuera de los limites del Brazo: 716 - 742
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 716 - 742
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 716 Y: 742
    Valores fuera de los limites del Brazo: 717 - 741
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 717 - 741
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 717 Y: 741
    Valores fuera de los limites del Brazo: 717 - 740
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 717 - 740
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 717 Y: 740
    Valores fuera de los limites del Brazo: 717 - 739
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 717 - 739
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 717 Y: 739
    Valores fuera de los limites del Brazo: 717 - 738
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 717 - 738
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 717 Y: 738
    Valores fuera de los limites del Brazo: 718 - 737
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 718 - 737
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 718 Y: 737
    Valores fuera de los limites del Brazo: 718 - 736
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 718 - 736
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 718 Y: 736
    Valores fuera de los limites del Brazo: 718 - 735
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 718 - 735
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 718 Y: 735
    Valores fuera de los limites del Brazo: 718 - 734
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 718 - 734
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 718 Y: 734
    Valores fuera de los limites del Brazo: 718 - 733
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 718 - 733
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 718 Y: 733
    Valores fuera de los limites del Brazo: 719 - 732
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 719 - 732
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 719 Y: 732
    Valores fuera de los limites del Brazo: 719 - 731
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 719 - 731
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 719 Y: 731
    Valores fuera de los limites del Brazo: 719 - 730
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 719 - 730
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 719 Y: 730
    Valores fuera de los limites del Brazo: 719 - 729
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 719 - 729
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 719 Y: 729
    Valores fuera de los limites del Brazo: 720 - 728
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 720 - 728
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 720 Y: 728
    Valores fuera de los limites del Brazo: 720 - 727
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 720 - 727
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 720 Y: 727
    Valores fuera de los limites del Brazo: 720 - 726
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 720 - 726
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 720 Y: 726
    Valores fuera de los limites del Brazo: 720 - 725
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 720 - 725
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 720 Y: 725
    Valores fuera de los limites del Brazo: 720 - 724
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 720 - 724
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 720 Y: 724
    Valores fuera de los limites del Brazo: 721 - 723
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 721 - 723
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 721 Y: 723
    Valores fuera de los limites del Brazo: 721 - 722
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 721 - 722
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 721 Y: 722
    Valores fuera de los limites del Brazo: 721 - 721
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 721 - 721
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 721 Y: 721
    Valores fuera de los limites del Brazo: 721 - 720
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 721 - 720
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 721 Y: 720
    Valores fuera de los limites del Brazo: 722 - 719
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 722 - 719
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 722 Y: 719
    Valores fuera de los limites del Brazo: 722 - 718
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 722 - 718
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 722 Y: 718
    Valores fuera de los limites del Brazo: 722 - 717
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 722 - 717
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 722 Y: 717
    Valores fuera de los limites del Brazo: 722 - 716
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 722 - 716
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 722 Y: 716
    Valores fuera de los limites del Brazo: 722 - 715
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 722 - 715
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 722 Y: 715
    Valores fuera de los limites del Brazo: 723 - 714
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 723 - 714
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 723 Y: 714
    Valores fuera de los limites del Brazo: 723 - 713
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 723 - 713
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 723 Y: 713
    Valores fuera de los limites del Brazo: 723 - 712
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 723 - 712
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 723 Y: 712
    Valores fuera de los limites del Brazo: 723 - 711
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 723 - 711
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 723 Y: 711
    Valores fuera de los limites del Brazo: 724 - 710
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 724 - 710
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 724 Y: 710
    Valores fuera de los limites del Brazo: 724 - 709
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 724 - 709
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 724 Y: 709
    Valores fuera de los limites del Brazo: 724 - 708
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 724 - 708
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 724 Y: 708
    Valores fuera de los limites del Brazo: 724 - 707
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 724 - 707
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 724 Y: 707
    Valores fuera de los limites del Brazo: 724 - 706
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 724 - 706
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 724 Y: 706
    Valores fuera de los limites del Brazo: 725 - 705
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 725 - 705
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 725 Y: 705
    Valores fuera de los limites del Brazo: 725 - 704
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 725 - 704
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 725 Y: 704
    Valores fuera de los limites del Brazo: 725 - 703
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 725 - 703
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 725 Y: 703
    Valores fuera de los limites del Brazo: 725 - 702
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 725 - 702
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 725 Y: 702
    Valores fuera de los limites del Brazo: 726 - 701
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 726 - 701
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 726 Y: 701
    Valores fuera de los limites del Brazo: 726 - 700
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 726 - 700
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 726 Y: 700
    Valores fuera de los limites del Brazo: 726 - 699
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 726 - 699
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 726 Y: 699
    Valores fuera de los limites del Brazo: 726 - 698
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 726 - 698
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 726 Y: 698
    Valores fuera de los limites del Brazo: 727 - 697
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 727 - 697
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 727 Y: 697
    Valores fuera de los limites del Brazo: 727 - 696
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 727 - 696
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 727 Y: 696
    Valores fuera de los limites del Brazo: 727 - 695
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 727 - 695
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 727 Y: 695
    Valores fuera de los limites del Brazo: 727 - 694
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 727 - 694
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 727 Y: 694
    Valores fuera de los limites del Brazo: 727 - 693
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 727 - 693
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 727 Y: 693
    Valores fuera de los limites del Brazo: 728 - 692
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 728 - 692
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 728 Y: 692
    Valores fuera de los limites del Brazo: 728 - 691
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 728 - 691
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 728 Y: 691
    Valores fuera de los limites del Brazo: 728 - 690
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 728 - 690
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 728 Y: 690
    Valores fuera de los limites del Brazo: 728 - 689
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 728 - 689
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 728 Y: 689
    Valores fuera de los limites del Brazo: 729 - 688
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 729 - 688
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 729 Y: 688
    Valores fuera de los limites del Brazo: 729 - 687
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 729 - 687
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 729 Y: 687
    Valores fuera de los limites del Brazo: 729 - 686
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 729 - 686
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 729 Y: 686
    Valores fuera de los limites del Brazo: 729 - 685
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 729 - 685
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 729 Y: 685
    Valores fuera de los limites del Brazo: 729 - 684
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 729 - 684
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 729 Y: 684
    Valores fuera de los limites del Brazo: 730 - 683
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 730 - 683
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 730 Y: 683
    Valores fuera de los limites del Brazo: 730 - 682
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 730 - 682
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 730 Y: 682
    Valores fuera de los limites del Brazo: 730 - 681
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 730 - 681
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 730 Y: 681
    Valores fuera de los limites del Brazo: 730 - 680
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 730 - 680
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 730 Y: 680
    Valores fuera de los limites del Brazo: 731 - 679
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 731 - 679
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 731 Y: 679
    Valores fuera de los limites del Brazo: 731 - 678
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 731 - 678
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 731 Y: 678
    Valores fuera de los limites del Brazo: 731 - 677
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 731 - 677
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 731 Y: 677
    Valores fuera de los limites del Brazo: 731 - 676
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 731 - 676
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 731 Y: 676
    Valores fuera de los limites del Brazo: 731 - 675
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 731 - 675
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 731 Y: 675
    Valores fuera de los limites del Brazo: 732 - 674
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 732 - 674
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 732 Y: 674
    Valores fuera de los limites del Brazo: 732 - 673
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 732 - 673
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 732 Y: 673
    Valores fuera de los limites del Brazo: 732 - 672
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 732 - 672
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 732 Y: 672
    Valores fuera de los limites del Brazo: 732 - 671
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 732 - 671
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 732 Y: 671
    Valores fuera de los limites del Brazo: 733 - 670
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 733 - 670
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 733 Y: 670
    Valores fuera de los limites del Brazo: 733 - 669
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 733 - 669
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 733 Y: 669
    Valores fuera de los limites del Brazo: 733 - 668
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 733 - 668
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 733 Y: 668
    Valores fuera de los limites del Brazo: 733 - 667
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 733 - 667
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 733 Y: 667
    Valores fuera de los limites del Brazo: 733 - 666
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 733 - 666
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 733 Y: 666
    Valores fuera de los limites del Brazo: 734 - 665
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 734 - 665
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 734 Y: 665
    Valores fuera de los limites del Brazo: 734 - 664
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 734 - 664
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 734 Y: 664
    Valores fuera de los limites del Brazo: 734 - 663
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 734 - 663
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 734 Y: 663
    Valores fuera de los limites del Brazo: 734 - 662
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 734 - 662
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 734 Y: 662
    Valores fuera de los limites del Brazo: 735 - 661
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 735 - 661
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 735 Y: 661
    Valores fuera de los limites del Brazo: 735 - 660
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 735 - 660
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 735 Y: 660
    Valores fuera de los limites del Brazo: 735 - 659
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 735 - 659
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 735 Y: 659
    Valores fuera de los limites del Brazo: 735 - 658
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 735 - 658
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 735 Y: 658
    Valores fuera de los limites del Brazo: 735 - 657
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 735 - 657
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 735 Y: 657
    Valores fuera de los limites del Brazo: 736 - 656
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 736 - 656
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 736 Y: 656
    Valores fuera de los limites del Brazo: 736 - 655
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 736 - 655
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 736 Y: 655
    Valores fuera de los limites del Brazo: 736 - 654
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 736 - 654
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 736 Y: 654
    Valores fuera de los limites del Brazo: 736 - 653
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 736 - 653
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 736 Y: 653
    Valores fuera de los limites del Brazo: 737 - 652
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 737 - 652
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 737 Y: 652
    Valores fuera de los limites del Brazo: 737 - 651
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 737 - 651
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 737 Y: 651
    Valores fuera de los limites del Brazo: 737 - 650
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 737 - 650
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 737 Y: 650
    Valores fuera de los limites del Brazo: 737 - 649
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 737 - 649
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 737 Y: 649
    Valores fuera de los limites del Brazo: 737 - 648
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 737 - 648
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 737 Y: 648
    Valores fuera de los limites del Brazo: 738 - 647
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 738 - 647
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 738 Y: 647
    Valores fuera de los limites del Brazo: 738 - 646
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 738 - 646
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 738 Y: 646
    Valores fuera de los limites del Brazo: 738 - 645
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 738 - 645
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 738 Y: 645
    Valores fuera de los limites del Brazo: 738 - 644
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 738 - 644
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 738 Y: 644
    Valores fuera de los limites del Brazo: 739 - 643
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 739 - 643
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 739 Y: 643
    Valores fuera de los limites del Brazo: 739 - 642
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 739 - 642
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 739 Y: 642
    Valores fuera de los limites del Brazo: 739 - 641
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 739 - 641
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 739 Y: 641
    Valores fuera de los limites del Brazo: 739 - 640
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 739 - 640
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 739 Y: 640
    Valores fuera de los limites del Brazo: 739 - 639
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 739 - 639
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 739 Y: 639
    Valores fuera de los limites del Brazo: 740 - 638
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 740 - 638
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 740 Y: 638
    Valores fuera de los limites del Brazo: 740 - 637
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 740 - 637
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 740 Y: 637
    Valores fuera de los limites del Brazo: 740 - 636
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 740 - 636
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 740 Y: 636
    Valores fuera de los limites del Brazo: 740 - 635
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 740 - 635
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 740 Y: 635
    Valores fuera de los limites del Brazo: 741 - 634
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 741 - 634
    Grados AnteBrazo: -70
    c-17
    Grados Muneca: -17
    X: 741 Y: 634
    Valores fuera de los limites del Brazo: 741 - 633
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 741 - 633
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 741 Y: 633
    Valores fuera de los limites del Brazo: 741 - 632
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 741 - 632
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 741 Y: 632
    Valores fuera de los limites del Brazo: 741 - 631
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 741 - 631
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 741 Y: 631
    Valores fuera de los limites del Brazo: 741 - 630
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 741 - 630
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 741 Y: 630
    Valores fuera de los limites del Brazo: 742 - 629
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 742 - 629
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 742 Y: 629
    Valores fuera de los limites del Brazo: 742 - 628
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 742 - 628
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 742 Y: 628
    Valores fuera de los limites del Brazo: 742 - 627
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 742 - 627
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 742 Y: 627
    Valores fuera de los limites del Brazo: 742 - 626
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 742 - 626
    Grados AnteBrazo: -70
    c-20
    Grados Muneca: -20
    X: 742 Y: 626
    Valores fuera de los limites del Brazo: 743 - 625
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 743 - 625
    Grados AnteBrazo: -70
    c-18
    Grados Muneca: -18
    X: 743 Y: 625
    Valores fuera de los limites del Brazo: 743 - 624
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 743 - 624
    Grados AnteBrazo: -70
    c-19
    Grados Muneca: -19
    X: 743 Y: 624
    1.- Triángulo imposible
    X: 743 Y: 623
    1.- Triángulo imposible
    X: 743 Y: 622
    1.- Triángulo imposible
    X: 743 Y: 621
    1.- Triángulo imposible
    X: 744 Y: 620
    1.- Triángulo imposible
    X: 744 Y: 619
    1.- Triángulo imposible
    X: 744 Y: 618
    1.- Triángulo imposible
    X: 744 Y: 617
    1.- Triángulo imposible
    X: 745 Y: 616
    1.- Triángulo imposible
    X: 745 Y: 615
    1.- Triángulo imposible
    X: 745 Y: 614
    1.- Triángulo imposible
    X: 745 Y: 613
    1.- Triángulo imposible
    X: 745 Y: 612
    1.- Triángulo imposible
    X: 746 Y: 611
    1.- Triángulo imposible
    X: 746 Y: 610
    1.- Triángulo imposible
    X: 746 Y: 609
    1.- Triángulo imposible
    X: 746 Y: 608
    1.- Triángulo imposible
    X: 747 Y: 607
    1.- Triángulo imposible
    X: 747 Y: 606
    1.- Triángulo imposible
    X: 747 Y: 605
    1.- Triángulo imposible
    X: 747 Y: 604
    1.- Triángulo imposible
    X: 747 Y: 603
    1.- Triángulo imposible
    X: 748 Y: 602
    1.- Triángulo imposible
    X: 748 Y: 601
    1.- Triángulo imposible
    X: 748 Y: 600
    1.- Triángulo imposible
    X: 748 Y: 599
    1.- Triángulo imposible
    X: 749 Y: 598
    1.- Triángulo imposible
    X: 749 Y: 597
    1.- Triángulo imposible
    X: 749 Y: 596
    1.- Triángulo imposible
    X: 749 Y: 595
    1.- Triángulo imposible
    X: 749 Y: 594
    1.- Triángulo imposible
    X: 750 Y: 593
    1.- Triángulo imposible
    X: 750 Y: 592
    1.- Triángulo imposible
    X: 750 Y: 591
    1.- Triángulo imposible
    X: 750 Y: 590
    1.- Triángulo imposible
    X: 751 Y: 589
    1.- Triángulo imposible
    X: 751 Y: 588
    1.- Triángulo imposible
    X: 751 Y: 587
    1.- Triángulo imposible
    X: 751 Y: 586
    1.- Triángulo imposible
    X: 751 Y: 585
    1.- Triángulo imposible
    X: 752 Y: 584
    1.- Triángulo imposible
    X: 752 Y: 583
    1.- Triángulo imposible
    X: 752 Y: 582
    1.- Triángulo imposible
    X: 752 Y: 581
    1.- Triángulo imposible
    X: 753 Y: 580
    1.- Triángulo imposible
    X: 753 Y: 579
    1.- Triángulo imposible
    X: 753 Y: 578
    1.- Triángulo imposible
    X: 753 Y: 577
    1.- Triángulo imposible
    X: 753 Y: 576
    1.- Triángulo imposible
    X: 754 Y: 575
    1.- Triángulo imposible
    X: 754 Y: 574
    1.- Triángulo imposible
    X: 754 Y: 573
    1.- Triángulo imposible
    X: 754 Y: 572
    1.- Triángulo imposible
    X: 755 Y: 571
    1.- Triángulo imposible
    X: 755 Y: 570
    1.- Triángulo imposible
    X: 755 Y: 569
    1.- Triángulo imposible
    X: 755 Y: 568
    1.- Triángulo imposible
    X: 756 Y: 567
    1.- Triángulo imposible
    X: 756 Y: 566
    1.- Triángulo imposible
    X: 756 Y: 565
    1.- Triángulo imposible
    X: 756 Y: 564
    1.- Triángulo imposible
    X: 756 Y: 563
    1.- Triángulo imposible
    X: 757 Y: 562
    1.- Triángulo imposible
    X: 757 Y: 561
    1.- Triángulo imposible
    X: 757 Y: 560
    1.- Triángulo imposible
    X: 757 Y: 559
    1.- Triángulo imposible
    X: 758 Y: 558
    1.- Triángulo imposible
    X: 758 Y: 557
    1.- Triángulo imposible
    X: 758 Y: 556
    1.- Triángulo imposible
    X: 758 Y: 555
    1.- Triángulo imposible
    X: 758 Y: 554
    1.- Triángulo imposible
    X: 759 Y: 553
    1.- Triángulo imposible
    X: 759 Y: 552
    1.- Triángulo imposible
    X: 759 Y: 551
    1.- Triángulo imposible
    X: 759 Y: 550
    1.- Triángulo imposible
    X: 760 Y: 549
    1.- Triángulo imposible
    X: 760 Y: 548
    1.- Triángulo imposible
    X: 760 Y: 547
    1.- Triángulo imposible
    X: 760 Y: 546
    1.- Triángulo imposible
    X: 760 Y: 545
    1.- Triángulo imposible
    X: 761 Y: 544
    1.- Triángulo imposible
    X: 761 Y: 543
    1.- Triángulo imposible
    X: 761 Y: 542
    1.- Triángulo imposible
    X: 761 Y: 541
    Valores fuera de los limites del Brazo: 762 - 540
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 762 - 540
    Grados AnteBrazo: -70
    c-4
    Grados Muneca: -4
    X: 762 Y: 540
    Valores fuera de los limites del Brazo: 762 - 539
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 762 - 539
    Grados AnteBrazo: -70
    c-4
    Grados Muneca: -4
    X: 762 Y: 539
    1.- Triángulo imposible
    X: 762 Y: 538
    1.- Triángulo imposible
    X: 762 Y: 537
    1.- Triángulo imposible
    X: 762 Y: 536
    Valores fuera de los limites del Brazo: 763 - 535
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 763 - 535
    Grados AnteBrazo: -70
    c-1
    Grados Muneca: -1
    X: 763 Y: 535
    Valores fuera de los limites del Brazo: 763 - 534
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 763 - 534
    Grados AnteBrazo: -70
    c-1
    Grados Muneca: -1
    X: 763 Y: 534
    Valores fuera de los limites del Brazo: 763 - 533
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 763 - 533
    Grados AnteBrazo: -70
    c-1
    Grados Muneca: -1
    X: 763 Y: 533
    Valores fuera de los limites del Brazo: 763 - 532
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 763 - 532
    Grados AnteBrazo: -70
    c-1
    Grados Muneca: -1
    X: 763 Y: 532
    Valores fuera de los limites del Brazo: 764 - 531
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 764 - 531
    Grados AnteBrazo: -70
    c1
    Grados Muneca: 1
    X: 764 Y: 531
    Valores fuera de los limites del Brazo: 764 - 530
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 764 - 530
    Grados AnteBrazo: -70
    c1
    Grados Muneca: 1
    X: 764 Y: 530
    Valores fuera de los limites del Brazo: 764 - 529
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 764 - 529
    Grados AnteBrazo: -70
    c2
    Grados Muneca: 2
    X: 764 Y: 529
    Valores fuera de los limites del Brazo: 764 - 528
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 764 - 528
    Grados AnteBrazo: -70
    c2
    Grados Muneca: 2
    X: 764 Y: 528
    Valores fuera de los limites del Brazo: 764 - 527
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 764 - 527
    Grados AnteBrazo: -70
    c2
    Grados Muneca: 2
    X: 764 Y: 527
    Valores fuera de los limites del Brazo: 765 - 526
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 765 - 526
    Grados AnteBrazo: -70
    c3
    Grados Muneca: 3
    X: 765 Y: 526
    Valores fuera de los limites del Brazo: 765 - 525
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 765 - 525
    Grados AnteBrazo: -70
    c3
    Grados Muneca: 3
    X: 765 Y: 525
    Valores fuera de los limites del Brazo: 765 - 524
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 765 - 524
    Grados AnteBrazo: -70
    c4
    Grados Muneca: 4
    X: 765 Y: 524
    Valores fuera de los limites del Brazo: 765 - 523
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 765 - 523
    Grados AnteBrazo: -70
    c4
    Grados Muneca: 4
    X: 765 Y: 523
    Valores fuera de los limites del Brazo: 766 - 522
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 766 - 522
    Grados AnteBrazo: -70
    c5
    Grados Muneca: 5
    X: 766 Y: 522
    Valores fuera de los limites del Brazo: 766 - 521
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 766 - 521
    Grados AnteBrazo: -70
    c5
    Grados Muneca: 5
    X: 766 Y: 521
    Valores fuera de los limites del Brazo: 766 - 520
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 766 - 520
    Grados AnteBrazo: -70
    c5
    Grados Muneca: 5
    X: 766 Y: 520
    Valores fuera de los limites del Brazo: 766 - 519
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 766 - 519
    Grados AnteBrazo: -70
    c5
    Grados Muneca: 5
    X: 766 Y: 519
    Valores fuera de los limites del Brazo: 766 - 518
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 766 - 518
    Grados AnteBrazo: -70
    c6
    Grados Muneca: 6
    X: 766 Y: 518
    Valores fuera de los limites del Brazo: 767 - 517
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 767 - 517
    Grados AnteBrazo: -70
    c7
    Grados Muneca: 7
    X: 767 Y: 517
    Valores fuera de los limites del Brazo: 767 - 516
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 767 - 516
    Grados AnteBrazo: -70
    c7
    Grados Muneca: 7
    X: 767 Y: 516
    Valores fuera de los limites del Brazo: 767 - 515
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 767 - 515
    Grados AnteBrazo: -70
    c7
    Grados Muneca: 7
    X: 767 Y: 515
    Valores fuera de los limites del Brazo: 767 - 514
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 767 - 514
    Grados AnteBrazo: -70
    c7
    Grados Muneca: 7
    X: 767 Y: 514
    Valores fuera de los limites del Brazo: 768 - 513
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 768 - 513
    Grados AnteBrazo: -70
    c8
    Grados Muneca: 8
    X: 768 Y: 513
    Valores fuera de los limites del Brazo: 768 - 512
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 768 - 512
    Grados AnteBrazo: -70
    c9
    Grados Muneca: 9
    X: 768 Y: 512
    Valores fuera de los limites del Brazo: 768 - 511
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 768 - 511
    Grados AnteBrazo: -70
    c9
    Grados Muneca: 9
    X: 768 Y: 511
    Valores fuera de los limites del Brazo: 768 - 510
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 768 - 510
    Grados AnteBrazo: -70
    c9
    Grados Muneca: 9
    X: 768 Y: 510
    Valores fuera de los limites del Brazo: 768 - 509
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 768 - 509
    Grados AnteBrazo: -70
    c9
    Grados Muneca: 9
    X: 768 Y: 509
    Valores fuera de los limites del Brazo: 769 - 508
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 769 - 508
    Grados AnteBrazo: -70
    c10
    Grados Muneca: 10
    X: 769 Y: 508
    Valores fuera de los limites del Brazo: 769 - 507
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 769 - 507
    Grados AnteBrazo: -70
    c10
    Grados Muneca: 10
    X: 769 Y: 507
    Valores fuera de los limites del Brazo: 769 - 506
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 769 - 506
    Grados AnteBrazo: -70
    c10
    Grados Muneca: 10
    X: 769 Y: 506
    Valores fuera de los limites del Brazo: 769 - 505
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 769 - 505
    Grados AnteBrazo: -70
    c11
    Grados Muneca: 11
    X: 769 Y: 505
    Valores fuera de los limites del Brazo: 770 - 504
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 770 - 504
    Grados AnteBrazo: -70
    c12
    Grados Muneca: 12
    X: 770 Y: 504
    Valores fuera de los limites del Brazo: 770 - 503
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 770 - 503
    Grados AnteBrazo: -70
    c12
    Grados Muneca: 12
    X: 770 Y: 503
    Valores fuera de los limites del Brazo: 770 - 502
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 770 - 502
    Grados AnteBrazo: -70
    c12
    Grados Muneca: 12
    X: 770 Y: 502
    Valores fuera de los limites del Brazo: 770 - 501
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 770 - 501
    Grados AnteBrazo: -70
    c12
    Grados Muneca: 12
    X: 770 Y: 501
    Valores fuera de los limites del Brazo: 770 - 500
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 770 - 500
    Grados AnteBrazo: -70
    c12
    Grados Muneca: 12
    X: 770 Y: 500
    Valores fuera de los limites del Brazo: 771 - 499
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 771 - 499
    Grados AnteBrazo: -70
    c13
    Grados Muneca: 13
    X: 771 Y: 499
    Valores fuera de los limites del Brazo: 771 - 498
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 771 - 498
    Grados AnteBrazo: -70
    c13
    Grados Muneca: 13
    X: 771 Y: 498
    Valores fuera de los limites del Brazo: 771 - 497
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 771 - 497
    Grados AnteBrazo: -70
    c14
    Grados Muneca: 14
    X: 771 Y: 497
    Valores fuera de los limites del Brazo: 771 - 496
    Grados Brazo: 70
    Valores fuera de los limites del AnteBrazo: 771 - 496
    Grados AnteBrazo: -70
    c14
    Grados Muneca: 14
    X: 771 Y: 496
    a69
    Grados Brazo: 69
    Valores fuera de los limites del AnteBrazo: 772 - 495
    Grados AnteBrazo: -70
    c15
    Grados Muneca: 15
    X: 772 Y: 495
    a69
    Grados Brazo: 69
    Valores fuera de los limites del AnteBrazo: 772 - 494
    Grados AnteBrazo: -70
    c15
    Grados Muneca: 15
    X: 772 Y: 494
    a68
    Grados Brazo: 68
    Valores fuera de los limites del AnteBrazo: 772 - 493
    Grados AnteBrazo: -70
    c15
    Grados Muneca: 15
    X: 772 Y: 493
    a68
    Grados Brazo: 68
    Valores fuera de los limites del AnteBrazo: 772 - 492
    Grados AnteBrazo: -70
    c15
    Grados Muneca: 15
    X: 772 Y: 492
    a68
    Grados Brazo: 68
    Valores fuera de los limites del AnteBrazo: 772 - 491
    Grados AnteBrazo: -70
    c16
    Grados Muneca: 16
    X: 772 Y: 491
    a67
    Grados Brazo: 67
    Valores fuera de los limites del AnteBrazo: 773 - 490
    Grados AnteBrazo: -70
    c16
    Grados Muneca: 16
    X: 773 Y: 490
    a67
    Grados Brazo: 67
    Valores fuera de los limites del AnteBrazo: 773 - 489
    Grados AnteBrazo: -70
    c16
    Grados Muneca: 16
    X: 773 Y: 489
    a66
    Grados Brazo: 66
    Valores fuera de los limites del AnteBrazo: 773 - 488
    Grados AnteBrazo: -70
    c17
    Grados Muneca: 17
    X: 773 Y: 488
    a66
    Grados Brazo: 66
    Valores fuera de los limites del AnteBrazo: 773 - 487
    Grados AnteBrazo: -70
    c17
    Grados Muneca: 17
    X: 773 Y: 487
    a65
    Grados Brazo: 65
    Valores fuera de los limites del AnteBrazo: 774 - 486
    Grados AnteBrazo: -70
    c18
    Grados Muneca: 18
    X: 774 Y: 486
    a65
    Grados Brazo: 65
    Valores fuera de los limites del AnteBrazo: 774 - 485
    Grados AnteBrazo: -70
    c18
    Grados Muneca: 18
    X: 774 Y: 485
    a65
    Grados Brazo: 65
    Valores fuera de los limites del AnteBrazo: 774 - 484
    Grados AnteBrazo: -70
    c18
    Grados Muneca: 18
    X: 774 Y: 484
    a64
    Grados Brazo: 64
    Valores fuera de los limites del AnteBrazo: 774 - 483
    Grados AnteBrazo: -70
    c18
    Grados Muneca: 18
    X: 774 Y: 483
    a64
    Grados Brazo: 64
    Valores fuera de los limites del AnteBrazo: 774 - 482
    Grados AnteBrazo: -70
    c19
    Grados Muneca: 19
    X: 774 Y: 482
    a63
    Grados Brazo: 63
    Valores fuera de los limites del AnteBrazo: 775 - 481
    Grados AnteBrazo: -70
    c19
    Grados Muneca: 19
    X: 775 Y: 481
    a63
    Grados Brazo: 63
    Valores fuera de los limites del AnteBrazo: 775 - 480
    Grados AnteBrazo: -70
    c19
    Grados Muneca: 19
    X: 775 Y: 480
    a62
    Grados Brazo: 62
    Valores fuera de los limites del AnteBrazo: 775 - 479
    Grados AnteBrazo: -70
    c20
    Grados Muneca: 20
    X: 775 Y: 479
    a62
    Grados Brazo: 62
    Valores fuera de los limites del AnteBrazo: 775 - 478
    Grados AnteBrazo: -70
    c20
    Grados Muneca: 20
    X: 775 Y: 478
    a61
    Grados Brazo: 61
    Valores fuera de los limites del AnteBrazo: 776 - 477
    Grados AnteBrazo: -70
    c21
    Grados Muneca: 21
    X: 776 Y: 477
    a61
    Grados Brazo: 61
    Valores fuera de los limites del AnteBrazo: 776 - 476
    Grados AnteBrazo: -70
    c21
    Grados Muneca: 21
    X: 776 Y: 476
    a61
    Grados Brazo: 61
    Valores fuera de los limites del AnteBrazo: 776 - 475
    Grados AnteBrazo: -70
    c21
    Grados Muneca: 21
    X: 776 Y: 475
    a60
    Grados Brazo: 60
    Valores fuera de los limites del AnteBrazo: 776 - 474
    Grados AnteBrazo: -70
    c21
    Grados Muneca: 21
    X: 776 Y: 474
    a60
    Grados Brazo: 60
    Valores fuera de los limites del AnteBrazo: 776 - 473
    Grados AnteBrazo: -70
    c21
    Grados Muneca: 21
    X: 776 Y: 473
    a59
    Grados Brazo: 59
    Valores fuera de los limites del AnteBrazo: 777 - 472
    Grados AnteBrazo: -70
    c22
    Grados Muneca: 22
    X: 777 Y: 472
    a59
    Grados Brazo: 59
    Valores fuera de los limites del AnteBrazo: 777 - 471
    Grados AnteBrazo: -70
    c22
    Grados Muneca: 22
    X: 777 Y: 471
    a59
    Grados Brazo: 59
    Valores fuera de los limites del AnteBrazo: 777 - 470
    Grados AnteBrazo: -70
    c23
    Grados Muneca: 23
    X: 777 Y: 470
    a59
    Grados Brazo: 59
    Valores fuera de los limites del AnteBrazo: 777 - 469
    Grados AnteBrazo: -70
    c23
    Grados Muneca: 23
    X: 777 Y: 469
    a58
    Grados Brazo: 58
    Valores fuera de los limites del AnteBrazo: 778 - 468
    Grados AnteBrazo: -70
    c23
    Grados Muneca: 23
    X: 778 Y: 468
    a57
    Grados Brazo: 57
    Valores fuera de los limites del AnteBrazo: 778 - 467
    Grados AnteBrazo: -70
    c24
    Grados Muneca: 24
    X: 778 Y: 467
    a57
    Grados Brazo: 57
    Valores fuera de los limites del AnteBrazo: 778 - 466
    Grados AnteBrazo: -70
    c24
    Grados Muneca: 24
    X: 778 Y: 466
    a57
    Grados Brazo: 57
    Valores fuera de los limites del AnteBrazo: 778 - 465
    Grados AnteBrazo: -70
    c24
    Grados Muneca: 24
    X: 778 Y: 465
    a57
    Grados Brazo: 57
    Valores fuera de los limites del AnteBrazo: 778 - 464
    Grados AnteBrazo: -70
    c24
    Grados Muneca: 24
    X: 778 Y: 464
    a56
    Grados Brazo: 56
    Valores fuera de los limites del AnteBrazo: 779 - 463
    Grados AnteBrazo: -70
    c25
    Grados Muneca: 25
    X: 779 Y: 463
    a55
    Grados Brazo: 55
    Valores fuera de los limites del AnteBrazo: 779 - 462
    Grados AnteBrazo: -70
    c25
    Grados Muneca: 25
    X: 779 Y: 462
    a55
    Grados Brazo: 55
    Valores fuera de los limites del AnteBrazo: 779 - 461
    Grados AnteBrazo: -70
    c25
    Grados Muneca: 25
    X: 779 Y: 461
    a55
    Grados Brazo: 55
    Valores fuera de los limites del AnteBrazo: 779 - 460
    Grados AnteBrazo: -70
    c26
    Grados Muneca: 26
    X: 779 Y: 460
    a54
    Grados Brazo: 54
    Valores fuera de los limites del AnteBrazo: 780 - 459
    Grados AnteBrazo: -70
    c26
    Grados Muneca: 26
    X: 780 Y: 459
    a54
    Grados Brazo: 54
    Valores fuera de los limites del AnteBrazo: 780 - 458
    Grados AnteBrazo: -70
    c26
    Grados Muneca: 26
    X: 780 Y: 458
    a54
    Grados Brazo: 54
    Valores fuera de los limites del AnteBrazo: 780 - 457
    Grados AnteBrazo: -70
    c27
    Grados Muneca: 27
    X: 780 Y: 457
    a53
    Grados Brazo: 53
    Valores fuera de los limites del AnteBrazo: 780 - 456
    Grados AnteBrazo: -70
    c27
    Grados Muneca: 27
    X: 780 Y: 456
    a53
    Grados Brazo: 53
    Valores fuera de los limites del AnteBrazo: 780 - 455
    Grados AnteBrazo: -70
    c27
    Grados Muneca: 27
    X: 780 Y: 455
    a52
    Grados Brazo: 52
    Valores fuera de los limites del AnteBrazo: 781 - 454
    Grados AnteBrazo: -70
    c28
    Grados Muneca: 28
    X: 781 Y: 454
    a52
    Grados Brazo: 52
    Valores fuera de los limites del AnteBrazo: 781 - 453
    Grados AnteBrazo: -70
    c28
    Grados Muneca: 28
    X: 781 Y: 453
    a52
    Grados Brazo: 52
    Valores fuera de los limites del AnteBrazo: 781 - 452
    Grados AnteBrazo: -70
    c28
    Grados Muneca: 28
    X: 781 Y: 452
    a51
    Grados Brazo: 51
    Valores fuera de los limites del AnteBrazo: 781 - 451
    Grados AnteBrazo: -70
    c28
    Grados Muneca: 28
    X: 781 Y: 451
    a51
    Grados Brazo: 51
    Valores fuera de los limites del AnteBrazo: 782 - 450
    Grados AnteBrazo: -70
    c29
    Grados Muneca: 29
    X: 782 Y: 450
    a50
    Grados Brazo: 50
    Valores fuera de los limites del AnteBrazo: 782 - 449
    Grados AnteBrazo: -70
    c29
    Grados Muneca: 29
    X: 782 Y: 449
    a50
    Grados Brazo: 50
    Valores fuera de los limites del AnteBrazo: 782 - 448
    Grados AnteBrazo: -70
    c29
    Grados Muneca: 29
    X: 782 Y: 448
    a50
    Grados Brazo: 50
    Valores fuera de los limites del AnteBrazo: 782 - 447
    Grados AnteBrazo: -70
    c29
    Grados Muneca: 29
    X: 782 Y: 447
    a49
    Grados Brazo: 49
    Valores fuera de los limites del AnteBrazo: 783 - 446
    Grados AnteBrazo: -70
    c30
    Grados Muneca: 30
    X: 783 Y: 446
    a49
    Grados Brazo: 49
    Valores fuera de los limites del AnteBrazo: 783 - 445
    Grados AnteBrazo: -70
    c30
    Grados Muneca: 30
    X: 783 Y: 445
    a48
    Grados Brazo: 48
    Valores fuera de los limites del AnteBrazo: 783 - 444
    Grados AnteBrazo: -70
    c30
    Grados Muneca: 30
    X: 783 Y: 444
    a48
    Grados Brazo: 48
    Valores fuera de los limites del AnteBrazo: 783 - 443
    Grados AnteBrazo: -70
    c31
    Grados Muneca: 31
    X: 783 Y: 443
    a48
    Grados Brazo: 48
    Valores fuera de los limites del AnteBrazo: 783 - 442
    Grados AnteBrazo: -70
    c31
    Grados Muneca: 31
    X: 783 Y: 442
    a47
    Grados Brazo: 47
    Valores fuera de los limites del AnteBrazo: 784 - 441
    Grados AnteBrazo: -70
    c31
    Grados Muneca: 31
    X: 784 Y: 441
    a47
    Grados Brazo: 47
    Valores fuera de los limites del AnteBrazo: 784 - 440
    Grados AnteBrazo: -70
    c32
    Grados Muneca: 32
    X: 784 Y: 440
    a47
    Grados Brazo: 47
    Valores fuera de los limites del AnteBrazo: 784 - 439
    Grados AnteBrazo: -70
    c32
    Grados Muneca: 32
    X: 784 Y: 439
    a46
    Grados Brazo: 46
    Valores fuera de los limites del AnteBrazo: 784 - 438
    Grados AnteBrazo: -70
    c32
    Grados Muneca: 32
    X: 784 Y: 438
    a46
    Grados Brazo: 46
    Valores fuera de los limites del AnteBrazo: 785 - 437
    Grados AnteBrazo: -70
    c33
    Grados Muneca: 33
    X: 785 Y: 437
    a45
    Grados Brazo: 45
    Valores fuera de los limites del AnteBrazo: 785 - 436
    Grados AnteBrazo: -70
    c33
    Grados Muneca: 33
    X: 785 Y: 436
    a45
    Grados Brazo: 45
    Valores fuera de los limites del AnteBrazo: 785 - 435
    Grados AnteBrazo: -70
    c33
    Grados Muneca: 33
    X: 785 Y: 435
    a45
    Grados Brazo: 45
    Valores fuera de los limites del AnteBrazo: 785 - 434
    Grados AnteBrazo: -70
    c33
    Grados Muneca: 33
    X: 785 Y: 434
    a45
    Grados Brazo: 45
    Valores fuera de los limites del AnteBrazo: 785 - 433
    Grados AnteBrazo: -70
    c33
    Grados Muneca: 33
    X: 785 Y: 433
    a44
    Grados Brazo: 44
    Valores fuera de los limites del AnteBrazo: 786 - 432
    Grados AnteBrazo: -70
    c34
    Grados Muneca: 34
    X: 786 Y: 432
    a44
    Grados Brazo: 44
    Valores fuera de los limites del AnteBrazo: 786 - 431
    Grados AnteBrazo: -70
    c34
    Grados Muneca: 34
    X: 786 Y: 431
    a43
    Grados Brazo: 43
    Valores fuera de los limites del AnteBrazo: 786 - 430
    Grados AnteBrazo: -70
    c34
    Grados Muneca: 34
    X: 786 Y: 430
    a43
    Grados Brazo: 43
    Valores fuera de los limites del AnteBrazo: 786 - 429
    Grados AnteBrazo: -70
    c35
    Grados Muneca: 35
    X: 786 Y: 429
    a42
    Grados Brazo: 42
    Valores fuera de los limites del AnteBrazo: 787 - 428
    Grados AnteBrazo: -70
    c35
    Grados Muneca: 35
    X: 787 Y: 428
    a42
    Grados Brazo: 42
    Valores fuera de los limites del AnteBrazo: 787 - 427
    Grados AnteBrazo: -70
    c35
    Grados Muneca: 35
    X: 787 Y: 427
    a42
    Grados Brazo: 42
    Valores fuera de los limites del AnteBrazo: 787 - 426
    Grados AnteBrazo: -70
    c35
    Grados Muneca: 35
    X: 787 Y: 426
    a42
    Grados Brazo: 42
    Valores fuera de los limites del AnteBrazo: 787 - 425
    Grados AnteBrazo: -70
    c36
    Grados Muneca: 36
    X: 787 Y: 425
    a41
    Grados Brazo: 41
    Valores fuera de los limites del AnteBrazo: 787 - 424
    Grados AnteBrazo: -70
    c36
    Grados Muneca: 36
    X: 787 Y: 424
    a41
    Grados Brazo: 41
    Valores fuera de los limites del AnteBrazo: 788 - 423
    Grados AnteBrazo: -70
    c36
    Grados Muneca: 36
    X: 788 Y: 423
    a40
    Grados Brazo: 40
    Valores fuera de los limites del AnteBrazo: 788 - 422
    Grados AnteBrazo: -70
    c37
    Grados Muneca: 37
    X: 788 Y: 422
    a40
    Grados Brazo: 40
    Valores fuera de los limites del AnteBrazo: 788 - 421
    Grados AnteBrazo: -70
    c37
    Grados Muneca: 37
    X: 788 Y: 421
    a40
    Grados Brazo: 40
    Valores fuera de los limites del AnteBrazo: 788 - 420
    Grados AnteBrazo: -70
    c37
    Grados Muneca: 37
    X: 788 Y: 420
    a39
    Grados Brazo: 39
    Valores fuera de los limites del AnteBrazo: 789 - 419
    Grados AnteBrazo: -70
    c37
    Grados Muneca: 37
    X: 789 Y: 419
    a39
    Grados Brazo: 39
    Valores fuera de los limites del AnteBrazo: 789 - 418
    Grados AnteBrazo: -70
    c38
    Grados Muneca: 38
    X: 789 Y: 418
    a39
    Grados Brazo: 39
    Valores fuera de los limites del AnteBrazo: 789 - 417
    Grados AnteBrazo: -70
    c38
    Grados Muneca: 38
    X: 789 Y: 417
    a38
    Grados Brazo: 38
    Valores fuera de los limites del AnteBrazo: 789 - 416
    Grados AnteBrazo: -70
    c38
    Grados Muneca: 38
    X: 789 Y: 416
    a38
    Grados Brazo: 38
    Valores fuera de los limites del AnteBrazo: 789 - 415
    Grados AnteBrazo: -70
    c38
    Grados Muneca: 38
    X: 789 Y: 415
    a37
    Grados Brazo: 37
    Valores fuera de los limites del AnteBrazo: 790 - 414
    Grados AnteBrazo: -70
    c39
    Grados Muneca: 39
    X: 790 Y: 414
    a37
    Grados Brazo: 37
    Valores fuera de los limites del AnteBrazo: 790 - 413
    Grados AnteBrazo: -70
    c39
    Grados Muneca: 39
    X: 790 Y: 413
    a37
    Grados Brazo: 37
    Valores fuera de los limites del AnteBrazo: 790 - 412
    Grados AnteBrazo: -70
    c39
    Grados Muneca: 39
    X: 790 Y: 412
    a37
    Grados Brazo: 37
    Valores fuera de los limites del AnteBrazo: 790 - 411
    Grados AnteBrazo: -70
    c39
    Grados Muneca: 39
    X: 790 Y: 411
    a36
    Grados Brazo: 36
    Valores fuera de los limites del AnteBrazo: 791 - 410
    Grados AnteBrazo: -70
    c40
    Grados Muneca: 40
    X: 791 Y: 410
    a36
    Grados Brazo: 36
    Valores fuera de los limites del AnteBrazo: 791 - 409
    Grados AnteBrazo: -70
    c40
    Grados Muneca: 40
    X: 791 Y: 409
    a35
    Grados Brazo: 35
    Valores fuera de los limites del AnteBrazo: 791 - 408
    Grados AnteBrazo: -70
    c40
    Grados Muneca: 40
    X: 791 Y: 408
    a35
    Grados Brazo: 35
    Valores fuera de los limites del AnteBrazo: 791 - 407
    Grados AnteBrazo: -70
    c40
    Grados Muneca: 40
    X: 791 Y: 407
    a35
    Grados Brazo: 35
    Valores fuera de los limites del AnteBrazo: 791 - 406
    Grados AnteBrazo: -70
    c41
    Grados Muneca: 41
    X: 791 Y: 406
    a34
    Grados Brazo: 34
    Valores fuera de los limites del AnteBrazo: 792 - 405
    Grados AnteBrazo: -70
    c41
    Grados Muneca: 41
    X: 792 Y: 405
    a34
    Grados Brazo: 34
    Valores fuera de los limites del AnteBrazo: 792 - 404
    Grados AnteBrazo: -70
    c41
    Grados Muneca: 41
    X: 792 Y: 404
    a34
    Grados Brazo: 34
    Valores fuera de los limites del AnteBrazo: 792 - 403
    Grados AnteBrazo: -70
    c41
    Grados Muneca: 41
    X: 792 Y: 403
    a33
    Grados Brazo: 33
    Valores fuera de los limites del AnteBrazo: 792 - 402
    Grados AnteBrazo: -70
    c42
    Grados Muneca: 42
    X: 792 Y: 402
    a33
    Grados Brazo: 33
    Valores fuera de los limites del AnteBrazo: 793 - 401
    Grados AnteBrazo: -70
    c42
    Grados Muneca: 42
    X: 793 Y: 401
    a33
    Grados Brazo: 33
    Valores fuera de los limites del AnteBrazo: 793 - 400
    Grados AnteBrazo: -70
    c42
    Grados Muneca: 42
    X: 793 Y: 400
    a32
    Grados Brazo: 32
    Valores fuera de los limites del AnteBrazo: 793 - 399
    Grados AnteBrazo: -70
    c42
    Grados Muneca: 42
    X: 793 Y: 399
    a32
    Grados Brazo: 32
    Valores fuera de los limites del AnteBrazo: 793 - 398
    Grados AnteBrazo: -70
    c43
    Grados Muneca: 43
    X: 793 Y: 398
    a32
    Grados Brazo: 32
    Valores fuera de los limites del AnteBrazo: 793 - 397
    Grados AnteBrazo: -70
    c43
    Grados Muneca: 43
    X: 793 Y: 397
    a31
    Grados Brazo: 31
    Valores fuera de los limites del AnteBrazo: 794 - 396
    Grados AnteBrazo: -70
    c43
    Grados Muneca: 43
    X: 794 Y: 396
    a31
    Grados Brazo: 31
    Valores fuera de los limites del AnteBrazo: 794 - 395
    Grados AnteBrazo: -70
    c43
    Grados Muneca: 43
    X: 794 Y: 395
    a31
    Grados Brazo: 31
    Valores fuera de los limites del AnteBrazo: 794 - 394
    Grados AnteBrazo: -70
    c44
    Grados Muneca: 44
    X: 794 Y: 394
    a30
    Grados Brazo: 30
    Valores fuera de los limites del AnteBrazo: 794 - 393
    Grados AnteBrazo: -70
    c44
    Grados Muneca: 44
    X: 794 Y: 393
    a30
    Grados Brazo: 30
    Valores fuera de los limites del AnteBrazo: 795 - 392
    Grados AnteBrazo: -70
    c44
    Grados Muneca: 44
    X: 795 Y: 392
    a30
    Grados Brazo: 30
    Valores fuera de los limites del AnteBrazo: 795 - 391
    Grados AnteBrazo: -70
    c44
    Grados Muneca: 44
    X: 795 Y: 391
    a29
    Grados Brazo: 29
    Valores fuera de los limites del AnteBrazo: 795 - 390
    Grados AnteBrazo: -70
    c45
    Grados Muneca: 45
    X: 795 Y: 390
    a29
    Grados Brazo: 29
    Valores fuera de los limites del AnteBrazo: 795 - 389
    Grados AnteBrazo: -70
    c45
    Grados Muneca: 45
    X: 795 Y: 389
    a29
    Grados Brazo: 29
    Valores fuera de los limites del AnteBrazo: 795 - 388
    Grados AnteBrazo: -70
    c45
    Grados Muneca: 45
    X: 795 Y: 388
    a28
    Grados Brazo: 28
    Valores fuera de los limites del AnteBrazo: 796 - 387
    Grados AnteBrazo: -70
    c45
    Grados Muneca: 45
    X: 796 Y: 387
    a28
    Grados Brazo: 28
    Valores fuera de los limites del AnteBrazo: 796 - 386
    Grados AnteBrazo: -70
    c46
    Grados Muneca: 46
    X: 796 Y: 386
    a28
    Grados Brazo: 28
    Valores fuera de los limites del AnteBrazo: 796 - 385
    Grados AnteBrazo: -70
    c46
    Grados Muneca: 46
    X: 796 Y: 385
    a28
    Grados Brazo: 28
    Valores fuera de los limites del AnteBrazo: 796 - 384
    Grados AnteBrazo: -70
    c46
    Grados Muneca: 46
    X: 796 Y: 384
    a27
    Grados Brazo: 27
    Valores fuera de los limites del AnteBrazo: 797 - 383
    Grados AnteBrazo: -70
    c46
    Grados Muneca: 46
    X: 797 Y: 383
    a27
    Grados Brazo: 27
    Valores fuera de los limites del AnteBrazo: 797 - 382
    Grados AnteBrazo: -70
    c47
    Grados Muneca: 47
    X: 797 Y: 382
    a26
    Grados Brazo: 26
    Valores fuera de los limites del AnteBrazo: 797 - 381
    Grados AnteBrazo: -70
    c47
    Grados Muneca: 47
    X: 797 Y: 381
    a26
    Grados Brazo: 26
    Valores fuera de los limites del AnteBrazo: 797 - 380
    Grados AnteBrazo: -70
    c47
    Grados Muneca: 47
    X: 797 Y: 380
    a26
    Grados Brazo: 26
    Valores fuera de los limites del AnteBrazo: 797 - 379
    Grados AnteBrazo: -70
    c47
    Grados Muneca: 47
    X: 797 Y: 379
    a25
    Grados Brazo: 25
    Valores fuera de los limites del AnteBrazo: 798 - 378
    Grados AnteBrazo: -70
    c47
    Grados Muneca: 47
    X: 798 Y: 378
    a25
    Grados Brazo: 25
    Valores fuera de los limites del AnteBrazo: 798 - 377
    Grados AnteBrazo: -70
    c48
    Grados Muneca: 48
    X: 798 Y: 377
    a25
    Grados Brazo: 25
    Valores fuera de los limites del AnteBrazo: 798 - 376
    Grados AnteBrazo: -70
    c48
    Grados Muneca: 48
    X: 798 Y: 376
    a25
    Grados Brazo: 25
    Valores fuera de los limites del AnteBrazo: 798 - 375
    Grados AnteBrazo: -70
    c48
    Grados Muneca: 48
    X: 798 Y: 375
    a24
    Grados Brazo: 24
    Valores fuera de los limites del AnteBrazo: 799 - 374
    Grados AnteBrazo: -70
    c48
    Grados Muneca: 48
    X: 799 Y: 374
    a24
    Grados Brazo: 24
    Valores fuera de los limites del AnteBrazo: 799 - 373
    Grados AnteBrazo: -70
    c49
    Grados Muneca: 49
    X: 799 Y: 373
    a24
    Grados Brazo: 24
    Valores fuera de los limites del AnteBrazo: 799 - 372
    Grados AnteBrazo: -70
    c49
    Grados Muneca: 49
    X: 799 Y: 372
    a23
    Grados Brazo: 23
    Valores fuera de los limites del AnteBrazo: 799 - 371
    Grados AnteBrazo: -70
    c49
    Grados Muneca: 49
    X: 799 Y: 371
    a23
    Grados Brazo: 23
    Valores fuera de los limites del AnteBrazo: 799 - 370
    Grados AnteBrazo: -70
    c49
    Grados Muneca: 49
    X: 799 Y: 370
    a23
    Grados Brazo: 23
    Valores fuera de los limites del AnteBrazo: 800 - 369
    Grados AnteBrazo: -70
    c49
    Grados Muneca: 49
    X: 800 Y: 369
    a22
    Grados Brazo: 22
    Valores fuera de los limites del AnteBrazo: 800 - 368
    Grados AnteBrazo: -70
    c50
    Grados Muneca: 50
    X: 800 Y: 368
    a22
    Grados Brazo: 22
    Valores fuera de los limites del AnteBrazo: 800 - 367
    Grados AnteBrazo: -70
    c50
    Grados Muneca: 50
    X: 800 Y: 367
    a22
    Grados Brazo: 22
    Valores fuera de los limites del AnteBrazo: 800 - 366
    Grados AnteBrazo: -70
    c50
    Grados Muneca: 50
    X: 800 Y: 366
    a21
    Grados Brazo: 21
    Valores fuera de los limites del AnteBrazo: 801 - 365
    Grados AnteBrazo: -70
    c50
    Grados Muneca: 50
    X: 801 Y: 365
    a21
    Grados Brazo: 21
    Valores fuera de los limites del AnteBrazo: 801 - 364
    Grados AnteBrazo: -70
    c51
    Grados Muneca: 51
    X: 801 Y: 364
    a21
    Grados Brazo: 21
    Valores fuera de los limites del AnteBrazo: 801 - 363
    Grados AnteBrazo: -70
    c51
    Grados Muneca: 51
    X: 801 Y: 363
    a21
    Grados Brazo: 21
    Valores fuera de los limites del AnteBrazo: 801 - 362
    Grados AnteBrazo: -70
    c51
    Grados Muneca: 51
    X: 801 Y: 362
    a20
    Grados Brazo: 20
    Valores fuera de los limites del AnteBrazo: 801 - 361
    Grados AnteBrazo: -70
    c51
    Grados Muneca: 51
    X: 801 Y: 361
    a20
    Grados Brazo: 20
    Valores fuera de los limites del AnteBrazo: 802 - 360
    Grados AnteBrazo: -70
    c51
    Grados Muneca: 51
    X: 802 Y: 360
    a20
    Grados Brazo: 20
    Valores fuera de los limites del AnteBrazo: 802 - 359
    Grados AnteBrazo: -70
    c52
    Grados Muneca: 52
    X: 802 Y: 359
    a19
    Grados Brazo: 19
    Valores fuera de los limites del AnteBrazo: 802 - 358
    Grados AnteBrazo: -70
    c52
    Grados Muneca: 52
    X: 802 Y: 358
    a19
    Grados Brazo: 19
    Valores fuera de los limites del AnteBrazo: 802 - 357
    Grados AnteBrazo: -70
    c52
    Grados Muneca: 52
    X: 802 Y: 357
    a19
    Grados Brazo: 19
    Valores fuera de los limites del AnteBrazo: 803 - 356
    Grados AnteBrazo: -70
    c52
    Grados Muneca: 52
    X: 803 Y: 356
    a18
    Grados Brazo: 18
    Valores fuera de los limites del AnteBrazo: 803 - 355
    Grados AnteBrazo: -70
    c52
    Grados Muneca: 52
    X: 803 Y: 355
    a18
    Grados Brazo: 18
    Valores fuera de los limites del AnteBrazo: 803 - 354
    Grados AnteBrazo: -70
    c53
    Grados Muneca: 53
    X: 803 Y: 354
    a18
    Grados Brazo: 18
    Valores fuera de los limites del AnteBrazo: 803 - 353
    Grados AnteBrazo: -70
    c53
    Grados Muneca: 53
    X: 803 Y: 353
    a18
    Grados Brazo: 18
    Valores fuera de los limites del AnteBrazo: 803 - 352
    Grados AnteBrazo: -70
    c53
    Grados Muneca: 53
    X: 803 Y: 352
    a17
    Grados Brazo: 17
    Valores fuera de los limites del AnteBrazo: 804 - 351
    Grados AnteBrazo: -70
    c53
    Grados Muneca: 53
    X: 804 Y: 351
    a17
    Grados Brazo: 17
    Valores fuera de los limites del AnteBrazo: 804 - 350
    Grados AnteBrazo: -70
    c53
    Grados Muneca: 53
    X: 804 Y: 350
    a17
    Grados Brazo: 17
    Valores fuera de los limites del AnteBrazo: 804 - 349
    Grados AnteBrazo: -70
    c54
    Grados Muneca: 54
    X: 804 Y: 349
    a16
    Grados Brazo: 16
    Valores fuera de los limites del AnteBrazo: 804 - 348
    Grados AnteBrazo: -70
    c54
    Grados Muneca: 54
    X: 804 Y: 348
    a16
    Grados Brazo: 16
    Valores fuera de los limites del AnteBrazo: 805 - 347
    Grados AnteBrazo: -70
    c54
    Grados Muneca: 54
    X: 805 Y: 347
    a16
    Grados Brazo: 16
    Valores fuera de los limites del AnteBrazo: 805 - 346
    Grados AnteBrazo: -70
    c54
    Grados Muneca: 54
    X: 805 Y: 346
    a16
    Grados Brazo: 16
    Valores fuera de los limites del AnteBrazo: 805 - 345
    Grados AnteBrazo: -70
    c54
    Grados Muneca: 54
    X: 805 Y: 345
    a15
    Grados Brazo: 15
    b-70
    Grados AnteBrazo: -70
    c55
    Grados Muneca: 55
    X: 805 Y: 344
    a15
    Grados Brazo: 15
    b-70
    Grados AnteBrazo: -70
    c55
    Grados Muneca: 55
    X: 805 Y: 343
    a15
    Grados Brazo: 15
    b-70
    Grados AnteBrazo: -70
    c55
    Grados Muneca: 55
    X: 806 Y: 342
    a14
    Grados Brazo: 14
    b-70
    Grados AnteBrazo: -70
    c55
    Grados Muneca: 55
    X: 806 Y: 341
    a14
    Grados Brazo: 14
    b-70
    Grados AnteBrazo: -70
    c55
    Grados Muneca: 55
    X: 806 Y: 340
    a14
    Grados Brazo: 14
    b-70
    Grados AnteBrazo: -70
    c56
    Grados Muneca: 56
    X: 806 Y: 339
    a13
    Grados Brazo: 13
    b-69
    Grados AnteBrazo: -69
    c56
    Grados Muneca: 56
    X: 807 Y: 338
    a13
    Grados Brazo: 13
    b-69
    Grados AnteBrazo: -69
    c56
    Grados Muneca: 56
    X: 807 Y: 337
    a13
    Grados Brazo: 13
    b-69
    Grados AnteBrazo: -69
    c56
    Grados Muneca: 56
    X: 807 Y: 336
    a13
    Grados Brazo: 13
    b-69
    Grados AnteBrazo: -69
    c56
    Grados Muneca: 56
    X: 807 Y: 335
    a12
    Grados Brazo: 12
    b-69
    Grados AnteBrazo: -69
    c57
    Grados Muneca: 57
    X: 807 Y: 334
    a12
    Grados Brazo: 12
    b-69
    Grados AnteBrazo: -69
    c57
    Grados Muneca: 57
    X: 808 Y: 333
    a12
    Grados Brazo: 12
    b-69
    Grados AnteBrazo: -69
    c57
    Grados Muneca: 57
    X: 808 Y: 332
    a12
    Grados Brazo: 12
    b-69
    Grados AnteBrazo: -69
    c57
    Grados Muneca: 57
    X: 808 Y: 331
    a11
    Grados Brazo: 11
    b-69
    Grados AnteBrazo: -69
    c57
    Grados Muneca: 57
    X: 808 Y: 330
    a11
    Grados Brazo: 11
    b-69
    Grados AnteBrazo: -69
    c58
    Grados Muneca: 58
    X: 809 Y: 329
    a11
    Grados Brazo: 11
    b-68
    Grados AnteBrazo: -68
    c58
    Grados Muneca: 58
    X: 809 Y: 328
    a10
    Grados Brazo: 10
    b-68
    Grados AnteBrazo: -68
    c58
    Grados Muneca: 58
    X: 809 Y: 327
    a10
    Grados Brazo: 10
    b-68
    Grados AnteBrazo: -68
    c58
    Grados Muneca: 58
    X: 809 Y: 326
    a10
    Grados Brazo: 10
    b-68
    Grados AnteBrazo: -68
    c58
    Grados Muneca: 58
    X: 809 Y: 325
    a10
    Grados Brazo: 10
    b-68
    Grados AnteBrazo: -68
    c59
    Grados Muneca: 59
    X: 810 Y: 324
    a9
    Grados Brazo: 9
    b-68
    Grados AnteBrazo: -68
    c59
    Grados Muneca: 59
    X: 810 Y: 323
    a9
    Grados Brazo: 9
    b-68
    Grados AnteBrazo: -68
    c59
    Grados Muneca: 59
    X: 810 Y: 322
    a9
    Grados Brazo: 9
    b-68
    Grados AnteBrazo: -68
    c59
    Grados Muneca: 59
    X: 810 Y: 321
    a8
    Grados Brazo: 8
    b-68
    Grados AnteBrazo: -68
    c59
    Grados Muneca: 59
    X: 811 Y: 320
    a8
    Grados Brazo: 8
    b-68
    Grados AnteBrazo: -68
    c59
    Grados Muneca: 59
    X: 811 Y: 319
    a8
    Grados Brazo: 8
    b-68
    Grados AnteBrazo: -68
    c60
    Grados Muneca: 60
    X: 811 Y: 318
    a8
    Grados Brazo: 8
    b-68
    Grados AnteBrazo: -68
    c60
    Grados Muneca: 60
    X: 811 Y: 317
    a7
    Grados Brazo: 7
    b-67
    Grados AnteBrazo: -67
    c60
    Grados Muneca: 60
    X: 812 Y: 316
    a7
    Grados Brazo: 7
    b-67
    Grados AnteBrazo: -67
    c60
    Grados Muneca: 60
    X: 812 Y: 315
    a7
    Grados Brazo: 7
    b-67
    Grados AnteBrazo: -67
    c60
    Grados Muneca: 60
    X: 812 Y: 314
    a7
    Grados Brazo: 7
    b-67
    Grados AnteBrazo: -67
    c61
    Grados Muneca: 61
    X: 812 Y: 313
    a6
    Grados Brazo: 6
    b-67
    Grados AnteBrazo: -67
    c61
    Grados Muneca: 61
    X: 812 Y: 312
    a6
    Grados Brazo: 6
    b-67
    Grados AnteBrazo: -67
    c61
    Grados Muneca: 61
    X: 813 Y: 311
    a6
    Grados Brazo: 6
    b-67
    Grados AnteBrazo: -67
    c61
    Grados Muneca: 61
    X: 813 Y: 310
    a6
    Grados Brazo: 6
    b-67
    Grados AnteBrazo: -67
    c61
    Grados Muneca: 61
    X: 813 Y: 309
    a5
    Grados Brazo: 5
    b-67
    Grados AnteBrazo: -67
    c61
    Grados Muneca: 61
    X: 813 Y: 308
    a5
    Grados Brazo: 5
    b-67
    Grados AnteBrazo: -67
    c62
    Grados Muneca: 62
    X: 814 Y: 307
    a5
    Grados Brazo: 5
    b-67
    Grados AnteBrazo: -67
    c62
    Grados Muneca: 62
    X: 814 Y: 306
    a5
    Grados Brazo: 5
    b-66
    Grados AnteBrazo: -66
    c62
    Grados Muneca: 62
    X: 814 Y: 305
    a4
    Grados Brazo: 4
    b-66
    Grados AnteBrazo: -66
    c62
    Grados Muneca: 62
    X: 814 Y: 304
    a4
    Grados Brazo: 4
    b-66
    Grados AnteBrazo: -66
    c62
    Grados Muneca: 62
    X: 814 Y: 303
    a4
    Grados Brazo: 4
    b-66
    Grados AnteBrazo: -66
    c62
    Grados Muneca: 62
    X: 815 Y: 302
    a4
    Grados Brazo: 4
    b-66
    Grados AnteBrazo: -66
    c63
    Grados Muneca: 63
    X: 815 Y: 301
    a3
    Grados Brazo: 3
    b-66
    Grados AnteBrazo: -66
    c63
    Grados Muneca: 63
    X: 815 Y: 300
    a3
    Grados Brazo: 3
    b-66
    Grados AnteBrazo: -66
    c63
    Grados Muneca: 63
    X: 815 Y: 299
    a3
    Grados Brazo: 3
    b-66
    Grados AnteBrazo: -66
    c63
    Grados Muneca: 63
    X: 816 Y: 298
    a2
    Grados Brazo: 2
    b-66
    Grados AnteBrazo: -66
    c63
    Grados Muneca: 63
    X: 816 Y: 297
    a2
    Grados Brazo: 2
    b-66
    Grados AnteBrazo: -66
    c63
    Grados Muneca: 63
    X: 816 Y: 296
    a2
    Grados Brazo: 2
    b-66
    Grados AnteBrazo: -66
    c64
    Grados Muneca: 64
    X: 816 Y: 295
    a2
    Grados Brazo: 2
    b-66
    Grados AnteBrazo: -66
    c64
    Grados Muneca: 64
    X: 816 Y: 294
    a1
    Grados Brazo: 1
    b-65
    Grados AnteBrazo: -65
    c64
    Grados Muneca: 64
    X: 817 Y: 293
    a1
    Grados Brazo: 1
    b-65
    Grados AnteBrazo: -65
    c64
    Grados Muneca: 64
    X: 817 Y: 292
    a1
    Grados Brazo: 1
    b-65
    Grados AnteBrazo: -65
    c64
    Grados Muneca: 64
    X: 817 Y: 291
    a1
    Grados Brazo: 1
    b-65
    Grados AnteBrazo: -65
    c64
    Grados Muneca: 64
    X: 817 Y: 290
    a0
    Grados Brazo: 0
    b-65
    Grados AnteBrazo: -65
    c65
    Grados Muneca: 65
    X: 818 Y: 289
    a0
    Grados Brazo: 0
    b-65
    Grados AnteBrazo: -65
    c65
    Grados Muneca: 65
    X: 818 Y: 288
    a0
    Grados Brazo: 0
    b-65
    Grados AnteBrazo: -65
    c65
    Grados Muneca: 65
    X: 818 Y: 287
    a0
    Grados Brazo: 0
    b-65
    Grados AnteBrazo: -65
    c65
    Grados Muneca: 65
    X: 818 Y: 286
    a0
    Grados Brazo: 0
    b-65
    Grados AnteBrazo: -65
    c65
    Grados Muneca: 65
    X: 818 Y: 285
    a-1
    Grados Brazo: -1
    b-65
    Grados AnteBrazo: -65
    c65
    Grados Muneca: 65
    X: 819 Y: 284
    a-1
    Grados Brazo: -1
    b-64
    Grados AnteBrazo: -64
    c65
    Grados Muneca: 65
    X: 819 Y: 283
    a-1
    Grados Brazo: -1
    b-64
    Grados AnteBrazo: -64
    c66
    Grados Muneca: 66
    X: 819 Y: 282
    a-1
    Grados Brazo: -1
    b-64
    Grados AnteBrazo: -64
    c66
    Grados Muneca: 66
    X: 819 Y: 281
    a-2
    Grados Brazo: -2
    b-64
    Grados AnteBrazo: -64
    c66
    Grados Muneca: 66
    X: 820 Y: 280
    a-2
    Grados Brazo: -2
    b-64
    Grados AnteBrazo: -64
    c66
    Grados Muneca: 66
    X: 820 Y: 279
    a-2
    Grados Brazo: -2
    b-64
    Grados AnteBrazo: -64
    c66
    Grados Muneca: 66
    X: 820 Y: 278
    a-2
    Grados Brazo: -2
    b-64
    Grados AnteBrazo: -64
    c66
    Grados Muneca: 66
    X: 820 Y: 277
    a-3
    Grados Brazo: -3
    b-64
    Grados AnteBrazo: -64
    c67
    Grados Muneca: 67
    X: 820 Y: 276
    a-3
    Grados Brazo: -3
    b-64
    Grados AnteBrazo: -64
    c67
    Grados Muneca: 67
    X: 821 Y: 275
    a-3
    Grados Brazo: -3
    b-64
    Grados AnteBrazo: -64
    c67
    Grados Muneca: 67
    X: 821 Y: 274
    a-3
    Grados Brazo: -3
    b-64
    Grados AnteBrazo: -64
    c67
    Grados Muneca: 67
    X: 821 Y: 273
    a-4
    Grados Brazo: -4
    b-64
    Grados AnteBrazo: -64
    c67
    Grados Muneca: 67
    X: 821 Y: 272
    a-4
    Grados Brazo: -4
    b-63
    Grados AnteBrazo: -63
    c67
    Grados Muneca: 67
    X: 822 Y: 271
    a-4
    Grados Brazo: -4
    b-63
    Grados AnteBrazo: -63
    c67
    Grados Muneca: 67
    X: 822 Y: 270
    a-4
    Grados Brazo: -4
    b-63
    Grados AnteBrazo: -63
    c68
    Grados Muneca: 68
    X: 822 Y: 269
    a-5
    Grados Brazo: -5
    b-63
    Grados AnteBrazo: -63
    c68
    Grados Muneca: 68
    X: 822 Y: 268
    a-5
    Grados Brazo: -5
    b-63
    Grados AnteBrazo: -63
    c68
    Grados Muneca: 68
    X: 822 Y: 267
    a-5
    Grados Brazo: -5
    b-63
    Grados AnteBrazo: -63
    c68
    Grados Muneca: 68
    X: 823 Y: 266
    a-5
    Grados Brazo: -5
    b-63
    Grados AnteBrazo: -63
    c68
    Grados Muneca: 68
    X: 823 Y: 265
    a-5
    Grados Brazo: -5
    b-63
    Grados AnteBrazo: -63
    c68
    Grados Muneca: 68
    X: 823 Y: 264
    a-6
    Grados Brazo: -6
    b-63
    Grados AnteBrazo: -63
    c68
    Grados Muneca: 68
    X: 823 Y: 263
    a-6
    Grados Brazo: -6
    b-63
    Grados AnteBrazo: -63
    c69
    Grados Muneca: 69
    X: 824 Y: 262
    a-6
    Grados Brazo: -6
    b-63
    Grados AnteBrazo: -63
    c69
    Grados Muneca: 69
    X: 824 Y: 261
    a-6
    Grados Brazo: -6
    b-62
    Grados AnteBrazo: -62
    c69
    Grados Muneca: 69
    X: 824 Y: 260
    a-7
    Grados Brazo: -7
    b-62
    Grados AnteBrazo: -62
    c69
    Grados Muneca: 69
    X: 824 Y: 259
    a-7
    Grados Brazo: -7
    b-62
    Grados AnteBrazo: -62
    c69
    Grados Muneca: 69
    X: 824 Y: 258
    a-7
    Grados Brazo: -7
    b-62
    Grados AnteBrazo: -62
    c69
    Grados Muneca: 69
    X: 825 Y: 257
    a-7
    Grados Brazo: -7
    b-62
    Grados AnteBrazo: -62
    c69
    Grados Muneca: 69
    X: 825 Y: 256
    a-8
    Grados Brazo: -8
    b-62
    Grados AnteBrazo: -62
    c70
    Grados Muneca: 70
    X: 825 Y: 255
    a-8
    Grados Brazo: -8
    b-62
    Grados AnteBrazo: -62
    c70
    Grados Muneca: 70
    X: 825 Y: 254
    a-8
    Grados Brazo: -8
    b-62
    Grados AnteBrazo: -62
    c70
    Grados Muneca: 70
    X: 826 Y: 253
    a-8
    Grados Brazo: -8
    b-62
    Grados AnteBrazo: -62
    c70
    Grados Muneca: 70
    X: 826 Y: 252
    a-8
    Grados Brazo: -8
    b-62
    Grados AnteBrazo: -62
    c70
    Grados Muneca: 70
    X: 826 Y: 251
    a-9
    Grados Brazo: -9
    b-62
    Grados AnteBrazo: -62
    c70
    Grados Muneca: 70
    X: 826 Y: 250
    a-9
    Grados Brazo: -9
    b-62
    Grados AnteBrazo: -62
    c70
    Grados Muneca: 70
    X: 826 Y: 249
    a-9
    Grados Brazo: -9
    b-61
    Grados AnteBrazo: -61
    c71
    Grados Muneca: 71
    X: 827 Y: 248
    a-9
    Grados Brazo: -9
    b-61
    Grados AnteBrazo: -61
    c71
    Grados Muneca: 71
    X: 827 Y: 247
    a-10
    Grados Brazo: -10
    b-61
    Grados AnteBrazo: -61
    c71
    Grados Muneca: 71
    X: 827 Y: 246
    a-10
    Grados Brazo: -10
    b-61
    Grados AnteBrazo: -61
    c71
    Grados Muneca: 71
    X: 827 Y: 245
    a-10
    Grados Brazo: -10
    b-61
    Grados AnteBrazo: -61
    c71
    Grados Muneca: 71
    X: 828 Y: 244
    a-10
    Grados Brazo: -10
    b-61
    Grados AnteBrazo: -61
    c71
    Grados Muneca: 71
    X: 828 Y: 243
    a-10
    Grados Brazo: -10
    b-61
    Grados AnteBrazo: -61
    c71
    Grados Muneca: 71
    X: 828 Y: 242
    a-11
    Grados Brazo: -11
    b-61
    Grados AnteBrazo: -61
    c71
    Grados Muneca: 71
    X: 828 Y: 241
    a-11
    Grados Brazo: -11
    b-61
    Grados AnteBrazo: -61
    c72
    Grados Muneca: 72
    X: 828 Y: 240
    a-11
    Grados Brazo: -11
    b-61
    Grados AnteBrazo: -61
    c72
    Grados Muneca: 72
    X: 829 Y: 239
    a-11
    Grados Brazo: -11
    b-60
    Grados AnteBrazo: -60
    c72
    Grados Muneca: 72
    X: 829 Y: 238
    a-12
    Grados Brazo: -12
    b-60
    Grados AnteBrazo: -60
    c72
    Grados Muneca: 72
    X: 829 Y: 237
    a-12
    Grados Brazo: -12
    b-60
    Grados AnteBrazo: -60
    c72
    Grados Muneca: 72
    X: 829 Y: 236
    a-12
    Grados Brazo: -12
    b-60
    Grados AnteBrazo: -60
    c72
    Grados Muneca: 72
    X: 830 Y: 235
    a-12
    Grados Brazo: -12
    b-60
    Grados AnteBrazo: -60
    c72
    Grados Muneca: 72
    X: 830 Y: 234
    a-12
    Grados Brazo: -12
    b-60
    Grados AnteBrazo: -60
    c72
    Grados Muneca: 72
    X: 830 Y: 233
    a-13
    Grados Brazo: -13
    b-60
    Grados AnteBrazo: -60
    c73
    Grados Muneca: 73
    X: 830 Y: 232
    a-13
    Grados Brazo: -13
    b-60
    Grados AnteBrazo: -60
    c73
    Grados Muneca: 73
    X: 830 Y: 231
    a-13
    Grados Brazo: -13
    b-60
    Grados AnteBrazo: -60
    c73
    Grados Muneca: 73
    X: 831 Y: 230
    a-13
    Grados Brazo: -13
    b-60
    Grados AnteBrazo: -60
    c73
    Grados Muneca: 73
    X: 831 Y: 229
    a-13
    Grados Brazo: -13
    b-60
    Grados AnteBrazo: -60
    c73
    Grados Muneca: 73
    X: 831 Y: 228
    a-14
    Grados Brazo: -14
    b-60
    Grados AnteBrazo: -60
    c73
    Grados Muneca: 73
    X: 831 Y: 227
    a-14
    Grados Brazo: -14
    b-59
    Grados AnteBrazo: -59
    c73
    Grados Muneca: 73
    X: 832 Y: 226
    a-14
    Grados Brazo: -14
    b-59
    Grados AnteBrazo: -59
    c73
    Grados Muneca: 73
    X: 832 Y: 225
    a-14
    Grados Brazo: -14
    b-59
    Grados AnteBrazo: -59
    c74
    Grados Muneca: 74
    X: 832 Y: 224
    a-15
    Grados Brazo: -15
    b-59
    Grados AnteBrazo: -59
    c74
    Grados Muneca: 74
    X: 832 Y: 223
    a-15
    Grados Brazo: -15
    b-59
    Grados AnteBrazo: -59
    c74
    Grados Muneca: 74
    X: 832 Y: 222
    a-15
    Grados Brazo: -15
    b-59
    Grados AnteBrazo: -59
    c74
    Grados Muneca: 74
    X: 833 Y: 221
    a-15
    Grados Brazo: -15
    b-59
    Grados AnteBrazo: -59
    c74
    Grados Muneca: 74
    X: 833 Y: 220
    a-15
    Grados Brazo: -15
    b-59
    Grados AnteBrazo: -59
    c74
    Grados Muneca: 74
    X: 833 Y: 219
    a-16
    Grados Brazo: -16
    b-59
    Grados AnteBrazo: -59
    c74
    Grados Muneca: 74
    X: 833 Y: 218
    a-16
    Grados Brazo: -16
    b-59
    Grados AnteBrazo: -59
    c74
    Grados Muneca: 74
    X: 834 Y: 217
    a-16
    Grados Brazo: -16
    b-58
    Grados AnteBrazo: -58
    c74
    Grados Muneca: 74
    X: 834 Y: 216
    a-16
    Grados Brazo: -16
    b-58
    Grados AnteBrazo: -58
    c75
    Grados Muneca: 75
    X: 834 Y: 215
    a-16
    Grados Brazo: -16
    b-58
    Grados AnteBrazo: -58
    c75
    Grados Muneca: 75
    X: 834 Y: 214
    a-17
    Grados Brazo: -17
    b-58
    Grados AnteBrazo: -58
    c75
    Grados Muneca: 75
    X: 834 Y: 213
    a-17
    Grados Brazo: -17
    b-58
    Grados AnteBrazo: -58
    c75
    Grados Muneca: 75
    X: 835 Y: 212
    a-17
    Grados Brazo: -17
    b-58
    Grados AnteBrazo: -58
    c75
    Grados Muneca: 75
    X: 835 Y: 211
    a-17
    Grados Brazo: -17
    b-58
    Grados AnteBrazo: -58
    c75
    Grados Muneca: 75
    X: 835 Y: 210
    a-17
    Grados Brazo: -17
    b-58
    Grados AnteBrazo: -58
    c75
    Grados Muneca: 75
    X: 835 Y: 209
    a-18
    Grados Brazo: -18
    b-58
    Grados AnteBrazo: -58
    c75
    Grados Muneca: 75
    X: 836 Y: 208
    a-18
    Grados Brazo: -18
    b-58
    Grados AnteBrazo: -58
    c75
    Grados Muneca: 75
    X: 836 Y: 207
    a-18
    Grados Brazo: -18
    b-58
    Grados AnteBrazo: -58
    c76
    Grados Muneca: 76
    X: 836 Y: 206
    a-18
    Grados Brazo: -18
    b-58
    Grados AnteBrazo: -58
    c76
    Grados Muneca: 76
    X: 836 Y: 205
    a-18
    Grados Brazo: -18
    b-57
    Grados AnteBrazo: -57
    c76
    Grados Muneca: 76
    X: 836 Y: 204
    a-19
    Grados Brazo: -19
    b-57
    Grados AnteBrazo: -57
    c76
    Grados Muneca: 76
    X: 837 Y: 203
    a-19
    Grados Brazo: -19
    b-57
    Grados AnteBrazo: -57
    c76
    Grados Muneca: 76
    X: 837 Y: 202
    a-19
    Grados Brazo: -19
    b-57
    Grados AnteBrazo: -57
    c76
    Grados Muneca: 76
    X: 837 Y: 201
    a-19
    Grados Brazo: -19
    b-57
    Grados AnteBrazo: -57
    c76
    Grados Muneca: 76
    X: 837 Y: 200
    a-19
    Grados Brazo: -19
    b-57
    Grados AnteBrazo: -57
    c76
    Grados Muneca: 76
    X: 838 Y: 199
    a-20
    Grados Brazo: -20
    b-57
    Grados AnteBrazo: -57
    c76
    Grados Muneca: 76
    X: 838 Y: 198
    a-20
    Grados Brazo: -20
    b-57
    Grados AnteBrazo: -57
    c77
    Grados Muneca: 77
    X: 838 Y: 197
    a-20
    Grados Brazo: -20
    b-57
    Grados AnteBrazo: -57
    c77
    Grados Muneca: 77
    X: 838 Y: 196
    a-20
    Grados Brazo: -20
    b-57
    Grados AnteBrazo: -57
    c77
    Grados Muneca: 77
    X: 838 Y: 195
    a-20
    Grados Brazo: -20
    b-56
    Grados AnteBrazo: -56
    c77
    Grados Muneca: 77
    X: 839 Y: 194
    a-21
    Grados Brazo: -21
    b-56
    Grados AnteBrazo: -56
    c77
    Grados Muneca: 77
    X: 839 Y: 193
    a-21
    Grados Brazo: -21
    b-56
    Grados AnteBrazo: -56
    c77
    Grados Muneca: 77
    X: 839 Y: 192
    a-21
    Grados Brazo: -21
    b-56
    Grados AnteBrazo: -56
    c77
    Grados Muneca: 77
    X: 839 Y: 191
    a-21
    Grados Brazo: -21
    b-56
    Grados AnteBrazo: -56
    c77
    Grados Muneca: 77
    X: 840 Y: 190
    a-21
    Grados Brazo: -21
    b-56
    Grados AnteBrazo: -56
    c77
    Grados Muneca: 77
    X: 840 Y: 189
    a-22
    Grados Brazo: -22
    b-56
    Grados AnteBrazo: -56
    c78
    Grados Muneca: 78
    X: 840 Y: 188
    a-22
    Grados Brazo: -22
    b-56
    Grados AnteBrazo: -56
    c78
    Grados Muneca: 78
    X: 840 Y: 187
    a-22
    Grados Brazo: -22
    b-56
    Grados AnteBrazo: -56
    c78
    Grados Muneca: 78
    X: 841 Y: 186
    a-22
    Grados Brazo: -22
    b-56
    Grados AnteBrazo: -56
    c78
    Grados Muneca: 78
    X: 841 Y: 185
    a-22
    Grados Brazo: -22
    b-56
    Grados AnteBrazo: -56
    c78
    Grados Muneca: 78
    X: 841 Y: 184
    a-22
    Grados Brazo: -22
    b-56
    Grados AnteBrazo: -56
    c78
    Grados Muneca: 78
    X: 841 Y: 183
    a-23
    Grados Brazo: -23
    b-55
    Grados AnteBrazo: -55
    c78
    Grados Muneca: 78
    X: 841 Y: 182
    a-23
    Grados Brazo: -23
    b-55
    Grados AnteBrazo: -55
    c78
    Grados Muneca: 78
    X: 842 Y: 181
    a-23
    Grados Brazo: -23
    b-55
    Grados AnteBrazo: -55
    c78
    Grados Muneca: 78
    X: 842 Y: 180
    a-23
    Grados Brazo: -23
    b-55
    Grados AnteBrazo: -55
    c78
    Grados Muneca: 78
    X: 842 Y: 179
    a-23
    Grados Brazo: -23
    b-55
    Grados AnteBrazo: -55
    c79
    Grados Muneca: 79
    X: 842 Y: 178
    a-24
    Grados Brazo: -24
    b-55
    Grados AnteBrazo: -55
    c79
    Grados Muneca: 79
    X: 843 Y: 177
    a-24
    Grados Brazo: -24
    b-55
    Grados AnteBrazo: -55
    c79
    Grados Muneca: 79
    X: 843 Y: 176
    a-24
    Grados Brazo: -24
    b-55
    Grados AnteBrazo: -55
    c79
    Grados Muneca: 79
    X: 843 Y: 175
    a-24
    Grados Brazo: -24
    b-55
    Grados AnteBrazo: -55
    c79
    Grados Muneca: 79
    X: 843 Y: 174
    a-24
    Grados Brazo: -24
    b-55
    Grados AnteBrazo: -55
    c79
    Grados Muneca: 79
    X: 843 Y: 173
    a-25
    Grados Brazo: -25
    b-54
    Grados AnteBrazo: -54
    c79
    Grados Muneca: 79
    X: 844 Y: 172
    a-25
    Grados Brazo: -25
    b-54
    Grados AnteBrazo: -54
    c79
    Grados Muneca: 79
    X: 844 Y: 171
    a-25
    Grados Brazo: -25
    b-54
    Grados AnteBrazo: -54
    c79
    Grados Muneca: 79
    X: 844 Y: 170
    a-25
    Grados Brazo: -25
    b-54
    Grados AnteBrazo: -54
    c79
    Grados Muneca: 79
    X: 844 Y: 169
    a-25
    Grados Brazo: -25
    b-54
    Grados AnteBrazo: -54
    c79
    Grados Muneca: 79
    X: 845 Y: 168
    a-25
    Grados Brazo: -25
    b-54
    Grados AnteBrazo: -54
    c80
    Grados Muneca: 80
    X: 845 Y: 167
    a-26
    Grados Brazo: -26
    b-54
    Grados AnteBrazo: -54
    c80
    Grados Muneca: 80
    X: 845 Y: 166
    a-26
    Grados Brazo: -26
    b-54
    Grados AnteBrazo: -54
    c80
    Grados Muneca: 80
    X: 845 Y: 165
    a-26
    Grados Brazo: -26
    b-54
    Grados AnteBrazo: -54
    c80
    Grados Muneca: 80
    X: 845 Y: 164
    a-26
    Grados Brazo: -26
    b-54
    Grados AnteBrazo: -54
    c80
    Grados Muneca: 80
    X: 846 Y: 163
    a-26
    Grados Brazo: -26
    b-54
    Grados AnteBrazo: -54
    c80
    Grados Muneca: 80
    X: 846 Y: 162
    a-27
    Grados Brazo: -27
    b-54
    Grados AnteBrazo: -54
    c80
    Grados Muneca: 80
    X: 846 Y: 161
    a-27
    Grados Brazo: -27
    b-53
    Grados AnteBrazo: -53
    c80
    Grados Muneca: 80
    X: 846 Y: 160
    a-27
    Grados Brazo: -27
    b-53
    Grados AnteBrazo: -53
    c80
    Grados Muneca: 80
    X: 847 Y: 159
    a-27
    Grados Brazo: -27
    b-53
    Grados AnteBrazo: -53
    c80
    Grados Muneca: 80
    X: 847 Y: 158
    a-27
    Grados Brazo: -27
    b-53
    Grados AnteBrazo: -53
    c80
    Grados Muneca: 80
    X: 847 Y: 157
    a-27
    Grados Brazo: -27
    b-53
    Grados AnteBrazo: -53
    c81
    Grados Muneca: 81
    X: 847 Y: 156
    a-28
    Grados Brazo: -28
    b-53
    Grados AnteBrazo: -53
    c81
    Grados Muneca: 81
    X: 847 Y: 155
    a-28
    Grados Brazo: -28
    b-53
    Grados AnteBrazo: -53
    c81
    Grados Muneca: 81
    X: 848 Y: 154
    a-28
    Grados Brazo: -28
    b-53
    Grados AnteBrazo: -53
    c81
    Grados Muneca: 81
    X: 848 Y: 153
    a-28
    Grados Brazo: -28
    b-53
    Grados AnteBrazo: -53
    c81
    Grados Muneca: 81
    X: 848 Y: 152
    a-28
    Grados Brazo: -28
    b-53
    Grados AnteBrazo: -53
    c81
    Grados Muneca: 81
    X: 848 Y: 151
    a-29
    Grados Brazo: -29
    b-52
    Grados AnteBrazo: -52
    c81
    Grados Muneca: 81
    X: 849 Y: 150
    a-29
    Grados Brazo: -29
    b-52
    Grados AnteBrazo: -52
    c81
    Grados Muneca: 81
    X: 849 Y: 149
    a-29
    Grados Brazo: -29
    b-52
    Grados AnteBrazo: -52
    c81
    Grados Muneca: 81
    X: 849 Y: 148
    a-29
    Grados Brazo: -29
    b-52
    Grados AnteBrazo: -52
    c81
    Grados Muneca: 81
    X: 849 Y: 147
    a-29
    Grados Brazo: -29
    b-52
    Grados AnteBrazo: -52
    c81
    Grados Muneca: 81
    X: 849 Y: 146
    a-29
    Grados Brazo: -29
    b-52
    Grados AnteBrazo: -52
    c81
    Grados Muneca: 81
    X: 850 Y: 145
    a-30
    Grados Brazo: -30
    b-52
    Grados AnteBrazo: -52
    c82
    Grados Muneca: 82
    X: 850 Y: 144
    a-30
    Grados Brazo: -30
    b-52
    Grados AnteBrazo: -52
    c82
    Grados Muneca: 82
    X: 850 Y: 143
    a-30
    Grados Brazo: -30
    b-52
    Grados AnteBrazo: -52
    c82
    Grados Muneca: 82
    X: 850 Y: 142
    a-30
    Grados Brazo: -30
    b-52
    Grados AnteBrazo: -52
    c82
    Grados Muneca: 82
    X: 851 Y: 141
    a-30
    Grados Brazo: -30
    b-52
    Grados AnteBrazo: -52
    c82
    Grados Muneca: 82
    X: 851 Y: 140
    a-30
    Grados Brazo: -30
    b-52
    Grados AnteBrazo: -52
    c82
    Grados Muneca: 82
    X: 851 Y: 139
    a-31
    Grados Brazo: -31
    b-51
    Grados AnteBrazo: -51
    c82
    Grados Muneca: 82
    X: 851 Y: 138
    a-31
    Grados Brazo: -31
    b-51
    Grados AnteBrazo: -51
    c82
    Grados Muneca: 82
    X: 851 Y: 137
    a-31
    Grados Brazo: -31
    b-51
    Grados AnteBrazo: -51
    c82
    Grados Muneca: 82
    X: 852 Y: 136
    a-31
    Grados Brazo: -31
    b-51
    Grados AnteBrazo: -51
    c82
    Grados Muneca: 82
    X: 852 Y: 135
    a-31
    Grados Brazo: -31
    b-51
    Grados AnteBrazo: -51
    c82
    Grados Muneca: 82
    X: 852 Y: 134
    a-31
    Grados Brazo: -31
    b-51
    Grados AnteBrazo: -51
    c82
    Grados Muneca: 82
    X: 852 Y: 133
    a-32
    Grados Brazo: -32
    b-51
    Grados AnteBrazo: -51
    c83
    Grados Muneca: 83
    X: 853 Y: 132
    a-32
    Grados Brazo: -32
    b-51
    Grados AnteBrazo: -51
    c83
    Grados Muneca: 83
    X: 853 Y: 131
    a-32
    Grados Brazo: -32
    b-51
    Grados AnteBrazo: -51
    c83
    Grados Muneca: 83
    X: 853 Y: 130
    a-32
    Grados Brazo: -32
    b-51
    Grados AnteBrazo: -51
    c83
    Grados Muneca: 83
    X: 853 Y: 129
    a-32
    Grados Brazo: -32
    b-51
    Grados AnteBrazo: -51
    c83
    Grados Muneca: 83
    X: 853 Y: 128
    a-33
    Grados Brazo: -33
    b-50
    Grados AnteBrazo: -50
    c83
    Grados Muneca: 83
    X: 854 Y: 127
    a-33
    Grados Brazo: -33
    b-50
    Grados AnteBrazo: -50
    c83
    Grados Muneca: 83
    X: 854 Y: 126
    a-33
    Grados Brazo: -33
    b-50
    Grados AnteBrazo: -50
    c83
    Grados Muneca: 83
    X: 854 Y: 125
    a-33
    Grados Brazo: -33
    b-50
    Grados AnteBrazo: -50
    c83
    Grados Muneca: 83
    X: 854 Y: 124
    a-33
    Grados Brazo: -33
    b-50
    Grados AnteBrazo: -50
    c83
    Grados Muneca: 83
    X: 855 Y: 123
    a-33
    Grados Brazo: -33
    b-50
    Grados AnteBrazo: -50
    c83
    Grados Muneca: 83
    X: 855 Y: 122
    a-34
    Grados Brazo: -34
    b-50
    Grados AnteBrazo: -50
    c83
    Grados Muneca: 83
    X: 855 Y: 121
    a-34
    Grados Brazo: -34
    b-50
    Grados AnteBrazo: -50
    c83
    Grados Muneca: 83
    X: 855 Y: 120
    a-34
    Grados Brazo: -34
    b-50
    Grados AnteBrazo: -50
    c84
    Grados Muneca: 84
    X: 855 Y: 119
    a-34
    Grados Brazo: -34
    b-50
    Grados AnteBrazo: -50
    c84
    Grados Muneca: 84
    X: 856 Y: 118
    a-34
    Grados Brazo: -34
    b-49
    Grados AnteBrazo: -49
    c84
    Grados Muneca: 84
    X: 856 Y: 117
    a-34
    Grados Brazo: -34
    b-49
    Grados AnteBrazo: -49
    c84
    Grados Muneca: 84
    X: 856 Y: 116
    a-34
    Grados Brazo: -34
    b-49
    Grados AnteBrazo: -49
    c84
    Grados Muneca: 84
    X: 856 Y: 115
    a-35
    Grados Brazo: -35
    b-49
    Grados AnteBrazo: -49
    c84
    Grados Muneca: 84
    X: 857 Y: 114
    a-35
    Grados Brazo: -35
    b-49
    Grados AnteBrazo: -49
    c84
    Grados Muneca: 84
    X: 857 Y: 113
    a-35
    Grados Brazo: -35
    b-49
    Grados AnteBrazo: -49
    c84
    Grados Muneca: 84
    X: 857 Y: 112
    a-35
    Grados Brazo: -35
    b-49
    Grados AnteBrazo: -49
    c84
    Grados Muneca: 84
    X: 857 Y: 111
    a-35
    Grados Brazo: -35
    b-49
    Grados AnteBrazo: -49
    c84
    Grados Muneca: 84
    X: 857 Y: 110
    a-35
    Grados Brazo: -35
    b-49
    Grados AnteBrazo: -49
    c84
    Grados Muneca: 84
    X: 858 Y: 109
    a-36
    Grados Brazo: -36
    b-49
    Grados AnteBrazo: -49
    c84
    Grados Muneca: 84
    X: 858 Y: 108
    a-36
    Grados Brazo: -36
    b-49
    Grados AnteBrazo: -49
    c84
    Grados Muneca: 84
    X: 858 Y: 107
    a-36
    Grados Brazo: -36
    b-49
    Grados AnteBrazo: -49
    c84
    Grados Muneca: 84
    X: 858 Y: 106
    a-36
    Grados Brazo: -36
    b-48
    Grados AnteBrazo: -48
    c84
    Grados Muneca: 84
    X: 859 Y: 105
    a-36
    Grados Brazo: -36
    b-48
    Grados AnteBrazo: -48
    c85
    Grados Muneca: 85
    X: 859 Y: 104
    a-36
    Grados Brazo: -36
    b-48
    Grados AnteBrazo: -48
    c85
    Grados Muneca: 85
    X: 859 Y: 103
    a-37
    Grados Brazo: -37
    b-48
    Grados AnteBrazo: -48
    c85
    Grados Muneca: 85
    X: 859 Y: 102
    a-37
    Grados Brazo: -37
    b-48
    Grados AnteBrazo: -48
    c85
    Grados Muneca: 85
    X: 859 Y: 101
    a-37
    Grados Brazo: -37
    b-48
    Grados AnteBrazo: -48
    c85
    Grados Muneca: 85
    X: 860 Y: 100
    a-37
    Grados Brazo: -37
    b-48
    Grados AnteBrazo: -48
    c85
    Grados Muneca: 85
    X: 860 Y: 99
    a-37
    Grados Brazo: -37
    b-48
    Grados AnteBrazo: -48
    c85
    Grados Muneca: 85
    X: 860 Y: 98
    a-37
    Grados Brazo: -37
    b-48
    Grados AnteBrazo: -48
    c85
    Grados Muneca: 85
    X: 860 Y: 97
    a-38
    Grados Brazo: -38
    b-48
    Grados AnteBrazo: -48
    c85
    Grados Muneca: 85
    X: 861 Y: 96
    a-38
    Grados Brazo: -38
    b-47
    Grados AnteBrazo: -47
    c85
    Grados Muneca: 85
    X: 861 Y: 95
    a-38
    Grados Brazo: -38
    b-47
    Grados AnteBrazo: -47
    c85
    Grados Muneca: 85
    X: 861 Y: 94
    a-38
    Grados Brazo: -38
    b-47
    Grados AnteBrazo: -47
    c85
    Grados Muneca: 85
    X: 861 Y: 93
    a-38
    Grados Brazo: -38
    b-47
    Grados AnteBrazo: -47
    c85
    Grados Muneca: 85
    X: 861 Y: 92
    a-38
    Grados Brazo: -38
    b-47
    Grados AnteBrazo: -47
    c85
    Grados Muneca: 85
    X: 862 Y: 91
    a-38
    Grados Brazo: -38
    b-47
    Grados AnteBrazo: -47
    c85
    Grados Muneca: 85
    X: 862 Y: 90
    a-39
    Grados Brazo: -39
    b-47
    Grados AnteBrazo: -47
    c86
    Grados Muneca: 86
    X: 862 Y: 89
    a-39
    Grados Brazo: -39
    b-47
    Grados AnteBrazo: -47
    c86
    Grados Muneca: 86
    X: 862 Y: 88
    a-39
    Grados Brazo: -39
    b-47
    Grados AnteBrazo: -47
    c86
    Grados Muneca: 86
    X: 863 Y: 87
    a-39
    Grados Brazo: -39
    b-47
    Grados AnteBrazo: -47
    c86
    Grados Muneca: 86
    X: 863 Y: 86
    a-39
    Grados Brazo: -39
    b-47
    Grados AnteBrazo: -47
    c86
    Grados Muneca: 86
    X: 863 Y: 85
    a-39
    Grados Brazo: -39
    b-46
    Grados AnteBrazo: -46
    c86
    Grados Muneca: 86
    X: 863 Y: 84
    a-40
    Grados Brazo: -40
    b-46
    Grados AnteBrazo: -46
    c86
    Grados Muneca: 86
    X: 863 Y: 83
    a-40
    Grados Brazo: -40
    b-46
    Grados AnteBrazo: -46
    c86
    Grados Muneca: 86
    X: 864 Y: 82
    a-40
    Grados Brazo: -40
    b-46
    Grados AnteBrazo: -46
    c86
    Grados Muneca: 86
    X: 864 Y: 81
    a-40
    Grados Brazo: -40
    b-46
    Grados AnteBrazo: -46
    c86
    Grados Muneca: 86
    X: 864 Y: 80
    a-40
    Grados Brazo: -40
    b-46
    Grados AnteBrazo: -46
    c86
    Grados Muneca: 86
    X: 864 Y: 79
    a-40
    Grados Brazo: -40
    b-46
    Grados AnteBrazo: -46
    c86
    Grados Muneca: 86
    X: 865 Y: 78
    a-40
    Grados Brazo: -40
    b-46
    Grados AnteBrazo: -46
    c86
    Grados Muneca: 86
    X: 865 Y: 77
    a-41
    Grados Brazo: -41
    b-46
    Grados AnteBrazo: -46
    c86
    Grados Muneca: 86
    X: 865 Y: 76
    a-41
    Grados Brazo: -41
    b-46
    Grados AnteBrazo: -46
    c86
    Grados Muneca: 86
    X: 865 Y: 75
    a-41
    Grados Brazo: -41
    b-46
    Grados AnteBrazo: -46
    c86
    Grados Muneca: 86
    X: 865 Y: 74
    a-41
    Grados Brazo: -41
    b-45
    Grados AnteBrazo: -45
    c87
    Grados Muneca: 87
    X: 866 Y: 73
    a-41
    Grados Brazo: -41
    b-45
    Grados AnteBrazo: -45
    c87
    Grados Muneca: 87
    X: 866 Y: 72
    a-41
    Grados Brazo: -41
    b-45
    Grados AnteBrazo: -45
    c87
    Grados Muneca: 87
    X: 866 Y: 71
    a-42
    Grados Brazo: -42
    b-45
    Grados AnteBrazo: -45
    c87
    Grados Muneca: 87
    X: 866 Y: 70
    a-42
    Grados Brazo: -42
    b-45
    Grados AnteBrazo: -45
    c87
    Grados Muneca: 87
    X: 867 Y: 69
    a-42
    Grados Brazo: -42
    b-45
    Grados AnteBrazo: -45
    c87
    Grados Muneca: 87
    X: 867 Y: 68
    a-42
    Grados Brazo: -42
    b-45
    Grados AnteBrazo: -45
    c87
    Grados Muneca: 87
    X: 867 Y: 67
    a-42
    Grados Brazo: -42
    b-45
    Grados AnteBrazo: -45
    c87
    Grados Muneca: 87
    X: 867 Y: 66
    a-42
    Grados Brazo: -42
    b-45
    Grados AnteBrazo: -45
    c87
    Grados Muneca: 87
    X: 867 Y: 65
    a-42
    Grados Brazo: -42
    b-45
    Grados AnteBrazo: -45
    c87
    Grados Muneca: 87
    X: 868 Y: 64
    a-43
    Grados Brazo: -43
    b-44
    Grados AnteBrazo: -44
    c87
    Grados Muneca: 87
    X: 868 Y: 63
    a-43
    Grados Brazo: -43
    b-44
    Grados AnteBrazo: -44
    c87
    Grados Muneca: 87
    X: 868 Y: 62
    a-43
    Grados Brazo: -43
    b-44
    Grados AnteBrazo: -44
    c87
    Grados Muneca: 87
    X: 868 Y: 61
    a-43
    Grados Brazo: -43
    b-44
    Grados AnteBrazo: -44
    c87
    Grados Muneca: 87
    X: 869 Y: 60
    a-43
    Grados Brazo: -43
    b-44
    Grados AnteBrazo: -44
    c87
    Grados Muneca: 87
    X: 869 Y: 59
    a-43
    Grados Brazo: -43
    b-44
    Grados AnteBrazo: -44
    c87
    Grados Muneca: 87
    X: 869 Y: 58
    a-43
    Grados Brazo: -43
    b-44
    Grados AnteBrazo: -44
    c87
    Grados Muneca: 87
    X: 869 Y: 57
    a-44
    Grados Brazo: -44
    b-44
    Grados AnteBrazo: -44
    c87
    Grados Muneca: 87
    X: 870 Y: 56
    a-44
    Grados Brazo: -44
    b-44
    Grados AnteBrazo: -44
    c88
    Grados Muneca: 88
    X: 870 Y: 55
    a-44
    Grados Brazo: -44
    b-44
    Grados AnteBrazo: -44
    c88
    Grados Muneca: 88
    X: 870 Y: 54
    a-44
    Grados Brazo: -44
    b-44
    Grados AnteBrazo: -44
    c88
    Grados Muneca: 88
    X: 870 Y: 53
    a-44
    Grados Brazo: -44
    b-43
    Grados AnteBrazo: -43
    c88
    Grados Muneca: 88
    X: 870 Y: 52
    a-44
    Grados Brazo: -44
    b-43
    Grados AnteBrazo: -43
    c88
    Grados Muneca: 88
    X: 871 Y: 51
    a-45
    Grados Brazo: -45
    b-43
    Grados AnteBrazo: -43
    c88
    Grados Muneca: 88
    X: 871 Y: 50
    a-45
    Grados Brazo: -45
    b-43
    Grados AnteBrazo: -43
    c88
    Grados Muneca: 88
    X: 871 Y: 49
    a-45
    Grados Brazo: -45
    b-43
    Grados AnteBrazo: -43
    c88
    Grados Muneca: 88
    X: 871 Y: 48
    a-45
    Grados Brazo: -45
    b-43
    Grados AnteBrazo: -43
    c88
    Grados Muneca: 88
    X: 872 Y: 47
    a-45
    Grados Brazo: -45
    b-43
    Grados AnteBrazo: -43
    c88
    Grados Muneca: 88
    X: 872 Y: 46
    a-45
    Grados Brazo: -45
    b-43
    Grados AnteBrazo: -43
    c88
    Grados Muneca: 88
    X: 872 Y: 45
    a-45
    Grados Brazo: -45
    b-43
    Grados AnteBrazo: -43
    c88
    Grados Muneca: 88
    X: 872 Y: 44
    a-46
    Grados Brazo: -46
    b-43
    Grados AnteBrazo: -43
    c88
    Grados Muneca: 88
    X: 872 Y: 43
    a-46
    Grados Brazo: -46
    b-42
    Grados AnteBrazo: -42
    c88
    Grados Muneca: 88
    X: 873 Y: 42
    a-46
    Grados Brazo: -46
    b-42
    Grados AnteBrazo: -42
    c88
    Grados Muneca: 88
    X: 873 Y: 41
    a-46
    Grados Brazo: -46
    b-42
    Grados AnteBrazo: -42
    c88
    Grados Muneca: 88
    X: 873 Y: 40
    a-46
    Grados Brazo: -46
    b-42
    Grados AnteBrazo: -42
    c88
    Grados Muneca: 88
    X: 873 Y: 39
    a-46
    Grados Brazo: -46
    b-42
    Grados AnteBrazo: -42
    c88
    Grados Muneca: 88
    X: 874 Y: 38
    a-46
    Grados Brazo: -46
    b-42
    Grados AnteBrazo: -42
    c88
    Grados Muneca: 88
    X: 874 Y: 37
    a-47
    Grados Brazo: -47
    b-42
    Grados AnteBrazo: -42
    c88
    Grados Muneca: 88
    X: 874 Y: 36
    a-47
    Grados Brazo: -47
    b-42
    Grados AnteBrazo: -42
    c89
    Grados Muneca: 89
    X: 874 Y: 35
    a-47
    Grados Brazo: -47
    b-42
    Grados AnteBrazo: -42
    c89
    Grados Muneca: 89
    X: 874 Y: 34
    a-47
    Grados Brazo: -47
    b-42
    Grados AnteBrazo: -42
    c89
    Grados Muneca: 89
    X: 875 Y: 33
    a-47
    Grados Brazo: -47
    b-42
    Grados AnteBrazo: -42
    c89
    Grados Muneca: 89
    X: 875 Y: 32
    a-47
    Grados Brazo: -47
    b-41
    Grados AnteBrazo: -41
    c89
    Grados Muneca: 89
    X: 875 Y: 31
    a-47
    Grados Brazo: -47
    b-41
    Grados AnteBrazo: -41
    c89
    Grados Muneca: 89
    X: 875 Y: 30
    a-48
    Grados Brazo: -48
    b-41
    Grados AnteBrazo: -41
    c89
    Grados Muneca: 89
    X: 876 Y: 29
    a-48
    Grados Brazo: -48
    b-41
    Grados AnteBrazo: -41
    c89
    Grados Muneca: 89
    X: 876 Y: 28
    a-48
    Grados Brazo: -48
    b-41
    Grados AnteBrazo: -41
    c89
    Grados Muneca: 89
    X: 876 Y: 27
    a-48
    Grados Brazo: -48
    b-41
    Grados AnteBrazo: -41
    c89
    Grados Muneca: 89
    X: 876 Y: 26
    a-48
    Grados Brazo: -48
    b-41
    Grados AnteBrazo: -41
    c89
    Grados Muneca: 89
    X: 876 Y: 25
    a-48
    Grados Brazo: -48
    b-41
    Grados AnteBrazo: -41
    c89
    Grados Muneca: 89
    X: 877 Y: 24
    a-48
    Grados Brazo: -48
    b-41
    Grados AnteBrazo: -41
    c89
    Grados Muneca: 89
    X: 877 Y: 23
    a-48
    Grados Brazo: -48
    b-41
    Grados AnteBrazo: -41
    c89
    Grados Muneca: 89
    X: 877 Y: 22
    a-49
    Grados Brazo: -49
    b-41
    Grados AnteBrazo: -41
    c89
    Grados Muneca: 89
    X: 877 Y: 21
    a-49
    Grados Brazo: -49
    b-40
    Grados AnteBrazo: -40
    c89
    Grados Muneca: 89
    X: 878 Y: 20
    a-49
    Grados Brazo: -49
    b-40
    Grados AnteBrazo: -40
    c89
    Grados Muneca: 89
    X: 878 Y: 19
    a-49
    Grados Brazo: -49
    b-40
    Grados AnteBrazo: -40
    c89
    Grados Muneca: 89
    X: 878 Y: 18
    a-49
    Grados Brazo: -49
    b-40
    Grados AnteBrazo: -40
    c89
    Grados Muneca: 89
    X: 878 Y: 17
    a-49
    Grados Brazo: -49
    b-40
    Grados AnteBrazo: -40
    c89
    Grados Muneca: 89
    X: 878 Y: 16
    a-49
    Grados Brazo: -49
    b-40
    Grados AnteBrazo: -40
    c89
    Grados Muneca: 89
    X: 879 Y: 15
    a-50
    Grados Brazo: -50
    b-40
    Grados AnteBrazo: -40
    c89
    Grados Muneca: 89
    X: 879 Y: 14
    a-50
    Grados Brazo: -50
    b-40
    Grados AnteBrazo: -40
    c90
    Grados Muneca: 90
    X: 879 Y: 13
    a-50
    Grados Brazo: -50
    b-40
    Grados AnteBrazo: -40
    c90
    Grados Muneca: 90
    X: 879 Y: 12
    a-50
    Grados Brazo: -50
    b-40
    Grados AnteBrazo: -40
    c90
    Grados Muneca: 90
    X: 880 Y: 11
    a-50
    Grados Brazo: -50
    b-39
    Grados AnteBrazo: -39
    c90
    Grados Muneca: 90
    X: 880 Y: 10
    a-50
    Grados Brazo: -50
    b-39
    Grados AnteBrazo: -39
    c90
    Grados Muneca: 90
    X: 880 Y: 9
    a-50
    Grados Brazo: -50
    b-39
    Grados AnteBrazo: -39
    c90
    Grados Muneca: 90
    X: 880 Y: 8
    a-51
    Grados Brazo: -51
    b-39
    Grados AnteBrazo: -39
    c90
    Grados Muneca: 90
    X: 880 Y: 7
    a-51
    Grados Brazo: -51
    b-39
    Grados AnteBrazo: -39
    c90
    Grados Muneca: 90
    X: 881 Y: 6
    a-51
    Grados Brazo: -51
    b-39
    Grados AnteBrazo: -39
    c90
    Grados Muneca: 90
    X: 881 Y: 5
    a-51
    Grados Brazo: -51
    b-39
    Grados AnteBrazo: -39
    c90
    Grados Muneca: 90
    X: 881 Y: 4
    a-51
    Grados Brazo: -51
    b-39
    Grados AnteBrazo: -39
    c90
    Grados Muneca: 90
    X: 881 Y: 3
    a-51
    Grados Brazo: -51
    b-39
    Grados AnteBrazo: -39
    c90
    Grados Muneca: 90
    X: 882 Y: 2
    a-51
    Grados Brazo: -51
    b-39
    Grados AnteBrazo: -39
    c90
    Grados Muneca: 90
    X: 882 Y: 1
    a-51
    Grados Brazo: -51
    b-39
    Grados AnteBrazo: -39
    c0
    Grados Muneca: 0
    


```python

```
