
## Requisitos:
- Go 

```sh
Brew install go
```

- RabbitMQ (opicional)
- PostgreSQL (Opcional)
	-Es necesario crear un usuario con contraseña y la base de datos wuzapi 

```
	CREATE USER wuzapi WITH PASSWORD 'wuzapi';
```

```
	CREATE DATABASE wuzapi OWNER wuzapi;
```

## Instalación:

Para compilar el proyecto: 

```
go build .
```

```
./wuzapi -logtype=console -color=true
```


```
ngrok http 4001
```
