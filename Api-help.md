# Métodos para la solución de ecuaciones no lineales

* La URL es: _/api/rootmethods/_
* Todos las peticiones deben ser de tipo **POST**.
* para indicar qué método se va a ejecutar, poner en el parámetro **method** cualquiera de las siguientes opciones:

         * incremental

         * bisection

         * regula_falsi

         * fixed_point

         * multiple_root

         * newton

         * secant 

## Parámetros generales:
* fx: Función de la cuál se desea encontrar una raíz.
* tol: tolerancia (Se puede expresar en notación científica: 10e-13)
* iter: máximo número de iteraciones permitidas.
* xi: Valor inicial para iniciar la ejecución del método.
* e : si este parámetro es igual a 1 se calculará el error relativo, de lo contrario el absoluto.

## Parámetros específicos de cada método:
### Bisección
* xf: límite superior del intervalo a evaluar.

### Regla Falsa 
* xf: límite superior del intervalo a evaluar.

### Punto Fijo
* fg: función g(x).

### Raíces Múltiples
* fn_p: Primera derivada de la función Fx.
* fn_p_p: Segunda derivada de de la función Fx.

### Newton
* fnx: derivada de la función Fx.

### Secante
* xf: límite superior del intervalo con el cuál se inicia la ejecución del método.

## Salidas
Todos los métodos poseen una estructura de salida estándar, si embargo sus parámetros de salida pueden cambiar.A continuación se muestran las salidas generales:

* status: puede ser **FAIL** o **SUCCES**

Una salida para un status **FAIL** es siempre _{'status': "FAIL", 'message': "Posible causa del error"}_

           * Los métodos Newton y secante poseen una salida diferente para este estatus:

               Secante: {'status': "FAIL", 'message':'There is a possible multiple root',
                'error':error,'table':table, 'stopBy':'derivate'}
               
               Newton: {'status': "FAIL", 'message': ##+" is a root with a possible multiple root", 'xn' : ##,'error':error,'table':table, 'stopBy':'derivate'}

Una salida para un status **SUCCES** varía dependiendo el método, a continuación se describirán los parámetros generales. Los cambios de método a método son muy pequeños y por lo general cambia la manera de referirse a la raiz (Xn, Xm, etc)... Para mayor información sobre los valores que retorna ver la implementación de cada método, por favor avisar de cualquier modificación que se le realice a estos archivos o al archivo rest.py.

* message: mensaje con la descripción de la salida del método.
* stopBy: Este es muy importante, indica la causa de parada del algoritmo. Las opciones son:
               * iter: excedió el número máximo de iteraciones.
               * tol: El error se hizo menor a la tolerancia.
               * derivate: la derivada se hizo 0.
               * xm: xm, xn, x_n, o cualquiera que sea el valor sobre el que se están realizando los cálculos para encontrar la raíz se hizo 0 (computacional) así que se encontró la raiz.
       
* table: contiene los resultados de las iteraciones ordenados para poder dibujar la tabla (cambia levemente dependiendo del método que se esté ejecutando):

                 * iter: cantidad de iteraciones ejecutadas.
                 * error: lista de errores de cada iteración.
                 * xn (xm, x_n, etc): lista de xn calculdos en cada iteración (es el valor que converge a 0).
                * xi, ys, xf y otros son parámetros exclusivos de algunos métodos (ver abajo en los ejemplos de las salidas).
                      

### Ejemplos
Para el envío de datos se utilizó la extensión de Chrome **Postman**

* Bisección

**Request**
![](https://copy.com/GT7gVfEtQLaEk2Mp)
**Salida**

{
  "error": 0.0000000023283064365,
  "message": "-1.99999999721 is a possible root with a error of 2.32830643654e-09",
  "status": "SUCESS",
  "stopBy": "iter",
  "table": {
    "error": [
      1.25,
      0.625,
      0.3125,
      0.15625,
      0.078125,
      0.0390625,
      0.01953125,
      0.009765625,
      0.0048828125,
      0.00244140625,
      0.001220703125,
      0.0006103515625,
      0.00030517578125,
      0.000152587890625,
      0.0000762939453125,
      0.00003814697265625,
      0.000019073486328125,
      0.0000095367431640625,
      0.00000476837158203125,
      0.00000238418579101563,
      0.00000119209289550781,
      0.000000596046447754,
      0.000000298023223877,
      0.0000001490116119385,
      0.000000074505805969,
      0.000000037252902985,
      0.000000018626451492,
      0.000000009313225746,
      0.0000000046566128731,
      0.0000000023283064365
    ],
    "iter": 30,
    "xf": [
      0,
      0,
      -1.25,
      -1.875,
      -1.875,
      -1.875,
      -1.953125,
      -1.9921875,
      -1.9921875,
      -1.9921875,
      -1.9970703125,
      -1.99951171875,
      -1.99951171875,
      -1.99951171875,
      -1.99981689453125,
      -1.999969482421875,
      -1.999969482421875,
      -1.999969482421875,
      -1.9999885559082031,
      -1.9999980926513672,
      -1.9999980926513672,
      -1.9999980926513672,
      -1.9999992847442627,
      -1.9999998807907104,
      -1.9999998807907104,
      -1.9999998807907104,
      -1.9999999552965164,
      -1.9999999925494194,
      -1.9999999925494194,
      -1.9999999925494194
    ],
    "xi": [
      -5,
      -2.5,
      -2.5,
      -2.5,
      -2.1875,
      -2.03125,
      -2.03125,
      -2.03125,
      -2.01171875,
      -2.001953125,
      -2.001953125,
      -2.001953125,
      -2.000732421875,
      -2.0001220703125,
      -2.0001220703125,
      -2.0001220703125,
      -2.0000457763671875,
      -2.0000076293945313,
      -2.0000076293945313,
      -2.0000076293945313,
      -2.000002861022949,
      -2.000000476837158,
      -2.000000476837158,
      -2.000000476837158,
      -2.0000001788139343,
      -2.0000000298023224,
      -2.0000000298023224,
      -2.0000000298023224,
      -2.000000011175871,
      -2.000000001862645
    ],
    "ym": [
      -0.5,
      0.75,
      0.125,
      -0.1875,
      -0.03125,
      0.046875,
      0.0078125,
      -0.01171875,
      -0.001953125,
      0.0029296875,
      0.00048828125,
      -0.000732421875,
      -0.0001220703125,
      0.00018310546875,
      0.000030517578125,
      -0.0000457763671875,
      -0.00000762939453125,
      0.000011444091796875,
      0.0000019073486328125,
      -0.00000286102294921875,
      -0.00000047683715820,
      0.000000715255737305,
      0.0000001192092895508,
      -0.0000001788139343262,
      -0.0000000298023223877,
      0.000000044703483582,
      0.000000007450580597,
      -0.0000000111758708954,
      -0.000000001862645149,
      0.0000000027939677238
    ]
  },
  "xm": -1.9999999972060323
}