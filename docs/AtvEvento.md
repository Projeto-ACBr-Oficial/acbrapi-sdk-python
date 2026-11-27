# AtvEvento

Grupo de informações do DPS relativas à Evento.

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**x_nome** | **str** | Descrição do evento Artístico, Cultural, Esportivo, etc. | [opcional] 
**desc** | **str** | &#x60;Deprecated&#x60;    **Propriedade depreciada**.    *Utilize &#x60;xNome&#x60;*. | [opcional] 
**dt_ini** | **date** | Data de início da atividade de evento. Ano, Mês e Dia (AAAA-MM-DD). | 
**dt_fim** | **date** | Data de fim da atividade de evento. Ano, Mês e Dia (AAAA-MM-DD). | 
**c_mun** | **str** | Código do município da localidade do evento. (Tabela do IBGE).  *Disponível a partir da NT 009 (leiaute 009.1.01).* | [opcional] 
**id_atv_evt** | **str** | Identificação da Atividade de Evento (código identificador de evento determinado pela Administração Tributária Municipal). | [opcional] 
**id** | **str** | &#x60;Deprecated&#x60;    **Propriedade depreciada**.    *Utilize &#x60;idAtvEvt&#x60;*. | [opcional] 
**end** | [**EnderecoSimples**](EnderecoSimples.md) |  | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


