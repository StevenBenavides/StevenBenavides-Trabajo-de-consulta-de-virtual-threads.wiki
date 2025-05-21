Welcome to the StevenBenavides-Trabajo-de-consulta-de-virtual-threads wiki!

# Java Virtual Threads
## Introducción a los Virtual Threads en Java

Este trabajo de consulta tiene como objetivo general explorar y profundizar el modelo de virtual threads introducido en Java, comprendiendo su arquitectura, beneficios, limitaciones y reflexionando su evolución futura.

1. ¿Qué son los Virtual Threads?

Imagina que quieres realizar muchas tareas al mismo tiempo en un programa Java. Tradicionalmente, Java usa "hilos" (threads) para esto. Piensa en cada hilo como un obrero que realiza una tarea. Los "hilos tradicionales" son como obreros que necesitan muchos recursos (espacio en la memoria y atención del sistema operativo). Esto significa que solo puedes tener un número limitado de obreros (10,000 hilos tradicionales gestionados por el OS) antes de que tu programa se vuelva lento o se quede sin recursos.

Los "Virtual Threads" son una nueva forma de manejar estas tareas. Son como "obreros muy ligeros" que casi no necesitan recursos (Low MB). Esto permite que puedas tener muchísimos más obreros sin que tu programa se ralentice. La idea principal es que los Virtual Threads permiten una gran escalabilidad, lo que significa que tu programa puede manejar muchas más tareas concurrentemente.

2. Conceptos Fundamentales:

Carrier Threads vs. Virtual Threads:

* Carrier Threads (Hilos Portadores): 
Piensa en estos como los "obreros pesados" o "máquinas" que el sistema operativo (OS) conoce y gestiona directamente. Son pocos en número y son los que realmente ejecutan el trabajo. Un Carrier Thread puede ejecutar muchos Virtual Threads.

* Virtual Threads (Hilos Virtuales): 
Estos son los "obreros ligeros" que mencionamos. No son gestionados directamente por el sistema operativo. En su lugar, son "montados" por los Carrier Threads. Un solo Carrier Thread puede ejecutar muchos Virtual Threads, cambiando rápidamente entre ellos cuando un Virtual Thread necesita esperar algo (como una respuesta de la red). Esto es clave para su eficiencia: cuando un Virtual Thread se bloquea (espera), el Carrier Thread puede pasar a ejecutar otro Virtual Thread en lugar de quedarse inactivo.

Bloqueo y Escalabilidad:

* Bloqueo: En la programación, "bloqueo" significa que un hilo se detiene y espera a que algo suceda (por ejemplo, que lleguen datos de una base de datos o de internet). Con los hilos tradicionales, si un hilo se bloquea, el recurso que estaba usando (el obrero pesado) se queda inactivo hasta que el bloqueo se resuelve.

* Escalabilidad: Con los Virtual Threads, cuando uno se bloquea, el Carrier Thread que lo estaba ejecutando puede "desmontarlo" y empezar a ejecutar otro Virtual Thread que sí tenga trabajo que hacer. Esto permite que el mismo número de Carrier Threads pueda manejar muchísimos más Virtual T hreads, lo que hace que tu aplicación sea mucho más escalable, es decir, puede manejar un mayor número de tareas concurrentes de forma eficiente.

Cambios o Extensiones para Crear y Gestionar Virtual Threads:

* Java ha simplificado mucho la creación de Virtual Threads. La idea es que puedas crear y manejar Virtual Threads de una manera muy similar a como lo harías con los hilos tradicionales, pero con la ventaja de que son mucho más ligeros. Esto facilita a los desarrolladores la adopción de los Virtual Threads sin tener que reescribir gran parte de su código.

Structured Concurrency (Concurrencia Estructurada):

* Este es un concepto que busca hacer el manejo de tareas concurrentes más fácil y menos propenso a errores. Imagina que tienes una tarea grande que se divide en varias subtareas. Con la concurrencia estructurada, puedes agrupar estas subtareas de tal manera que si una falla, o si la tarea principal se cancela, todas las subtareas relacionadas se manejen de forma coherente. Esto ayuda a evitar problemas como la fuga de recursos y hace que el código concurrente sea más fácil de entender y depurar. Los Virtual Threads se integran muy bien con este concepto para mejorar aún más la gestión de la concurrencia.

3. Análisis de Ventajas y Desventajas:

Ventajas:

* Mayor Escalabilidad: Puedes tener muchísimos más hilos sin que tu programa se ralentice, lo que es ideal para aplicaciones que necesitan manejar muchas conexiones o solicitudes al mismo tiempo (como servidores web).

* Menor Consumo de Recursos: Los Virtual Threads usan muy poca memoria, lo que los hace mucho más eficientes que los hilos tradicionales.

* Simplificación del Código Concurrente: El modelo de programación con Virtual Threads sigue siendo muy parecido al de los hilos tradicionales, lo que facilita la migración y el aprendizaje para los desarrolladores de Java.

* Mejor Rendimiento en Operaciones Bloqueantes: Son ideales para tareas que implican mucha espera (como llamadas a bases de datos, APIs externas o redes) porque el Carrier Thread puede cambiar a otro Virtual Thread mientras uno espera.

Desventajas:

* No Reemplazan Hilos Tradicionales para Tareas Intensivas en CPU: Si tu tarea es pura computación y no implica esperas, los Virtual Threads no ofrecerán una ventaja significativa sobre los hilos tradicionales, ya que el cuello de botella sería el procesador, no los recursos del hilo.

* Debugging Potencialmente Más Complejo: Aunque Java está trabajando en herramientas, depurar un programa con miles de Virtual Threads podría ser más complicado en escenarios complejos.

* Curva de Aprendizaje para Conceptos Avanzados: Si bien la creación básica es sencilla, entender completamente cómo optimizar y depurar aplicaciones con Virtual Threads y structured concurrency puede requerir un poco de aprendizaje adicional.

4. Escenarios Ideales para el Uso de Virtual Threads:

Los Virtual Threads son perfectos para aplicaciones que manejan una gran cantidad de operaciones de entrada/salida (I/O) y que suelen bloquearse mientras esperan respuestas. Algunos ejemplos:

* Servidores Web y APIs REST: Para manejar miles o millones de solicitudes simultáneas de clientes, donde cada solicitud puede implicar esperar una base de datos o un servicio externo.

* Aplicaciones de Microservicios: Donde los servicios se comunican entre sí a través de la red, y estas llamadas pueden ser bloqueantes.

5. Opinión Personal sobre el Futuro de la Propuesta:

En mi opinión, con los Virtual Threads, Java permite a los desarrolladores escribir código concurrente de una manera más tradicional y secuencial, pero con los beneficios de escalabilidad de los modelos asíncronos. Esto democratizará la capacidad de construir sistemas de alto rendimiento y facilitará a muchos desarrolladores la creación de aplicaciones más eficientes sin una curva de aprendizaje pronunciada.

### Fuentes Bibliograficas

https://medium.com/@disciullovincenzo/understanding-java-threads-traditional-vs-virtual-threads-4cd89264b27b 

https://blog.kairosds.com/hilos-virtuales-vs-hilos-tradicionales-un-analisis-de-rendimiento-en-java-21/

Nota: Se uso la IA Gemini para analizar las fuentes y hacer las preguntas correspondientes para una mejor comprensión de la información.
