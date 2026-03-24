### ¿Qué es?

Es un sistema de [[Background Jobs]] (trabajos en segundo plano)

- Persistente:
	- Si el sistema se reinicia, el trabajo no se pierde
	- Una vez que el sistema este en linea, los trabajos se retoman 
	- Esto se logra a través de almacenarlos en una base de datos o en una cola
- Reliable (confiable)
	- Garantiza que **nunca se pierda** un trabajo, incluso si el sistema falla
	- Puede incluir mecanismos como **reintentos automáticos, registro de trabajos fallidos** y **manejo de errores**
- Observable (observable)
	- Permite monitorear la actividad del sistema 
	- Puede incluir metricas, logs, dashboards o herramientas de monitoreo como Prometheus, Grafana

|    **Característica**    | **Cron job tradicional**                                     | **Oban**                                                        |
| :----------------------: | ------------------------------------------------------------ | --------------------------------------------------------------- |
|       Persistencia       | Si el proceso se detiene, el trabajo se pierde               | Los trabajos quedan almacenados en postgreSQL hasta completarse |
|    Manejo de errores     | Si falla, el cron debe volver a ejecutarse manualmente       | Tiene re-intentos automáticos con backoff exponencial           |
|      Escalabilidad       | Ejecuta todo en un solo nodo                                 | Permite realizar tareas en múltiples nodos y procesos           |
|   Registro y monitoreo   | Es dificil rastrear fallos y se necesita herramientas extras | Oban Web permite ver el estado de cada trabajo en tiempo real   |
|       Programación       | Depende del cron del sistema                                 | Puede programarse dinamicamente sin necesidad del cron          |
| Carga de trabajo grandes | Puede bloquear el proceso principal si es muy pesado         | Se pueden dividir en lotes y ejecutar en paralelo               |


