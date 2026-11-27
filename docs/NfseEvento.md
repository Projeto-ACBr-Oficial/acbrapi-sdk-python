# NfseEvento

Evento registrado no Sistema Nacional NFS-e para a nota.

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**tipo_evento** | **str** | Código do tipo de evento. Exemplos:  * &#x60;101101&#x60; - Cancelamento de NFS-e  * &#x60;101103&#x60; - Solicitação de análise fiscal para cancelamento de NFS-e  * &#x60;105102&#x60; - Cancelamento de NFS-e por substituição  * &#x60;105104&#x60; - Cancelamento de NFS-e deferido por análise fiscal  * &#x60;105105&#x60; - Cancelamento de NFS-e indeferido por análise fiscal  * &#x60;305101&#x60; - Cancelamento de NFS-e por ofício | [opcional] 
**descricao** | **str** | Descrição do tipo de evento. | [opcional] 
**numero_pedido** | **int** | Número do pedido de registro do evento. | [opcional] 
**data_hora** | **datetime** | Data e hora do registro do evento no Sistema Nacional NFS-e. | [opcional] 
**autor_cpf_cnpj** | **str** | CNPJ ou CPF do autor do evento. Vazio quando o evento é registrado  pelo Fisco sem identificação de CNPJ ou CPF. | [opcional] 
**xml** | **str** | XML do evento. | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


