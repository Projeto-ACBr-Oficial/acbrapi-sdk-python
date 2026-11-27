# CteOsSefazIdeOS

Identificação do CT-e Outros Serviços.

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**c_uf** | **int** | Código da UF do emitente do CT-e.  Utilizar a Tabela do IBGE. | 
**c_ct** | **str** | Código numérico que compõe a Chave de Acesso.  Número aleatório gerado pelo emitente para cada CT-e, com o objetivo de evitar acessos indevidos ao documento.    *Geramos automaticamente quando nenhum valor é informado.* | [opcional] 
**cfop** | **str** | Código Fiscal de Operações e Prestações. | 
**nat_op** | **str** | Natureza da Operação. | 
**mod** | **int** | Modelo do documento fiscal.  Utilizar o código 67 para identificação do CT-e Outros Serviços, emitido em substituição a Nota Fiscal Modelo 7 para transporte de pessoas, valores e excesso de bagagem. | [opcional] 
**serie** | **int** | Série do CT-e OS.  Preencher com \&quot;0\&quot; no caso de série única. | 
**n_ct** | **int** | Número do CT-e OS. | 
**dh_emi** | **datetime** | Data e hora de emissão do CT-e OS.  Formato AAAA-MM-DDTHH:MM:DD TZD. | 
**tp_imp** | **int** | Formato de impressão do DACTE:  * 1 - Retrato  * 2 - Paisagem | 
**tp_emis** | **int** | Forma de emissão do CT-e.  Preencher com:  * 1 - Normal  * 2 - Contingência Offline  * 7 - Autorização pela SVC-RS  * 8 - Autorização pela SVC-SP | 
**c_dv** | **int** | Digito Verificador da chave de acesso do CT-e.  Informar o dígito  de controle da chave de acesso do CT-e, que deve ser calculado com a aplicação do algoritmo módulo 11 (base 2,9) da chave de acesso.    *Geramos automaticamente quando nenhum valor é informado.* | [opcional] 
**tp_amb** | **int** | Tipo do Ambiente:  * 1 - Produção  * 2 - Homologação | [opcional] 
**tp_cte** | **int** | Tipo do CT-e OS.  Preencher com:  * 0 - CT-e Normal  * 1 - CT-e Complementar  * 3 - CT-e de Substituição | 
**proc_emi** | **int** | Identificador do processo de emissão do CTe OS.  Preencher com:         0 - emissão de CTe com aplicativo do contribuinte  * 3 - emissão CTe pelo contribuinte com aplicativo fornecido pelo Fisco | 
**ver_proc** | **str** | Versão do processo de emissão.  Iinformar a versão do aplicativo emissor de CT-e. | 
**c_mun_env** | **str** | Código do Município de envio do CT-e (de onde o documento foi transmitido).  Utilizar a tabela do IBGE. Informar 9999999 para as operações com o exterior. | 
**x_mun_env** | **str** | Nome do Município de envio do CT-e (de onde o documento foi transmitido).  Informar PAIS/Municipio para as operações com o exterior. | 
**uf_env** | **str** | Sigla da UF de envio do CT-e (de onde o documento foi transmitido).  Informar &#39;EX&#39; para operações com o exterior. | 
**modal** | **str** | Modal. Preencher com:  * 01 - Rodoviário  * 02 - Aéreo  * 03 - Aquaviário  * 04 - Ferroviário | 
**tp_serv** | **int** | Tipo do Serviço.  Preencher com:  * 6 - Transporte de Pessoas  * 7 - Transporte de Valores  * 8 - Excesso de Bagagem | 
**ind_ie_toma** | **int** | Indicador da IE do tomador:  * 1 - Contribuinte ICMS  * 2 - Contribuinte isento de inscrição  * 9 - Não Contribuinte  Aplica-se ao tomador que for indicado no toma3 ou toma4. | 
**c_mun_ini** | **str** | Código do Município de início da prestação.  Utilizar a tabela do IBGE. Informar 9999999 para operações com o exterior. | [opcional] 
**x_mun_ini** | **str** | Nome do Município do início da prestação.  Informar &#39;EXTERIOR&#39; para operações com o exterior. | [opcional] 
**uf_ini** | **str** | UF do início da prestação.  Informar &#39;EX&#39; para operações com o exterior. | [opcional] 
**c_mun_fim** | **str** | Código do Município de término da prestação.  Utilizar a tabela do IBGE. Informar 9999999 para operações com o exterior. | [opcional] 
**x_mun_fim** | **str** | Nome do Município do término da prestação.  Informar &#39;EXTERIOR&#39; para operações com o exterior. | [opcional] 
**uf_fim** | **str** | UF do término da prestação.  Informar &#39;EX&#39; para operações com o exterior. | [opcional] 
**inf_percurso** | [**list[CteOsSefazInfPercursoOS]**](CteOsSefazInfPercursoOS.md) |  | [opcional] 
**dh_cont** | **datetime** | Data e Hora da entrada em contingência.  Informar a data e hora no formato AAAA-MM-DDTHH:MM:SS. | [opcional] 
**x_just** | **str** | Justificativa da entrada em contingência. | [opcional] 
**g_compra_gov** | [**CteOsSefazCompraGovReduzidoOS**](CteOsSefazCompraGovReduzidoOS.md) |  | [opcional] 
**tp_pag_ant** | **int** | Tipo Pagamento ou Pagamento Antecipado.  Informar:  * 1 - Pagamento Antecipado  * 3 - Fornecimento com pagamento realizado anteriormente  Este campo é opcional e apenas deve ser informado quando pagamento que ocorre antes da prestação do serviço e na DFe de fornecimento associada a esses pagamentos, demais hipóteses de prestação de serviço sem antecipação não devem preencher. | [opcional] 
**g_pag_antecipado** | [**CteOsSefazGPagAntecipadoOS**](CteOsSefazGPagAntecipadoOS.md) |  | [opcional] 
**g_multa_juros** | [**CteOsSefazGMultaJurosOS**](CteOsSefazGMultaJurosOS.md) |  | [opcional] 

[[Voltar à lista de DTOs]](../README.md#documentation-for-models) [[Voltar à listagem da API]](../README.md#documentation-for-api-endpoints) [[Voltar ao README]](../README.md)


