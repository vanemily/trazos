Por lo regular esta asociado a for anidados. Tiempo cuadratico. 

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
````

