# DfeAutorizacao


## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**digest_value** | **str** | Digest Value do DF-e processado. Utilizado para conferir a integridade do DF-e original. | [opcional] 
**alertas** | [**list[DfeAlerta]**](DfeAlerta.md) | Lista de mensagens (alertas) da SEFAZ retornadas no protocolo de autorização.    A partir da NT 2026.002 o protocolo da NF-e/NFC-e pode trazer até 5 pares  cMsg/xMsg, por exemplo quando o uso é autorizado com alerta (&#x60;codigo_status&#x60; 120).  Os campos &#x60;codigo_mensagem&#x60; e &#x60;mensagem&#x60; continuam trazendo apenas o primeiro par.    Omitido quando o protocolo não traz mensagens. | [opcional] 
**id** | **str** | ID único gerado pela API para este evento. | [opcional] 
**ambiente** | **str** | Identificação do ambiente. | [opcional] 
**status** | **str** | Status do Evento. | [opcional] 
**autor** | [**DfeAutorEvento**](DfeAutorEvento.md) |  | [opcional] 
**chave_acesso** | **str** | Chave de Acesso do documento vinculado ao evento. | [opcional] 
**data_evento** | **datetime** | Data e hora do Evento. | [opcional] 
**numero_sequencial** | **int** | Sequencial do evento para o mesmo tipo de evento. | [opcional] 
**data_recebimento** | **datetime** | Data e hora do recebimento do Evento pela SEFAZ. | [opcional] 
**codigo_status** | **int** | Código do status de registro do Evento. | [opcional] 
**motivo_status** | **str** | Descrição literal do status do registro do Evento. | [opcional] 
**numero_protocolo** | **str** | Número do Protocolo de registro do Evento. | [opcional] 
**codigo_mensagem** | **int** | Código da Mensagem. | [opcional] 
**mensagem** | **str** | Mensagem da SEFAZ para o emissor ou, na inutilização, aviso da API (ex.: serviço  de inutilização desativado pela SEFAZ na UF do emitente). | [opcional] 
**tipo_evento** | **str** |  | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


