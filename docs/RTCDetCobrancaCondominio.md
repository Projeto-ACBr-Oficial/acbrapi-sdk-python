# RTCDetCobrancaCondominio

Grupo de informações relativas ao detalhamento das cobranças.

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**tp_det_cobranca** | **str** | o valor de tpDetCobranca deve ter correlação com o valor informado em tpCobranca:  * Se tpCobranca &#x3D; 01 então tpDetCobranca &#x3D; (001, 002, 003, 004, 005, 006, 018, 035, 036 ou 999). | 
**x_tp_det_cobranca** | **str** | Descrição do tipo de detalhamento da cobrança.  Somente deve ser informado quando tpDetCobranca &#x3D; 999. | [opcional] 
**v_det_cobranca** | **float** | Valor detalhado da cobrança em R$ que irá compor vCobranca. | 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


