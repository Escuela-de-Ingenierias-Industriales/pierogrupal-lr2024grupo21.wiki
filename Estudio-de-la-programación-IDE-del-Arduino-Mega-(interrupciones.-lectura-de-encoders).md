**---¿Que son las interrupciones?**
Las interrupciones o “Interruption Service Routine (ISR)” son funciones que permiten a los microcontroladores poder colocar ciertas acciones como prioritarias, las cuales van a detener cualquier cosa que este haciendo el microcontrolador y realizarlo.

**---Eso mismo lo podríamos hacer con una función que chequee todo el rato la entrada, sin embargo, ¿Qué hay de diferente con las interrupciones? ¿Cuál es la ventaja? ¿Ejemplo?**

"La unión entre la lectura de encoders y las interrupciones es que gracias a ellas podemos realizar la lectura de los datos proporcionados por el encoder"
La ventaja de las interrupciones es que no debemos estar constantemente mirando la entrada para ver si ha cambiado o no ya que podemos perder la información debido a que se realiza una variación en la entrada tan rápida que ocurre en la fracción de tiempo en la que no estamos mirándolo y por lo tanto perdiendo información.

**--- ¿Cómo se realiza una interrupción en arduino? Sintaxis**

attachInterrupt(digitalPinToInterrupt(pin), ISR, mode);
digitalPinToInterrupt es más limpio debido a que permite más claridad a la hora de cambios en el código.

**--- ¿Qué eventos pueden generar una interrupción?**

Arduino es capaz de detectar los siguientes eventos.

RISING, ocurre en el flanco de subida de LOW a HIGH
FALLING, ocurre en el flanco de bajada de HIGH a LOW
CHANGING, ocurre cuando el pin cambia de estado (rising + falling)
LOW, se ejecuta continuamente mientras está en estado LOW

**--- Para nuestra placa de desarrollo, ¿Qué pines podemos usar a la hora de realizar interrupciones?**

El Arduino Mega dispone de 6 interrupciones, en los pines 2, 3, 21, 20, 19 y 18 respectivamente. Arduino Due dispone de interrupciones en todos sus pines.

**--- ¿Cómo debería ser una interrupción? ¿Qué tipo de tareas deberíamos hacer?**

Al diseñar una ISR debemos mantener el menor tiempo de ejecución posible, dado que mientras se esté ejecutando el bucle principal y todo el resto de funciones se encuentran detenidas.
No empleéis en una ISR un proceso que consuma tiempo. Esto incluye cálculos complejos, comunicación (serial, I2C y SPI) y, en la medida de lo posible, cambio de entradas o salidas tanto digitales como analógicas.

**--- ¿Cómo se realiza la lectura de un encoder?**

Para leer el encóder conectaremos los pines 2 y 3 del Arduino a los canales A y B del encóder. Estos pines disponen de una interrupción asociada que utilizaremos para invocar a funciones que incrementarán o decrementarán un valor que nos indicará la posición del motor. (Este es un ejemplo para el Arduino UNO, sin embargo, serían los mismos pines para el Arduino mega)

**---¿Cómo podríamos saber en qué dirección está girando el motor?**
 
Como se puede ver en la imagen, las señales en cuadratura de los canales A y B están desfasadas. Este desfase nos sirve para saber en qué dirección está girando el motor.
Fijémonos en la figura de arriba, cuando el motor gira en dirección de las agujas del reloj. Cuando el canal A cambia de 0 a 1, el canal B vale 0 y cuando lo hace de 0 a 1 siempre vale 1. 

**--- ¿Cómo evitar inicializaciones incorrectas de interrupciones?**

Las señales digitales no son perfectas y suelen tener ruido. Sobre todo ese ruido se produce cuando hay un cambio en la señal (en nuestro caso cada vez que los canales cambian de estado). Por ello es imprescindible poner un temporizador que evite que procesemos en nuestras interrupciones los rebotes causados por la señal. Por ello utilizaremos la función micros, para no procesar interrupciones durante unos pocos microsegundos después de producirse el cambio.

**--- Otras funcionas interesantes para la gestión de interrupciones son:**

DetachInterrupt(interrupt), anula la interrupción.
NoInterrupts(), desactiva la ejecución de interrupciones hasta nueva orden (equivale a cli())
Interrupts(), reactiva las interrupciones (equivale a sei())