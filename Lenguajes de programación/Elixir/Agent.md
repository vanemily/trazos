- Facilita una abstracción de [[Procesos]] 
- Mantiene un valor en memoria.

### Crear un nuevo proceso
```elixir
{:ok, pid} = Agent.start(fn -> [] end)
```
