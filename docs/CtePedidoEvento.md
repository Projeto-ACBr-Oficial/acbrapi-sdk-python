# CtePedidoEvento

Pedido de registro de evento do CT-e.    Informe o código do evento em `tipo_evento` e preencha **somente** o grupo correspondente a ele.

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**tipo_evento** | **str** | Código do evento (tag &#x60;tpEvento&#x60;):  * &#x60;110160&#x60; - Registro Multimodal (grupo &#x60;registro_multimodal&#x60;)  * &#x60;110180&#x60; - Comprovante de Entrega do CT-e (grupo &#x60;comprovante_entrega&#x60;)  * &#x60;110181&#x60; - Cancelamento do Comprovante de Entrega do CT-e (grupo &#x60;cancelamento_evento&#x60;)  * &#x60;110190&#x60; - Insucesso na Entrega do CT-e (grupo &#x60;insucesso_entrega&#x60;)  * &#x60;110191&#x60; - Cancelamento do Insucesso de Entrega do CT-e (grupo &#x60;cancelamento_evento&#x60;) | 
**cancelamento_evento** | [**CteEventoCancelamento**](CteEventoCancelamento.md) |  | [opcional] 
**insucesso_entrega** | [**CteEventoInsucessoEntrega**](CteEventoInsucessoEntrega.md) |  | [opcional] 
**comprovante_entrega** | [**CteEventoComprovanteEntrega**](CteEventoComprovanteEntrega.md) |  | [opcional] 
**registro_multimodal** | [**CteEventoRegistroMultimodal**](CteEventoRegistroMultimodal.md) |  | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


