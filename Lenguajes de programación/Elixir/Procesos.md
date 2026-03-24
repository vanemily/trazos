Para crear un proceso recurrente utilizamos la función `spawn`

```elixir
spawn(fn -> IO.puts("Hola desde otro proceso") end)
```

Cada proceso en Elixir puede <mark style="background: #FFB8EBA6;">enviar y recibir mensajes</mark>

#### Enviar mensaje:

``` elixir
send(pid, {:hola, "Vanessa"})
```

#### Recibir un mensaje

```elixir
defmodule Messenger do 
	def listen do 
		receive do 
			{:hola, name} ->
		        IO.puts("Hola, #{name}!")
		        listen() 
		    
		    {:adios, name} ->
			    IO.puts("Adios, #{name}")
			    listen()
			    
			_ ->
				IO.puts("Mensaje desconocido")
				listen()
	end
end
```

```elixir
pid = spawn(fn -> Messenger.listen() end)
```

Este proceso seguirá ejecutandose en segundo plano, recibiendo mensajes.
Lo que hace es un loop, <mark style="background: #FFB8EBA6;">recursión tail-call</mark> para repetir de forma eficiente. 