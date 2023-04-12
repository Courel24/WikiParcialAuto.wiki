# Equipo
## Gabriel Beltrán, Susana Pérez y Jessica Albarracín

# Problemática
Fruver 1A S.A. tiene la necesidad de automatizar el proceso de las bandas de mandarinas para mejorar su producción, requiere que el llenado de cajas con un número de hasta 50 mandarinas y una producción diaria de 100 cajas, para lograr esta meta es necesario implementar un proceso de control y automatización.

# Requerimientos
1. Automatizar el proceso con el uso de PLC, sensores y actuadores
2. Iniciar y detener el proceso haciendo uso de interruptores físicos
3. Indicador funcionamiento mediante luz piloto
4. HMI que proporcione en tiempo real los estados del proceso
5. Prototipo funcional físico

# Ideación y planteamiento en Codesys

Se propone un MPV en el que se evidencie el movimiento de las bandas de mandarinas y de cajas para el proceso automatizado. Para la creación del prototipo se propone el uso de Codesys como herramienta de simulación y programación del lenguaje Ladder. Se hace la implementación a partir de los distintos segmentos como se ve evidenciado a continuación en el que se explica puntualmente cada uno de ellos en el siguente pdf.

[Documentación Codesys Proyecto](https://drive.google.com/file/d/1vTY50BmqokVdMcysf94y17lFWu_Eu6__/view?usp=sharing)

En el anterior documento se evidencia la implementación en Ladder en Codesys, que consta de dos partes principales.
1. La parte inicial del código hace referencia al proceso que se quiere automatizar, es decir, el conteo de las naranjas para proceder a las cajas y finalmente terminar con un determinado número

Para ello, se hacen uso de Timers y Contadores.

Cuyas funciones se describen a continuación:
* Timers: El uso de los timers se relaciona directamente con el tiempo en que se demora una mandarina en recorrer la banda, el tiempo de lectura del sensor infrarrojo y así mismo simula la luz piloto y el tiempo en que aparece una nueva mandarina. Por el lado de las cajas también controlan el tiempo de movimiento de la segunda banda.
* Contadores: El uso de los contadores se hace principalmente para el conteo de las mandarinas para llegar al número deseado, en este caso 5 mandarinas ya que se ve reflejado en decenas pero se ajusta a las necesidades del usuario. Adicionalmente a las cajas incluso con contador total de cajas para la finalización del turno.

Ahora bien en esta parte inicial y como factor determinante se hace uso de luces piloto para la representación del buen funcionamiento y los pulsadores correspondientes a un inicio y un alto en el sistema. El buen funcionamiento se refleja con luz verde, el alto con luz roja y el paso de las mandarinas por el sensor infrarrojo se ve con un piloto naranja que titila cada vez que pasa una mandarina por el sistema (Con el uso de un timer en Codesys).

2. En segunda instancia y como parte adicional en el código se hace referencia a toda la parte visual y de animación en el que el usuario ve por medio del HMI el proceso de movimiento de las mandarinas en las cajas, así mismo se hace uso de timers y contadores que permiten la correcta visualización de los elementos del proceso, por medio de timers adicionales que actuan como flancos para activar el contador y se mueva correctamente la animación. Respecto a la visualización en el siguiente video se ve claramente el funcionamiento.

***

![diagAct](https://user-images.githubusercontent.com/68252500/231398639-43e04071-d262-4ee8-992f-f403cc6826a4.png)

> Figura 1. Diagrama de Actividades

***

En la figura 1, se evidencia el diagrama de actividades del proceso automatizado en el que se enuncian claramente los pasos que sigue el proceso para culminar el fin de turno exitosamente.

[Video Funcionamiento HMI](https://vimeo.com/manage/videos/816791641/privacy)

Finalmente se hace énfasis que en la visualización de Codesys se tiene en cuenta tiempos ideales de colocar una mandarina en un entorno ideal.

***

![HMI](https://user-images.githubusercontent.com/68252500/231368907-18ffc496-bac0-456f-af04-5a8dc34212bb.JPG)


> Figura 2. HMI Codesys

***
En la figura 2 se muestra el HMI implementado en codesys en el que se ve el proceso de manera clara y el funcionamiento tal como se ve en el video referenciado anteriormente
# Circuito

![circ](https://user-images.githubusercontent.com/68252500/231512736-b8115067-b066-4ed9-b36c-9c017334136f.jpeg)
> Figura 3. Circuito

En la figura 3, se representa el montaje físico de los elementos al arduino

***

# Montaje

Para el montaje se debe tener encuenta que en el primer requisito se especifica el uso de PLC, por lo que el Arduino va a actuar como PLC y el código de Codesys se tradujo para OpenPLC para su correcto funcionamiento. Las mayores diferencias radican en que para montar en físico se debe tener en cuenta los sensores y actuadores que se van a implementar.

El montaje originalmente se realizó haciendo uso de motores paso a paso y su control ULN2003, se realizó una prueba previa haciendo uso de código en C para comprobar la veracidad de los componentes y el funcionamiento del conjunto siendo exitoso con un movimiento totalmente controlado de las bandas de mandarinas y cajas, sin embargo, debido a las limitaciones de openPLC (salidas digitales disponibles) ya que el openPLC no puede acceder a todos los recursos del arduino fue necesario realizar un cambio a motorreductores asi como cambiar el codigo a Ladder posterior a estos cambios la maqueta no fue funcional.


## Implementos

Se hace uso de sensor infrarrojo FC-03 para la detección de las mandarinas que llegan al final de la banda, cuya función principal radica en el conteo de mandarinas para la precisión requerida, para el conteo de las mandarinas y como luz indicadora se puede ver en el sensor cuando se enciende la luz verde propia del sensor 

Se hace uso de motores como actuadores para el movimiento de las bandas. 
* Motorreductor que cuenta con un mecanismo para girar más despacio haciendolo ideal para la banda transportadora de mandarinas
actuadores entradas boton start reset y pilotos led

Además de eso se hace uso de las luces piloto
* Luz verde que indica el buen funcionamiento del sistema
* Luz roja indica que el sistema se ha detenido

Por ende y teniendo en cuenta los implementos base nombrados anteriormente se tiene en cuenta al crear el archivo de openPLC. 




Adicionalmente para el montaje físico se hace uso de madera, balso, silicona, estaño, cautín, tubo PVC, cinta elástica, jumpers, cartón, entre otros.

A continuación se evidencia el proceso de montaje físico del proyecto



***

![banda](https://user-images.githubusercontent.com/68252500/231401929-872f938c-8dd1-4379-b091-58dc3ada73c3.JPG)
> Figura 4. Banda de movimiento

***
En la figura 4 se ve la implementación para las bandas de movimiento de las mandarinas y las cajas, cuentan con un mecanismo para rodar el cual se logró  con el uso de PVC, cartón, palos de balso y madera como base para sostenerse además de la banda elástica central

***

![luz](https://user-images.githubusercontent.com/68252500/231403252-696c6b2d-1706-4b70-a2a5-e43ba90800b5.JPG)
> Figura 5. Luces

***
En la figura 5 se denotan las luces que hacen referencia al buen funcionamiento del sistema con la luz verde y la luz roja para indicar que el sistema se detiene

***

![montaje1](https://user-images.githubusercontent.com/68252500/231405129-d280c3ac-a66f-4c62-a598-14f6240de34a.JPG)
> Figura 6. Modelo Maqueta

***
En la Figura 6 se evidencia el montaje de la maqueta con las bandas de mandarinas y de cajas, además de la implementación de pulsadores como botones de inicio y detenerse y las mandarinas que se representan con los pimpones

***

![f33](https://user-images.githubusercontent.com/68252500/231430290-d1edcaf7-beaa-41e8-b2e2-b9e4aa65e417.JPG)

> Figura 7. Implementación sensor infrarrojo

***
En la figura 7 se evidencia el funcionamiento del sensor infrarrojo al pasar el pimpon que representa la naranja para el pertinente conteo

***

![maqueta](https://user-images.githubusercontent.com/68252500/231447564-804a5ac8-ed9b-4d7e-a089-9cdfbb4daa51.JPG)
> Figura 8. Maqueta

***
En la figura 8 se ve el modelo final de la maqueta con la adición de los motorreductores y la unión de todos los elementos faltantes para así hacer la diferenciación entre la banda de mandarinas y la banda de cajas permitiendo así demostrar el proceso automatizado.

# Conclusión
Finalmente se concluye que la solución planteada para la resolución del problema es adecuada y cumple con los requisitos planteados, sin embargo, debido a la necesidad de usar openPLC y Arduino no se llega a la solución más óptima. Cómo se vio en el Codesys y la animación planteada en el HMI la lógica cumple con estos aspectos y de ser implementada Fruver 1A S.A. tendría un sistema automatizado de mandarinas

# Referencias
[1] 1.5 installing openplc runtime on microcontrollers Página inicial. Available at: https://openplcproject.com/docs/installing-openplc-runtime-on-arduino-and-other-platforms/ (Accessed: April 10, 2023). 

[2] CODESYS online help. [Online]. Available: https://help.codesys.com/webapp/_visu_f_core_visualization;product=core_visualization;version=3.5.17.0. (Accessed: April 10, 2023). 