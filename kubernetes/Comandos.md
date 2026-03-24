## Listar los proyectos

```
gcloud projects list
```


## Obtener los clusters de un proyecto

```
gcloud container clusters list --project <PROJECT_ID>
```

## Conexión Clúster


```
`gcloud container clusters get-credentials <CLUSTER_NAME> --region <REGION> --project <PROJECT_ID>`
```


## Verificar Contextos

```shell
kubectl config get-contexts
```

```bash 
gcloud config configurations list
```

Cambiarme y usar el context
```shell
kubectl config use-context [nomrbe del contexto] 

```


```bash
kubectl config use-context gke_gobravo-sandbox_us-central1_gobravo-sandbox
``` 

### Namespaces

Listar los namespaces
```bash
kubectl get namespaces
``` 

Obtener un namespace specifico
```bash
kubectl get namespace <nombre-del-namespace>
``` 

### Pods

- Obtener pods 
```bash 
kubectl get pods -n default [nombre del namespace]
````

- Ejecutar el pod
```shell


./dealer_umbrella/bin/dealer_umbrella remote
```


- Eliminar pod
- `kubectl -n sandbox delete pod holmes-59dd9ccb77-x5ndw



Reiniciar el secreto
```bash
kubectl -n latasa delete secret holmes-secret
```


```shell
kubectl exec -it resuelve-credito-655d47796-2c6sq -n code-junkies -- sh
```


`/rel/credito/bin/credito remote`

Copiar un archivo temporal al pod: 

```shell
kubectl cp /Users/vanessagarciavazquez/Documents/resuelve-credito/venta_credito.csv \
  -n code-junkies \
  resuelve-credito-6f675d7b66-jz87t:/tmp/venta_credito.csv
```
