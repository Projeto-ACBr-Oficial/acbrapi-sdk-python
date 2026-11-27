# RTCInfoCondominios

Grupo de informações relativas às operações de condomínios.  Grupo só é admitido quando se tratar de atividades de condomínio - subitem 99.05 do cTribNac.  *Disponível a partir da NT 009 (leiaute 009.1.01).*

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**d_venc_orig** | **date** | Data de vencimento original  Ano, Mês e Dia (AAAA-MM-DD)  (Informar a data de vencimento original das taxas e demais valores condominiais cobrados do condômino). | 
**g_cobranca** | [**list[RTCCobrancaCondominio]**](RTCCobrancaCondominio.md) |  | 
**g_desconto** | [**list[RTCDescontoCondominio]**](RTCDescontoCondominio.md) |  | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


