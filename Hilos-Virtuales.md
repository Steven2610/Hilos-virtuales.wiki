
# Hilos Virtuales: Una Nueva Era en la Concurrencia
Los hilos virtuales (Virtual Threads o Fibers en otros contextos) son una abstracción de concurrencia ligera que busca resolver las limitaciones de escalabilidad de los hilos tradicionales (también conocidos como hilos de plataforma o "platform threads") en aplicaciones de alta concurrencia, especialmente aquellas que realizan muchas operaciones de entrada/salida (E/S) bloqueantes.

## 1. Hilos Tradicionales (Hilos de Plataforma)
Antes de entender los hilos virtuales, es fundamental comprender cómo funcionan los hilos tradicionales:

Mapeo 1:1 con hilos del sistema operativo: Un hilo tradicional en un lenguaje de programación (como Java antes de los hilos virtuales) se mapea directamente a un hilo del sistema operativo (SO). Esto significa que cada hilo que creas en tu aplicación consume recursos del SO.
Costosos en recursos: Los hilos del SO son relativamente "pesados". Crear y gestionar un gran número de ellos consume mucha memoria (cada hilo tiene su propia pila de memoria) y CPU (debido al cambio de contexto).

Problemas de escalabilidad: Cuando una aplicación necesita manejar miles o millones de solicitudes concurrentes (común en servidores web o microservicios), la creación de un hilo del SO por cada solicitud se convierte rápidamente en un cuello de botella. El SO no puede gestionar eficientemente tantos hilos, lo que lleva a un bajo rendimiento y problemas de "sobrecarga" (overhead).

Bloqueo de E/S: El mayor problema es el bloqueo en operaciones de E/S. Cuando un hilo tradicional realiza una operación de E/S (como leer de una base de datos, llamar a un servicio externo o escribir en un archivo), se bloquea y no puede hacer nada más hasta que la operación se completa. Durante este tiempo, el hilo del SO asociado está inactivo y no puede ser utilizado por otra tarea, desperdiciando recursos valiosos.

## 2. ¿Qué son los Hilos Virtuales?
Los hilos virtuales son hilos ligeros que no están directamente atados a un hilo de plataforma del sistema operativo. Son gestionados por el propio runtime del lenguaje (por ejemplo, la JVM en Java) y no por el kernel del SO.

Relación con hilos de plataforma: En lugar de un mapeo 1:1, los hilos virtuales se "montan" en un pequeño número de hilos de plataforma (también llamados "carrier threads" o hilos transportadores) para su ejecución. Un hilo de plataforma puede ejecutar múltiples hilos virtuales en diferentes momentos.
Programación cooperativa (aproximada): A diferencia de los hilos de plataforma que son desalojados por el planificador del SO, los hilos virtuales "ceden" voluntariamente el control (o son "desmontados") cuando encuentran una operación bloqueante.

## 3. ¿Cómo Funcionan los Hilos Virtuales?
El proceso de ejecución de un hilo virtual es el siguiente:

Creación: Se crea un hilo virtual. Esto es extremadamente rápido y barato en términos de recursos, ya que solo consume una pequeña cantidad de memoria (pila de memoria).

Montaje (Mounting): Cuando un hilo virtual necesita ejecutarse, se "monta" en un hilo de plataforma disponible. El hilo de plataforma comienza a ejecutar el código del hilo virtual.

Operación de Bloqueo (E/S): Si el hilo virtual encuentra una operación de E/S que lo bloquearía (por ejemplo, una llamada a una base de datos, una operación de red o un Thread.sleep()), el runtime lo "desmonta" del hilo de plataforma.

Liberación del Hilo de Plataforma: El hilo de plataforma queda libre y puede tomar la siguiente tarea de la cola (otro hilo virtual) y comenzar a ejecutarla. El hilo virtual "desmontado" no consume un hilo de plataforma mientras está esperando la respuesta de la operación de E/S.

Reanudación: Una vez que la operación de E/S del hilo virtual original se completa, el runtime lo vuelve a "montar" en un hilo de plataforma disponible para que continúe su ejecución desde donde lo dejó.

Este mecanismo permite que un pequeño número de hilos de plataforma manejen un número extremadamente grande de hilos virtuales, maximizando el uso de los recursos del sistema y mejorando la escalabilidad.

## 4. Ventajas de los Hilos Virtuales
Escalabilidad masiva: La ventaja más significativa. Permiten que las aplicaciones manejen millones de solicitudes concurrentes con un número limitado de hilos de plataforma, superando las limitaciones de los hilos tradicionales. Esto es ideal para aplicaciones de alta concurrencia, como servidores web, APIs y microservicios, donde las operaciones de E/S son frecuentes.
Programación síncrona simple: Los hilos virtuales permiten escribir código concurrente de manera síncrona y secuencial, eliminando la complejidad de la programación asíncrona basada en callbacks, Futures o reactiva. Esto mejora la legibilidad y el mantenimiento del código.
Menor sobrecarga (overhead): La creación, gestión y cambio de contexto de los hilos virtuales son mucho más ligeros y rápidos que los de los hilos de plataforma.

Mejor utilización de la CPU: Al liberar hilos de plataforma durante operaciones bloqueantes, la CPU puede ser utilizada por otros hilos virtuales, lo que lleva a una mejor utilización de los recursos del sistema.
Debugging y profiling simplificados: Al mantener el modelo de programación síncrona, el debugging y el profiling de aplicaciones concurrentes se vuelven más sencillos.

Integración con el ecosistema existente: En Java, por ejemplo, los hilos virtuales se integran perfectamente con las APIs existentes de java.lang.Thread, lo que facilita la migración de código.


