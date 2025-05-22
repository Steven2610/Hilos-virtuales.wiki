# 
#     Trabajo de Consulta: Hilos Virtuales vs Hilos Comunes en Java
## Introducción

El número de hilos disponibles en el sistema es limitado y son costosos de crear y de gestionar, y al utilizarlos tienen que esperar por muchas cosas: que termine una llamada a una API o la obtención de datos desde una base de datos, o se encuentran bloqueados mientras esperan a que terminen otros hilos de los que dependen.

Para solucionar este problema se han intentado diversas cosas, siendo lo más popular el uso de extensiones o frameworks reactivos, como ReactiveX (la original y mítica creada, por cierto, por Microsoft) o Project Reactor, que forma la base de la parte reactiva de otros frameworks como Spring. Pero estas técnicas son complejas y además difíciles de mantener.

En Java 21 se introdujeron los hilos virtuales. Gracias a ellos, es posible ejecutar millones de hilos virtuales utilizando por debajo tan solo unos pocos hilos del sistema operativo.

Es más, ni siquiera es necesario modificar el código Java multihilo que ya tuviésemos. Todo lo que necesitamos es indicarle a nuestro código que debe utilizar hilos virtuales en lugar de hilos nativos.(José Manuel Alarcón el 21 de septiembre de 2023# ## ### )


## Hilos Comunes (Platform Threads)
📌 Definición:
Son hilos clásicos de Java que se mapean directamente a hilos del sistema operativo. Cada hilo Java se traduce en un hilo del SO, lo que implica un alto costo en recursos.

🔍 Características:
Mapeo 1:1 con hilos nativos del SO.

Consumen memoria y CPU significativas.

El cambio de contexto es costoso.

Operaciones bloqueantes (como lectura de archivos o red) bloquean el hilo por completo.

```java
Thread thread = new Thread(() -> {
    System.out.println("Hilo común");
});
thread.start();
```

## Hilos Virtuales (Virtual Threads)
📌 Definición:
Son hilos implementados dentro de la JVM, no mapeados directamente a hilos del sistema operativo. Son mucho más livianos y permiten crear millones de ellos.

🔍 Características:
Programación imperativa simple (igual que con hilos comunes).

Gestionados por la JVM, no por el sistema operativo.

Pueden ser suspendidos sin bloquear recursos del sistema.

Escalables a gran escala (ideal para aplicaciones con miles de conexiones concurrentes).

💡 Ejemplo de uso:
```java
Thread.startVirtualThread(() -> {
    System.out.println("Hilo virtual");
});
```