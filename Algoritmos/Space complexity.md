El espacio de complejidad de un algoritmo representa la cantidad de memoria que se necesita asignar para ejecutar nuestro código.

Usualmente tenemos dos tipo de requerimientos de espacio:
	1. Para almacenar nuestro datos de entrada
	2. Espacio extra que necesitamos para ejecutar nuestro programa :D

```python
def display_cube(items):
	result = pow(items[0], 3) #O(1)
	print(result)
	
items = [2, 3, 4, 5, 6, 7, 10, 15]
display_cube(items)
```

No importa si tenemos muchos elementos, solo necesitaremos un espacio extra.

Otro ejemplo: 

```python
def display_cube(items):
	result = []
	
	for item in items: 
		result.append(pow(item, 3)) # O(n)
	
items = [2, 3, 4, 5, 6, 7, 10, 15]
display_cube(items)
```

Tenemos una complejidad de espacio de `O(n)` ya que si tengo 8 elementos en mi lista, necesitare almacenar 8 elementos extra.