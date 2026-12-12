# Código

La PPS fue de documentación mecánica, así que no se desarrolló software propio. Esta carpeta tiene el programa que usa la empresa para operar la máquina.

## 9MR300-M0-Telecentro.ngc

Programa en código G para perforar los postes de Telecentro. Pasos:

1. Lleva el eje Z a la posición segura, carga la herramienta y enciende el husillo (2150 rpm) y el refrigerante.
2. Con el poste en A = 0°, hace cuatro agujeros con ciclo de taladrado G81 en X = 50, 550, 1050 y 1550 mm.
3. Gira el poste a A = 180° y repite los cuatro agujeros del lado opuesto.
4. Vuelve a A = 0° y hace un agujero más en X = 7600 mm.
5. Gira el poste a A = -90°, lleva el carro a X = 0 y se detiene (M0) con el mensaje "REALIZE EL AGUJERO MANUALMENTE".
6. Al continuar, vuelve el poste a A = 0° y termina el programa (M30).

El programa muestra el uso del cuarto eje (A): el poste se gira entre series de perforaciones para hacer agujeros en distintas caras sin desmontarlo.
