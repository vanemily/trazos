1. En el archivo `.env` necesitamos tener 3 variables: 
	1. `SEGMENT_API_URL`
	2. `NEXUS_API_URL`
	3. `GOOGLE_`


Ejecutar en Tony: 
```elixir
country = :mx  
system_id = 3  
filters = [country: country, open: true]  
chunk_size = 100
```

```elixir
Credito.Helpers.SegmentationSystems.SegmentationSystemsHelper.process_credit_data_to_segment(%{system_id: system_id, filters: filters}, country, chunk_size)
```

```elixir
type = :payments  
Credito.Helpers.SegmentationSystems.SegmentationSystemsHelper.process_update_data_to_segment(%{system_id: system_id, filters: filters}, type, country, chunk_size)
```

```elixir
type = :activities  
Credito.Helpers.SegmentationSystems.SegmentationSystemsHelper.process_update_data_to_segment(%{system_id: system_id, filters: filters}, type, country, chunk_size)
```

```elixir
type = :promises  
Credito.Helpers.SegmentationSystems.SegmentationSystemsHelper.process_update_data_to_segment(%{system_id: system_id, filters: filters}, type, country, chunk_size)
```

```elixir
type = :grantors  
Credito.Helpers.SegmentationSystems.SegmentationSystemsHelper.process_update_data_to_segment(%{system_id: system_id, filters: filters}, type, country, chunk_size)
```


https://www.reactivemanifesto.org/


Para realizar pruebas de actiones de Segment a Messenger

action = ActionManager.get(3)


alias Segment.SegmentConfigurations.SegmentConfigurationManager

segment_configuration = SegmentConfigurationManager.get(1)

http://localhost:9200/prueba-espana-ac9b1c5d-9442-4a34-b388-edb156cd9ea4/_search

en el body: 
{
  "from": 0,
  "size": 10,
  "_source": false,
  "query": {
    "match_all": {}
  }
}


alias Segment.Elastic.ElasticManager

{:ok, %{"_source" => source}}  = ElasticManager.get_document("prueba-espana-ac9b1c5d-9442-4a34-b388-edb156cd9ea4", 528597)


Obtenemos el source 

ya podemos ejecutar el execute: 

alias Segment.Actions.WhatsAppHelper

WhatsAppHelper.execute(action, segment_configuration, source)