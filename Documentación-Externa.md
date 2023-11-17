# **Documentación Externa Tercer Proyecto Algoritmos y Estructuras de Datos**

## a. Descripción del Problema
Se desea diseñar y programar una aplicación mobile que haga el uso de Carpooling, esta aplicación tiene como objetivo permitir como usuario y como conductor utilizar los servicios de la misma, para brindar o recibir un viaje el cual calcula la ruta mas corta para el mismo utilizando Nodos y el algoritmo de Dijkstra y un servidor para la comunicación de la misma. Todo corriendo en un dispositivo Android.


b. Descripción de las Estructuras de Datos Desarrolladas https://github.com/Joseph1103/TercerProyectoDatos1/wiki/_new
Grafo: El grafo es una estructura de datos que consta de nodos (vértices) y aristas (bordes) que conectan esos nodos. Cada nodo representa un elemento individual y cada arista representa una relación o conexión entre dos nodos. Los grafos se utilizan para modelar una variedad de situaciones, desde representar relaciones en redes sociales hasta la representación de estructuras de datos complejas, en este caso se va a usar la creación del mapa. El tipo de grafo que se va a emplear es uno que no es dirigido ya que en este caso todas las calles se pueden usar para ir de un nodo al otro y vice versa

Servidor: El CarpoolingServer centraliza la lógica del sistema, gestionando el mapa, usuarios, rutas y proporcionando información como el top 5 de conductores con más viajes. Las aplicaciones EmployeeApp y DriverApp actúan como interfaces para mostrar información y ejecutar acciones, utilizando archivos JSON para la comunicación entre elementos y archivos XML para el almacenamiento de datos.

Los apps:

EmployeeApp:
Una aplicación móvil para empleados sin vehículo. Permite el registro, activación del carpooling, visualización en tiempo real del desplazamiento del conductor, calificación de conductores, visualización de información adicional como calificaciones promedio y lista de conductores amigos.

DriverApp:
Una aplicación móvil para empleados conductores. Ofrece registro, agregado de amigos, muestra la ruta y desplazamiento en tiempo real, cálculo de rutas eficientes, estimación de tiempo de llegada, calificación de empleados, y visualización de información adicional como calificaciones promedio y lista de empleados amigos. Ambas aplicaciones se comunican con el servidor central CarpoolingServer mediante archivos JSON y utilizan archivos XML para almacenar datos.
 
c. Descripción de los algoritmos Desarrollados
Dijkstra: El algoritmo de Dijkstra encuentra el camino más corto entre un nodo de origen y todos los demás nodos en un grafo. Comienza asignando distancias infinitas a todos los nodos, establece la distancia del nodo de origen en cero y explora iterativamente los vecinos, actualizando las distancias más cortas. Selecciona el nodo no visitado con la distancia mínima en cada iteración hasta que todos los nodos sean visitados. Al final, proporciona las distancias más cortas y los caminos asociados.