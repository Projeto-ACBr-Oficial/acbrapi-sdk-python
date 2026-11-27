# CteOsEventoGtvDocumento


## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**numero** | **str** | Número da GTV (tag &#x60;nDoc&#x60;). | 
**id** | **str** | Identificador para diferenciar GTV de mesmo número: número da AIDF ou identificador interno da empresa (tag &#x60;id&#x60;). | 
**serie** | **str** | Série (tag &#x60;serie&#x60;). | [opcional] 
**subserie** | **str** | Subsérie (tag &#x60;subserie&#x60;). | [opcional] 
**data_emissao** | **date** | Data de emissão (tag &#x60;dEmi&#x60;). | 
**digito_verificador** | **str** | Dígito verificador (tag &#x60;nDV&#x60;). | 
**quantidade_volumes** | **float** | Quantidade de volumes ou malotes (tag &#x60;qCarga&#x60;). | 
**especies** | [**list[CteOsEventoGtvEspecie]**](CteOsEventoGtvEspecie.md) | Espécies transportadas (grupo &#x60;infEspecie&#x60;). | 
**remetente** | [**CteOsEventoGtvParticipante**](CteOsEventoGtvParticipante.md) |  | 
**destinatario** | [**CteOsEventoGtvParticipante**](CteOsEventoGtvParticipante.md) |  | 
**placa** | **str** | Placa do veículo (tag &#x60;placa&#x60;). | [opcional] 
**uf_veiculo** | **str** | UF em que o veículo está licenciado (tag &#x60;UF&#x60;). | [opcional] 
**rntrc** | **str** | RNTRC do transportador: 8 dígitos ou &#x60;ISENTO&#x60; (tag &#x60;RNTRC&#x60;). | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


