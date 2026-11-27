# CteEventoInsucessoEntrega


## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**data_tentativa** | **datetime** | Data e hora da tentativa de entrega (tag &#x60;dhTentativaEntrega&#x60;). | 
**numero_tentativa** | **int** | Número da tentativa de entrega (tag &#x60;nTentativa&#x60;). | [opcional] 
**motivo** | **int** | Motivo do insucesso (tag &#x60;tpMotivo&#x60;):  * &#x60;1&#x60; - Recebedor não encontrado  * &#x60;2&#x60; - Recusa do recebedor  * &#x60;3&#x60; - Endereço inexistente  * &#x60;4&#x60; - Outros (exige &#x60;justificativa&#x60;) | 
**justificativa** | **str** | Justificativa do motivo do insucesso (tag &#x60;xJustMotivo&#x60;). Obrigatória quando o &#x60;motivo&#x60; for &#x60;4&#x60;. | [opcional] 
**latitude** | **float** | Latitude do ponto de entrega, em graus decimais. Informe junto com a &#x60;longitude&#x60;. | [opcional] 
**longitude** | **float** | Longitude do ponto de entrega, em graus decimais. Informe junto com a &#x60;latitude&#x60;. | [opcional] 
**imagem** | **str** | Imagem capturada na tentativa de entrega, em Base64. A API calcula o hash (tag &#x60;hashTentativaEntrega&#x60;) a partir dela.  Informe a &#x60;imagem&#x60; ou o &#x60;hash&#x60;, não os dois. Neste evento o hash é opcional. | [opcional] 
**hash** | **str** | Hash já calculado da tentativa de entrega: SHA-1, em Base64, da chave de acesso do CT-e concatenada com o Base64 da imagem. | [opcional] 
**data_hash** | **datetime** | Data e hora de geração do hash (tag &#x60;dhHashTentativaEntrega&#x60;). Se não for informada, a API usa a data e hora do envio. | [opcional] 
**chaves_nfe** | **list[str]** | Chaves de acesso das NF-e que não foram entregues (grupo &#x60;infEntrega&#x60;). | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


