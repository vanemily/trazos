Teniendo un código: 

```python
student_list1 = ['tim', 'drake', 'ashish', 'shubham']
student_list2 = ['andrew', 'cris', 'harshit', 'lary', 'shubham']

def checkStudent(student_list1):
	for student in student_list1:
		if student == 'shubham':
			print('Available')

```

Para este ejemplo debemos de analizar el número de operaciones y el número de entradas (inputs)

En este ejemplo: 
	- Número de elementos: 4
	- Número de operaciones: 1 (la comparación) por cada elemento
	- En total tenemos 4 operaciones (depende del número de entradas)
	- Si agregamos más estudiantes y si el estudiante que queremos es el segundo, aún así se seguirá ejecutando hasta que termine toda la lista

Este patrón que sigue es  <mark style="background: #FF5582A6;"> lineal </mark>  Entonces es complejidad **Big O(n)** en donde **n** es el número de elementos

> Si el número de operaciones es igual al número de entradas, estamos teniendo un camino lineal: Big(O)

Este es patrón común en Loops