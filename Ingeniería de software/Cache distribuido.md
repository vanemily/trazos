Es un sistema donde los datos se reparte entre varios nodos o servidores, de manera que todos trabajan juntos como **una sola memoria compartida**

### - Partitioned (Particionado)
Cada nodo guarda una parte distinta del cache

- Nodo A → guarda mensajes del cliente 1 al 1000
- Nodo B → guarda mensajes del cliente del 1001 al 2000
- Nodo C → guarda mensajes del cliente del 2001 al 3000

Ningún nodo tiene toda la información, solo su porción (particion). Lo que permite:

- El cache crezca **linealmente** (más nodos = más memoria total)
- Operaciones más rápidas ("Single hop"): Cuando buscas una clave, solo vas al nodo dueño de esa clave

### - Load-balanced  (balanceador de carga)
Como los datos se reparten equitativamente entre nodos, **cada nodo maneja una carga similar**

- Ningún servidor se sobrecarga.
- Se aprovecha mejor el CPU y la memoria del cluster
- Si se agrega un nodo nuevo, parte de las claves se redistribuyen hacia él,. 

Si tenías dos nodos y se agrega un tercero, cada uno tendrá ahora aprox 1/3 del caché.

### - Location Transparency (Transparencia de ubicación)
Como desarrollador no te importa en qué nodo esta el dato. Tú usas la misma API (`get/put/delete`) y el sistema se encarga de encontrarlo.


### - Failover (Tolerancia a fallos)
Si un nodo se cae, no se pieden los datos, porque el sistema mantiene copias (backups) en otros nodos. 