## 5. Desventajas y Consideraciones
No reemplazan a la programación asíncrona para todos los casos: Aunque simplifican muchas situaciones, no son una bala de plata. Para tareas intensivas en CPU que no involucran E/S bloqueante, los hilos de plataforma siguen siendo eficientes.

"Pinning" (Anclaje): Es un problema cuando un hilo virtual se "ancla" a un hilo de plataforma y no puede ser desmontado. Esto ocurre típicamente cuando se utilizan bloques synchronized (monitores intrínsecos de Java) o código nativo durante una operación de E/S bloqueante. Si el código dentro de un bloque synchronized realiza una operación de E/S bloqueante, el hilo virtual no puede ceder el hilo de plataforma, lo que anula los beneficios de escalabilidad. Es crucial estar al tanto de esto y, si es posible, evitar bloques synchronized en rutas críticas de E/S, o usar alternativas como ReentrantLock o StampedLock.

Mayor consumo de memoria en la pila (Stack Depth): Aunque la pila de un hilo virtual es pequeña inicialmente, puede crecer si la cadena de llamadas de la aplicación es muy profunda.

Curva de aprendizaje para detectar problemas: Aunque la idea es simplificar, entender los casos de "pinning" y cómo optimizar el uso de hilos virtuales puede requerir un poco de aprendizaje.

No son adecuados para tareas intensivas en CPU: Si tu aplicación tiene tareas que requieren un uso continuo de la CPU (cálculos matemáticos complejos, procesamiento de imágenes, etc.), los hilos virtuales no ofrecen una ventaja significativa, ya que no hay operaciones de E/S para "desmontar" el hilo. En estos casos, los hilos de plataforma tradicionales (o incluso una arquitectura de procesamiento de eventos en lotes) podrían ser más apropiados.

## 6. Casos de Uso Comunes
Los hilos virtuales son particularmente útiles en escenarios donde la concurrencia es alta y la mayoría de las operaciones son E/S-bound (limitadas por E/S):

Servidores web y API Gateway: Manejar miles o millones de solicitudes HTTP concurrentes, donde cada solicitud implica llamadas a bases de datos, microservicios u otras APIs.

Microservicios: Mejorar la escalabilidad y el rendimiento de los microservicios que interactúan constantemente con otros servicios y bases de datos.
Aplicaciones de procesamiento de datos en tiempo real: Donde se reciben y procesan muchos eventos de forma concurrente, con esperas por la disponibilidad de datos.

Aplicaciones de bases de datos: Optimizar la gestión de conexiones y consultas concurrentes a bases de datos.
Cualquier aplicación con muchas operaciones de E/S bloqueantes.

## 7. Hilos Virtuales en Java (Proyecto Loom)

Java ha liderado la implementación de hilos virtuales a través del Proyecto Loom. A partir de Java 19 (como característica de vista previa) y completamente en Java 21, los hilos virtuales son una realidad en la JVM.

Creación simple: Thread.ofVirtual().start(runnable) o Executors.newVirtualThreadPerTaskExecutor().
Compatibilidad: La mayoría de las APIs de java.lang.Thread existentes funcionan sin cambios con hilos virtuales, facilitando la adopción.
Herramientas de monitoreo: La JVM ofrece flags (como -Djdk.tracePinnedThreads=full) para detectar casos de "pinning", lo que es crucial para el debugging y la optimización.

![image](https://github.com/user-attachments/assets/6f68dafd-2756-4b81-a047-1722e1dd51c1)

5. ¿Cuándo NO Usar Hilos Virtuales?
Reiterando y profundizando:

CPU-bound tasks: Si tu tarea implica un uso intensivo de la CPU (cálculos matemáticos complejos, compresión de datos, procesamiento de video), un hilo virtual no "cederá" su hilo de plataforma, lo que resultaría en el mismo comportamiento que un hilo tradicional. En estos casos, sigue siendo mejor usar un número limitado de hilos de plataforma (quizás igual al número de núcleos de la CPU) y un thread pool.

Problemas de "Pinning" persistentes: Si tu código se ve obligado a usar synchronized con E/S bloqueante o bibliotecas nativas que no son compatibles con hilos virtuales y no puedes refactorizar, entonces los hilos virtuales podrían no ofrecer beneficios en esas secciones críticas.

Monitoreo y herramientas no adaptadas: En un entorno de producción, si tus herramientas de monitoreo no están preparadas para hilos virtuales, podrías tener puntos ciegos.


# estructuras de concurrencia
Las estructuras de concurrencia en Java permiten ejecutar múltiples tareas simultáneamente, mejorando el rendimiento y la eficiencia de las aplicaciones. Aquí tienes algunas de las más utilizadas:

Principales estructuras de concurrencia en Java
Multithreading 🧵

Uso de múltiples hilos dentro de un proceso.

Cada hilo se ejecuta de manera independiente.

Se gestiona con la clase Thread o ExecutorService.

Actor Model

Comunicación entre entidades independientes mediante mensajes.

Evita el uso de bloqueos y sincronización manual.

Implementado en frameworks como Akka.

Fork/Join Framework

Divide tareas grandes en subtareas más pequeñas que pueden ejecutarse en paralelo.

Utiliza el patrón divide y vencerás.

Se gestiona con ForkJoinPool.

Semáforos y Locks

Controlan el acceso a recursos compartidos.

Semaphore limita el número de hilos que pueden acceder a un recurso.

ReentrantLock ofrece más control que synchronized.

Colas Concurrentes

Permiten la comunicación segura entre hilos.

Ejemplos: ConcurrentLinkedQueue, BlockingQueue.

Hilos Virtuales 🏎️

Introducidos en Java 21.

Permiten ejecutar millones de hilos sin sobrecargar el sistema operativo.

Se crean con Thread.startVirtualThread().
