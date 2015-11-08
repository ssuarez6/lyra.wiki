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
Todos los métodos poseen una estructura de salida estándar, si embargo sus parámetros de salida pueden cambiar.

## Ejemplos
Para el envío de datos se utilizó la extensión de Chrome **Postman**

* Bisección:
![](https://copy.com/GT7gVfEtQLaEk2Mp)



