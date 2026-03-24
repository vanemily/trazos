No podemos medir el **tiempo** en **segundos** ni **minutos** ya que no podemos depender del reloj de nuestro sistema pues éste depende de nuestro hardware, es decir, de la RAM que tenemos disponible y otros factores, eso hace que si corremos el mismo [[Algoritmo]] en diferentes máquinas, obtendremos diferentes tiempos

Por eso es necesario contar con una medida de rendimiento para nuestro programa en términos de tiempo y espacio.

<mark style="background: #FFB8EBA6;"> ¿Qué es? </mark>
Es un tipo de lenguaje en el que hablaremos sobre cuanto <mark style="background: #FFB86CA6;">tiempo</mark> toma una función o algoritmo ejecutarse.  
- No depende del tiempo, **depende de cuantos pasos se realizan**
- El principal foco es calcular **la cantidad de trabajo que hacemos o el número de comparaciones que se llevan a cabo.**
- Depende más del código, las comparaciones y las operaciones que del hardware y software

<mark style="background: #FFB8EBA6;"> ¿Cómo se cálcula? </mark>

![[big-o-notation 1.jpg]]


Teniendo un código: 

```python
students = ['tim', 'drake', 'ashish', 'shubham', 'andrew', 'cris', 'harshit', 'lary', 'shubham']  #O(1)

def randomFunction(students):
	first = students[0] #O(1)
	total = 0 #O(1)
	new_list = [] # O(1)
	
	for student in students: 
		total += 1 #O(n)
		new_list.append(student) #O(n)
		
	print(new_list) # O(1)
	return total #O(1)

print(randomFunction(students)) #O(6 + 2n) => O(n)
```

Para cada linea del código vamos contando el número de operaciones y elementos.

- Para las primeras lineas, independientemente del número de elementos, siempre será constante por lo que es <mark style="background: #FFF3A3A6;"> O(1) </mark>
- Dentro del loop tenemos que dependen del número de elementos, si tenemos 3, se hacen 3 operaciones para el `total +=1` por lo que es lineal  <mark style="background: #FFF3A3A6;"> O(n) </mark>
- La complejidad del código es: <mark style="background: #FFF3A3A6;"> O(6 + 2n) </mark>

Simplificar Big O notation

Para simplificar nuestras complejidad, es decir, si tenemos que nuestro código tiene O(6 + 2n) cómo lo simplificamos en caso de que llegaramos a tener más, por ejemplo O(5 + 2n + n2)

Para eso hay reglas:
1. Focus on Scalability (Centrarse en la escalabilidad)
	 Siempre considerar que nuestro **n** -> tiende a infinito independientemente de si nuestro sistema es nuevo y solo tengamos  100 o 200 usuarios. 
2. Considering wirst case scenario (Considera el peor escenario) 
3. Remove all possible constants (remueve todas las posibles constantes
		Es necesario quitar estas constantes O(6 + 2n) -> dejar solo O(n)
4. Considera diferentes variables para diferentes entradas

	Teniendo este código que tiene referencia a [[Big O(n^2)]]
	
```python 
num_list = [1, 2, 3, 4, 5, 6, 7]

def randomFunction(num_list): 
	total = 0 # O(1)
	
	for num1 in num_list:
		for num2 in num_list:
			print(num1, num2)
			total += 1 # O(n^2) : 7^2 = 49 operaciones
			
	return total
	
	print(randomFunction(num_list))
```

	Si consideramos este otro caso: 
	
```python 
num_list = [1, 2, 3, 4, 5, 6, 7]
num_list2 = [5, 6, 7,8, 9]

def randomFunction(num_list, num_list2): 
	total = 0 # O(1)
	
	for num1 in num_list2:
		for num2 in num_list:
			print(num1, num2) # O(n * m)
			total += 1 # O(n * m) : 7^5 = 35 operaciones
			
	return total #O(n)
	
	print(randomFunction(num_list))
```

5. Remueve todos los no-dominantes

```python 
num_list = [1, 2, 3, 4, 5, 6, 7]

def randomFunction(num_list): 
	total = 0 # O(1)
	all_integer = true #O(1)
	
	for num1 in num_list:
		print(num) # O(n)	
	
	for num1 in num_list:
		for num2 in num_list:
			print(num1, num2) # O(n^2)
			total += 1 # O(n^2) 
			
	return total #O(1)
	
	print(randomFunction(num_list)) 
```
- En este ejemplo tenemos que la complejidad de la función es `O(3 + n + 2n^2)`
- Si aplicamos las reglas:
	- Removemos todas las constantes por lo que queda: `O(n + 2n^2`
	- Removemos los no dominantes, en la escala de Big O notation es dominante `n^2` por lo que al aplicar la regla queda así: `O(n^2)` por lo que la complejidad e la función sería: `O(n^2`
	- ¿Por qué es necesario esto? Porque es importante centrarse en los factores que afectaran mayormente la escalabilidad

[[Big O(n)]]
[[Big O(1)]]
[[Big O(n^2)]]


