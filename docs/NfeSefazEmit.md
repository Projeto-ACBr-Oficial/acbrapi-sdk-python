# NfeSefazEmit

Identificação do emitente.

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**cnpj** | **str** | Número do CNPJ do emitente.    ***Obrigatório caso o emitente seja pessoa jurídica***. | [opcional] 
**cpf** | **str** | Número do CPF do emitente.    ***Obrigatório caso o emitente seja pessoa física***. | [opcional] 
**x_nome** | **str** | Razão Social ou Nome do emitente.    *Caso não seja informado, será utilizado o do cadastro da empresa.* | [opcional] 
**x_fant** | **str** | Nome fantasia.    *Caso não seja informado, será utilizado o do cadastro da empresa.* | [opcional] 
**ender_emit** | [**NfeSefazEnderEmi**](NfeSefazEnderEmi.md) |  | [opcional] 
**ie** | **str** | Inscrição Estadual do Emitente.    *Caso não seja informado, será utilizado o do cadastro da empresa.* | [opcional] 
**iest** | **str** | Inscricao Estadual do Substituto Tributário.    *Caso não seja informado, será utilizado o do cadastro da empresa.* | [opcional] 
**im** | **str** | Inscrição Municipal.    *Caso não seja informado, será utilizado o do cadastro da empresa.* | [opcional] 
**cnae** | **str** | CNAE Fiscal.    *Caso não seja informado, será utilizado o do cadastro da empresa.* | [opcional] 
**crt** | **int** | Código de Regime Tributário.  Este campo será obrigatoriamente preenchido com:  * 1 - Simples Nacional  * 2 - Simples Nacional - excesso de sublimite de receita bruta  * 3 - Regime Normal  * 4 - Simples Nacional - Microempreendedor individual - MEI    *Caso não seja informado, será utilizado o do cadastro da empresa.* | [opcional] 
**tp_regime_ibscbs** | **int** | Tipo de Regime de Apuração do IBS e da CBS:  * 1 - Contribuinte do Simples Nacional (CRT&#x3D;1 ou 2) com opção pelo regime regular do IBS e da CBS  * 2 - Contribuinte do Regime Normal (CRT&#x3D;3) com opção pendente pelo CRT&#x3D;\&quot;1-Simples Nacional\&quot; sem regime regular do IBS e da CBS  * 3 - Contribuinte do Regime Normal (CRT&#x3D;3) com opção pendente pelo CRT&#x3D;\&quot;2-Simples Nacional, excesso sublimite de receita bruta\&quot; sem regime regular do IBS e da CBS  * 4 - Contribuinte do Regime Normal (CRT&#x3D;3) com opção pendente pelo Simples Nacional (CRT&#x3D;1 ou 2), com regime regular do IBS e da CBS | [opcional] 
**isuf_emit** | **str** | Inscrição do emitente na Suframa. | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


