# NfcomPedidoEvento

Pedido de registro de evento da NFCom.    Informe o código do evento em `tipo_evento` e preencha **somente** o grupo correspondente a ele.

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**tipo_evento** | **str** | Código do evento (tag &#x60;tpEvento&#x60;):  * &#x60;110300&#x60; - Vinculação do Pagamento (grupo &#x60;vinculacao_pagamento&#x60;)  * &#x60;110301&#x60; - Cancelamento da Vinculação do Pagamento (grupo &#x60;cancelamento_evento&#x60;) | 
**vinculacao_pagamento** | [**NfcomEventoVinculacaoPagamento**](NfcomEventoVinculacaoPagamento.md) |  | [opcional] 
**cancelamento_evento** | [**NfcomEventoCancelamento**](NfcomEventoCancelamento.md) |  | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


