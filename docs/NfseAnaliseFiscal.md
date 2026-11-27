# NfseAnaliseFiscal


## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**status** | **str** | Situação da solicitação:  * &#x60;em_analise&#x60; - evento registrado; o cancelamento aguarda a análise fiscal    do município  * &#x60;rejeitado&#x60; - o Sistema Nacional NFS-e recusou o evento (veja as mensagens) | [opcional] 
**codigo** | **int** | Código do motivo informado na solicitação. | [opcional] 
**motivo** | **str** | Motivo informado na solicitação. | [opcional] 
**data_hora** | **datetime** | Data e hora do processamento da solicitação. | [opcional] 
**mensagens** | [**list[NfseMensagemRetorno]**](NfseMensagemRetorno.md) |  | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


