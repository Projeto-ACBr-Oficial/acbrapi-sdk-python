# NfeEventoConciliacaoPagamento

Pagamento informado na conciliação financeira (grupo `detPag` do evento ECONF).

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**indicador** | **int** | Indicador da forma de pagamento (tag &#x60;indPag&#x60;):  * 0 - Pagamento à vista  * 1 - Pagamento a prazo | [opcional] 
**meio** | **str** | Meio de pagamento, com 2 dígitos (tag &#x60;tPag&#x60;), na mesma tabela do grupo &#x60;pag&#x60; da NF-e. | 
**descricao** | **str** | Descrição do meio de pagamento (tag &#x60;xPag&#x60;). | [opcional] 
**valor** | **float** | Valor do pagamento (tag &#x60;vPag&#x60;). | 
**data** | **date** | Data do pagamento (tag &#x60;dPag&#x60;). | 
**cnpj_transacional** | **str** | CNPJ do estabelecimento onde o pagamento foi processado, quando diferente do emitente (tag &#x60;CNPJPag&#x60;). Informe junto com &#x60;uf_transacional&#x60;.    *Quando não informado e houver &#x60;cnpj_instituicao&#x60;, &#x60;bandeira&#x60; ou &#x60;autorizacao&#x60;, a API usa o CNPJ e a UF do emitente, como exige o leiaute do evento.* | [opcional] 
**uf_transacional** | **str** | UF do estabelecimento onde o pagamento foi processado (tag &#x60;UFPag&#x60;). | [opcional] 
**cnpj_instituicao** | **str** | CNPJ da instituição financeira, de pagamento, adquirente ou subadquirente (tag &#x60;CNPJIF&#x60;). | [opcional] 
**bandeira** | **str** | Bandeira da operadora de cartão, com 2 dígitos (tag &#x60;tBand&#x60;). | [opcional] 
**autorizacao** | **str** | Número de autorização da operação com cartão, PIX, boleto ou outro pagamento eletrônico (tag &#x60;cAut&#x60;). | [opcional] 
**cnpj_recebedor** | **str** | CNPJ do estabelecimento beneficiário do pagamento (tag &#x60;CNPJReceb&#x60;). | [opcional] 
**uf_recebedor** | **str** | UF do estabelecimento beneficiário do pagamento (tag &#x60;UFReceb&#x60;). | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


