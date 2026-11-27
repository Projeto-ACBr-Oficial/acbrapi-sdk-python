# RTCDescontoCondominio

Grupo de informações dos descontos concedidos nas taxas e demais valores condominiais cobrados do condômino.

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**tp_desconto** | **int** | Tipo do desconto:  * 1 - Desconto Incondicionado  * 2 - Desconto Condicionado | 
**v_desconto** | **float** | Valor do desconto em R$.  Os valores informados em vDesconto devem corresponder aos valores de vDescIncond e vDescCond, conforme o tipo de desconto (tpDesconto) informado. | 
**x_tp_desconto** | **str** | Descrição do tipo do desconto aplicado pelo Condomínio. | 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


