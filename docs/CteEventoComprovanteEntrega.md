# CteEventoComprovanteEntrega


## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**data_entrega** | **datetime** | Data e hora da conclusão da entrega (tag &#x60;dhEntrega&#x60;). | 
**documento_recebedor** | **str** | Número do documento de identificação da pessoa que recebeu a entrega (tag &#x60;nDoc&#x60;). | 
**nome_recebedor** | **str** | Nome da pessoa que recebeu a entrega (tag &#x60;xNome&#x60;). | 
**latitude** | **float** | Latitude do ponto de entrega, em graus decimais. Informe junto com a &#x60;longitude&#x60;. | [opcional] 
**longitude** | **float** | Longitude do ponto de entrega, em graus decimais. Informe junto com a &#x60;latitude&#x60;. | [opcional] 
**imagem** | **str** | Imagem capturada na entrega (assinatura, digital, foto etc.), em Base64. A API calcula o hash (tag &#x60;hashEntrega&#x60;) a partir dela.  Informe a &#x60;imagem&#x60; ou o &#x60;hash&#x60;: um dos dois é obrigatório. | [opcional] 
**hash** | **str** | Hash já calculado da entrega: SHA-1, em Base64, da chave de acesso do CT-e concatenada com o Base64 da imagem. | [opcional] 
**data_hash** | **datetime** | Data e hora de geração do hash (tag &#x60;dhHashEntrega&#x60;). Se não for informada, a API usa a data e hora do envio. | [opcional] 
**chaves_nfe** | **list[str]** | Chaves de acesso das NF-e entregues ao destinatário (grupo &#x60;infEntrega&#x60;). Informe apenas para CT-e com tipo de serviço normal. | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


