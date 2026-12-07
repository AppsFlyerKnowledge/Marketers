---
title: Importação de dados de custo
metadata:
  keywords:
    - Ad Network
    - Agency
    - Advertisers
    - Agencies
    - Premium
    - Premium Feature
    - Xpend
    - Marketers
    - ROI360
    - Ad Networks
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-maytav-avnat
    - Marketers
    - Agencies
    - ROI360
    - Ad Networks
  created_at: '2019-09-15T15:53:44Z'
  edited_at: '2026-11-17T03:24:28Z'
  id: 360002516838
  locale: pt
  section: Cost aggregation
  section_id: 6551029483281
  url: https://support.appsflyer.com/hc/pt/articles/360002516838
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **Resumo:** o Cost Import, que faz parte do ROI360 da AppsFlyer, permite que os anunciantes tenham uma visão completa e precisa dos custos de marketing ao importar arquivos CSV por upload ou e-mail.

<div id="overview" />

## Visão geral

Use o Cost Import para:

* Obter os custos de campanha de qualquer atividade de marketing (campanhas mobile, campanhas com influenciadores, CTV e muito mais) para a AppsFlyer. Isso é particularmente importante para fontes de mídia que não disponibilizam informações de custo via API ou no link de atribuição.
* Atualize e corrija dados de custos de períodos anteriores.

Os custos são enviados em arquivos CSV, por upload ou por e-mail, para a AppsFlyer. Quando a AppsFlyer recebe o arquivo, os dados são processados e ficam disponíveis nos seus dashboards e relatórios em poucas horas. Assim, você tem uma visão completa dos custos e do ROI das suas campanhas.

**Observação:**

* As ad networks podem importar arquivos de custo para seus clientes, desde que as permissões necessárias sejam concedidas.
* As agências não podem fazer upload de dados. Elas podem preparar seus arquivos e enviá-los ao anunciante para upload.

<div id="procedures" />

## Instruções

Para usar o Cost Import e enviar dados de custo para a AppsFlyer, você precisa:

1. [Preparar o arquivo CSV](/docs/import-cost-data#prepare-csv-file-with-cost-data) com os dados de custo a serem enviados.
2. Enviar o arquivo para a AppsFlyer por:
   * [Upload](/docs/import-cost-data#email-file) na interface da AppsFlyer.
   * [E-mail](/docs/import-cost-data#email-file). **Atenção:** para aplicativos em CTV, PC e console, use somente esse método.

Veja as seções abaixo para instruções detalhadas.

<div id="prepare-csv-file-with-cost-data" />

<Accordion title="Prepare o arquivo CSV com dados de custo">

Anunciantes, ad networks e agências podem preparar o arquivo CSV do Cost Import. <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vQ0oJTWdlNyT1gBHkGaN1QP-tUatugbPBzC2qYVNmjl_T_i3fKo1abYzTp6F7OqGeN_f7bBAJa3hxVz/pub?gid=0&single=true&output=csv">Ver arquivo de exemplo</Anchor>

**Para preparar o arquivo CSV:**

* Siga o esquema do arquivo, o formato e as regras detalhadas nas tabelas a seguir.  
  Você também pode incluir os cliques e as impressões reportados pela ad network junto aos dados de custo. **Atenção:** se você usar o Excel ou o Google Planilhas para criar o arquivo, siga suas [respectivas instruções de formatação](/docs/import-cost-data#using-excel-or-google-sheets-to-prepare-csv-file).

<div id="csv-schema" />

#### Esquema CSV

<table><thead><tr><th><p><span>Nome da coluna </span></p><p><span>(diferenciação entre maiúsculas e minúsculas)</span></p></th><th><span>Formato/observação</span></th><th><span>Exemplo</span></th><th><span>Obrigatoriedade</span></th></tr></thead><tbody><tr><td><span>date</span></td><td><ul><li><span>A data em que o custo ocorreu</span></li><li> <span>Formato de string</span><br/><span>(recomendado):</span><ul><li><span>AAAA-MM-DD</span></li><li><span>AAAA/MM/DD</span></li><li><span>MM-DD-AAAA</span></li><li> <span>MM/DD/AAAA </span><br/> </li></ul></li><li>Datas futuras não são permitidas</li><li> <strong>Prática recomendada</strong>: use o mesmo fuso horário definido para o seu app na AppsFlyer.</li><li> <strong>Atenção:</strong> você está usando o Excel/Google Planilhas para preparar o arquivo? <a href="./import-cost-data#using-excel-or-google-sheets-to-prepare-csv-file">Leia aqui</a>. </li></ul></td><td><ul><li><span>2019-05-30</span></li><li><span>2019/05/30</span></li><li><span>5-30-2019</span></li><li>5/30/2019</li><li>05-30-2019</li><li>05/30/2019</li></ul></td><td><span>✓</span></td></tr><tr><td><span>app-id</span></td><td><ul><li><span>Formato: string</span></li><li> <span>O App ID conforme aparece na AppsFlyer</span>.</li><li>Vários app IDs são permitidos em um único arquivo.</li><li>Todos os app IDs precisam pertencer à mesma conta de anunciante.</li></ul></td><td><ul><li><span>com.app.nome </span></li><li><span>id12356789</span></li></ul></td><td><span>✓</span></td></tr><tr><td><span>media-source</span></td><td><ul><li><span>Formato: string</span></li><li><span>Nome da fonte de mídia <strong>exatamente</strong> como aparece na AppsFlyer. <strong>Atenção:</strong> inclua o sufixo _int se relevante.</span></li><li> <span>É permitida apenas uma fonte de mídia por arquivo. </span><span></span>São permitidos vários aplicativos para a mesma fonte de mídia.</li></ul></td><td><span>network_x_int</span></td><td><span>✓</span></td></tr><tr><td><span>campaign</span></td><td><ul><li> <span>Formato: string</span><span></span> </li><li><span>Nome da campanha. Se o nome da campanha aparecer na ad network, o nome informado no arquivo deverá corresponder exatamente a ele (com diferenciação entre maiúsculas e minúsculas).</span></li><li>Não use o mesmo nome de campanha para vários aplicativos.</li></ul></td><td>campaign_a</td><td><p><span>✓</span></p><p><span><strong>Atenção:</strong> se existirem dados de atribuição com nome e ID, o CSV deverá conter ambos para garantir a correspondência.</span></p></td></tr><tr><td><span>spend</span></td><td><ul><li><span>Custo monetário</span></li><li><span>Cinco dígitos permitidos após a vírgula</span></li><li><span>O valor 0 (zero) é permitido</span></li><li> <span><strong>Atenção:</strong> </span><ul><li>Não é permitido usar vírgulas como separadores de milhar. Exemplo: "2,874.12".</li><li>Você está usando o Excel/Google Planilhas para preparar o arquivo? <a href="./import-cost-data#using-excel-or-google-sheets-to-prepare-csv-file">Leia aqui</a>.</li></ul></li></ul></td><td><p><span>2874.12345</span></p></td><td><span><span>✓</span></span></td></tr><tr><td><span>reported-clicks</span></td><td><ul><li><span>Formato: integer</span></li><li><span>O número de cliques reportados pela ad network.</span></li><li><span>Somente números inteiros. Não use casas decimais, separadores de milhar (vírgulas), símbolos de moeda nem notação científica.</span></li><li><span>O valor deve ser maior ou igual a 0. O valor 0 é permitido.</span></li></ul></td><td><span>1200</span></td><td><span>Não</span></td></tr><tr><td><span>reported-impressions</span></td><td><ul><li><span>Formato: integer</span></li><li><span>O número de impressões reportadas pela ad network.</span></li><li><span>Somente números inteiros. Não use casas decimais, separadores de milhar (vírgulas), símbolos de moeda nem notação científica.</span></li><li><span>O valor deve ser maior ou igual a 0. O valor 0 é permitido.</span></li></ul></td><td><span>45000</span></td><td><span>Não</span></td></tr><tr><td><span>geo</span></td><td><ul><li><span>Formato: string</span></li><li> <span>Código de duas letras do país, segundo o padrão </span><a href="https://www.iso.org/iso-3166-country-codes.html"><span>ISO 3166</span></a><span>. <strong>Atenção:</strong> envie dois caracteres, sem espaços em branco.</span> </li><li> <span>Para o Reino Unido, use UK,</span><span> e não GB.</span><br/> </li></ul></td><td><p><span>US, CN, AU</span></p></td><td><span>Não</span></td></tr><tr><td><span>currency</span></td><td><ul><li><span>Formato: string</span></li><li>Código de três letras da moeda utilizada, segundo o padrão <a href="https://www.iso.org/iso-4217-currency-codes.html" target="_blank">ISO 4217</a>. <strong>Atenção:</strong> envie três caracteres, sem espaços em branco no início ou no final.</li><li> <span>É permitido usar um código de moeda por aplicativo. </span><span>Aplicativos distintos podem ter códigos de moeda diferentes. </span> </li></ul></td><td><span>USD, GBP, EUR, JPY</span></td><td><p><span>Não.</span></p><p><span>Se deixado em branco, o padrão será USD.</span></p></td></tr><tr><td><span>campaign-id</span></td><td>Formato: string</td><td>abc1234def</td><td rowspan="5"><p>Não.</p><p><strong>Atenção:</strong> se existirem dados de atribuição com nome e ID, o CSV deverá conter ambos para garantir a correspondência.</p></td></tr><tr><td><span>adset</span></td><td>Formato: string </td><td>my_adset_1</td></tr><tr><td><span>adset-id</span></td><td>Formato: string</td><td>id5678ghi</td></tr><tr><td><span>ad</span></td><td>Formato: string </td><td>my_ad_name</td></tr><tr><td> <span>ad-</span><span>id</span> </td><td>Formato: string </td><td>id91011jkl</td></tr><tr><td><span>site-id</span></td><td><ul><li>Formato: string </li><li>ID exclusivo que identifica o publisher que exibe o anúncio. <a href="./about-link-structure-and-parameters#site-id-parameter" target="_blank">Saiba mais</a> </li></ul></td><td>id1213mno</td><td>Não</td></tr><tr><td><span>channel</span></td><td>Formato: string </td><td> video</td><td>Não</td></tr><tr><td><span>keywords</span></td><td>Formato: string</td><td><ul><li>melhorar</li><li>melhorar seu app</li><li>melhorar sua presença online</li></ul></td><td>Não</td></tr><tr><td><span>agency</span></td><td><ul><li>Formato: string</li><li>O nome da agência. O valor no parâmetro <code>af_prt</code>.</li><li>Apenas uma agência e as campanhas gerenciadas por ela podem ser incluídas em um arquivo.</li><li>O nome da agência é obrigatório por linha. Não são permitidas células em branco na coluna "agency".</li><li>A agência deve ter acesso a todos os aplicativos incluídos no arquivo.</li><li>Somente anunciantes podem fazer upload do arquivo. As agências não podem fazer upload de dados. Elas podem preparar seus arquivos e enviá-los ao anunciante para upload.</li><li>Se os dados de custo forem reenviados para as mesmas datas e o nome da agência (<code>af_prt</code>) for incluído posteriormente, você terá dados de custo duplicados.</li></ul></td><td>AgencyName</td><td>Não</td></tr><tr><td colspan="4"><span><strong>Atenção:</strong> nomes que incluem caracteres especiais (fora do alfabeto latino) devem ser codificados usando UTF-8.</span></td></tr></tbody></table>

<div id="csv-format-and-rules" />

#### Formato e regras CSV

| Regra | Requisito |
| --- | --- |
| Caracteres proibidos | Os campos no formato de string não podem ter `=`, `+`, `-` ou `@` como primeiro caractere. Por exemplo, `@example_campign` ou `=123` são proibidos. |
| Proprietário do aplicativo | É permitido um anunciante (proprietário do aplicativo) por arquivo. Vários aplicativos da mesma conta de anunciante são permitidos. |
| Extensão do nome do arquivo | Exemplo de CSV: abc123.csv |
| Estrutura do arquivo | <ul><li>**Formato:** os arquivos têm formato CSV, o que significa que cada coluna é separada por uma vírgula.</li><li>**Linha do header:** a primeira linha é uma linha de header que corresponde ao esquema</li><li>**Linhas de dados:** contêm as colunas obrigatórias. **Atenção:** certifique-se de que não haja espaços em branco nos seus dados. Por exemplo, [USD] (o espaço em branco após o **D** deve ser alterado para [USD].</li><li>**Linhas em branco:** não são permitidas.</li><li>**Linhas duplicadas** com a mesma chave: não são permitidas. A chave é derivada do uso dos campos obrigatórios.</li><li>**Células em branco:** <mark>não são permitidos valores vazios no arquivo.</mark> Se você não quiser fazer upload de determinados campos, basta não incluí-los no arquivo.</li></ul> |
| Hierarquia de anúncios | O custo deve ser registrado no nível da campanha, enquanto as demais dimensões da hierarquia de anúncios são opcionais.<br /><br />O envio de dados parciais em um nível inferior da hierarquia substituirá todos os dados existentes a partir desse nível, inclusive os da campanha.<br /><br />**Por exemplo:** se você importar um arquivo com os custos de campanha para o adset 1 e importar separadamente outro arquivo para o adset 2 da mesma campanha, o custo total da campanha será substituído, exibindo somente os dados do adset 2. Para o custo total da campanha, o arquivo importado precisa incluir o adset 1 e o adset 2. |

</Accordion>

<div id="upload-file" />

<Accordion title="Upload do arquivo">

Anunciantes e ad networks podem enviar arquivos CSV do Cost Import.

**Pré-requisitos:** as ad networks exigem [permissões do Cost Import concedidas pelo anunciante](/docs/import-cost-data#cost-import-permissions-for-ad-networks). 

**Para enviar o arquivo CSV pela interface da AppsFlyer:**

1. Na AppsFlyer, no menu lateral, selecione **Configurações** > **Cost Import**.  
   A página do Cost Import é exibida.
2. Clique em **+ Importar arquivo de custo**  
   A janela do Cost Import é aberta.
3. Arraste o arquivo CSV para a janela **Importar arquivo de custo**.  
   A mensagem "Processando arquivo" é exibida.
4. Se uma mensagem de erro for exibida durante o upload: corrija o erro e repita as etapas necessárias.
5. A janela **Cost Import: resumo do arquivo** é aberta.
6. Faça uma das seguintes opções:
   * Para cancelar o upload, clique em **Cancelar importação**.
   * Para concluir o processo, clique em **Importar arquivo**.  
     A mensagem "Tudo pronto!" é exibida.
   * Se uma mensagem de erro for exibida, siga as [instruções dessa mensagem](#error-messages-and-solutions).
7. Clique em **Importar outro arquivo** ou **Concluído**.

</Accordion>

<div id="email-file" />

<Accordion title="Arquivo de e-mail">

Anunciantes e ad networks podem enviar arquivos CSV do Cost Import por e-mail.

**Pré-requisitos:**

* **Anunciantes:** 
  * O e-mail do remetente deve ser um usuário cadastrado da AppsFlyer.
* **Ad networks:**
  * O e-mail do remetente deve ser um usuário cadastrado da AppsFlyer.
  * [Permissão do Cost Import concedida pelo anunciante](/docs/import-cost-data#cost-import-permissions-for-ad-networks).

**Para enviar o arquivo CSV por e-mail**:

1. Obtenha o [token para importação por e-mail](/docs/import-cost-data#token-for-email-import).
   1. Na AppsFlyer, no menu lateral, selecione **Configurações** > **Cost Import.**
   2. No canto superior direito da página, clique em **Token para importação por e-mail**.
   3. Copie e salve o token.
2. Preencha o e-mail com os seguintes campos:
   * **Para**: `adspend-upload@appsflyer.com`
   * **CC:** **usuários que devem receber uma cópia do feedback automático**
   * **Assunto:** cole o token de importação por e-mail no campo de assunto.
   * **Anexo**: arquivo CSV com os dados.
3. Envie o e-mail.
   * Uma vez que o arquivo é recebido e processado, um e-mail de status resume os detalhes, problemas ou erros encontrados durante o processamento. O e-mail é enviado a todos que fazem parte do e-mail de envio e ao administrador. Quando erros forem identificados, [siga as instruções da mensagem de erro](#error-messages-and-solutions).
   * Você pode ver o status dos arquivos enviados no [dashboard do Cost Import](/docs/import-cost-data#error-messages-and-solutions)

</Accordion>

## Dashboard

O dashboard do Cost Import permite que você faça upload de arquivos e visualize os detalhes de arquivos enviados anteriormente.

<div id="cost-import-dashboard" />

<Accordion title="Dashboard do Cost Import">

Para visualizar o dashboard do Cost Import, abra a AppsFlyer e, no menu lateral, selecione **Configurações** > **Cost Import**.

Detalhes sobre as informações disponíveis para arquivos importados anteriormente estão descritos na tabela a seguir.

| Nome da coluna | Descrição |
| --- | --- |
| Nome do arquivo CSV | O nome dos arquivos de custo enviados para a AppsFlyer. |
| Data de upload | Data em que o arquivo foi importado. |
| Fonte de mídia | Fonte de mídia incluída no arquivo. |
| Intervalo de datas | Primeira e última datas do arquivo em que houve investimento em anúncios. |
| Linhas correspondentes (%) | A porcentagem de linhas no arquivo com correspondência entre o custo e a atribuição. [Saiba mais](#matched-rows). |
| Status | O status do arquivo importado:<ul><li>**Success**: ação concluída com sucesso. O custo é registrado e fica disponível nos dashboards e relatórios da AppsFlyer.</li><li>**Validation error**: problema no sistema da AppsFlyer. Aguarde 10 minutos e tente novamente. Se falhar novamente, entre em contato com o suporte da AppsFlyer.</li><li>**No permissions**: o token não foi aprovado para esse aplicativo.<ul><li>Anunciantes: certifique-se de que o app ID está correto.</li><li>Ad networks: confirme com o anunciante se ele concedeu a permissão para usar o Cost Import.</li></ul></li><li>**Reverted**: ação concluída com sucesso. O arquivo foi substituído por outros dados.</li></ul> |
| Ação | <ul><li>No nível do arquivo: se você tem permissões para todos os aplicativos contidos no arquivo, você pode:<ul><li>**Baixar o arquivo CSV**: essa é uma cópia do arquivo CSV importado.</li><li>**Baixar o relatório sem correspondência** para todos os aplicativos no arquivo. Veja a seção de correspondência de linhas dessa tabela para saber mais.</li></ul></li><li>No nível do aplicativo: se você clicar em um arquivo específico, as informações sobre o Cost Import para o aplicativo serão exibidas a partir do arquivo específico, bem como de outros arquivos. Se você tem permissão para o aplicativo, você pode:<ul><li>**Baixar os dados do aplicativo.**</li><li>**Baixar um relatório sem correspondência** para o aplicativo</li><li>**Reverter** (cancelar) o Cost Import para o aplicativo selecionado.</li></ul></li></ul> |

</Accordion>

<div id="matched-rows" />

<Accordion title="Correspondência de linhas">

A correspondência de linhas é o processo onde o custo relatado via upload é combinado com os dados de atribuição registrados na AppsFlyer. Isso é feito usando todos os nomes de dimensão (não IDs) disponíveis, como fonte de mídia, campanha, conjunto de anúncios, anúncio, etc. Se todas as linhas corresponderem, elas serão designadas como is-matching=TRUE.

O custo é registrado e fica disponível nos dashboards e relatórios da AppsFlyer, independentemente do status de correspondência.

A porcentagem de linhas correspondentes é exibida no dashboard do Cost Import. Se linhas não correspondentes forem inesperadas ou o número de linhas correspondentes (%) for maior do que o esperado:

* Baixe o relatório "Unmatched" para investigar a causa. O relatório "Unmatched" contém uma coluna "is-matched", que pode ter um valor de linhas TRUE (com correspondência) ou FALSE (sem correspondência).
* Se necessário, cancele a importação.
* Veja a seção "Ação" dessa tabela para mais detalhes.

</Accordion>

<div id="additional-information" />

## Informações adicionais

<div id="using-excel-or-google-sheets-to-prepare-csv-file" />

<Accordion title="Usar o Excel ou o Google Planilhas para preparar o arquivo CSV">

Ao usar o Excel/Google Planilhas para criar um arquivo CSV, as colunas de data e investimento precisam ser formatadas corretamente antes de salvar o arquivo como CSV. Após salvar o arquivo, verifique se o conteúdo está formatado corretamente. Use as seguintes diretrizes para:

* Formatar as células de data.
* Formatar as células de investimento.
* Verificar o formato do conteúdo.

<div id="format-date-cells" />

#### Formatar células de data

**Para formatar células de data no Excel com o formato AAAA-MM-DD**:

1. Selecione as células a serem formatadas.
2. Clique com o botão direito e selecione **Formatar células**.  
   A janela de formatação de células é aberta.  
   <Image align="center" alt="Formatdate..png" src="https://files.readme.io/43d0f370f299d73b8ce93fec1c912cb7525d0071db779a64a58f5917df2a5531-360004042458.png" width="379px" />
3. Selecione **Personalizada**.
4. No campo "Tipo", insira **AAAA-MM-DD**
5. Clique em **OK**.  
   A data é formatada.

<div id="formatting-spend-cells" />

#### Formatando células de investimento

O Excel geralmente formata células de valor com vírgula para separar os milhares, conforme mostrado na figura. Esse formato não é adequado para arquivos do Cost Import.

<Image align="center" alt="mceclip1.png" src="https://files.readme.io/d54e21ddd937dfe25a33bb96193761a5a724c22a35a55bb7d71eb03a6433d7ed-360003949177.png" width="291px" />

**Para formatar células de investimento sem uma vírgula que separa os milhares:**

1. Selecione as células a serem formatadas.
2. Clique com o botão direito e selecione **Formatar células**.  
   A janela de formatação de células é aberta.
3. Selecione **Número**.  
   <Image align="center" alt="Formatnumbers.png" src="https://files.readme.io/4c1b61d1eae9149e818d4cc9793128fbdaafed5daed9acf6cbc503571475cc0e-34255643022481.png" width="381px" />
4. Desmarque **Usar separador de 1000 (,)**.
5. (Opcional) Defina o número de **Casas decimais**. O padrão é 2. O máximo permitido é 5.
6. Clique em **OK**.  
   As células estão formatadas corretamente.

<div id="verify-content-format" />

#### Verifique o formato do conteúdo

Para verificar o formato do conteúdo:

1. Use um editor para visualizar o arquivo.
   * Windows: Notepad, Notepad++
   * macOS: TextEdit
2. Preste atenção em:
   * **Espaços em branco:** certifique-se de que não há espaços em branco à esquerda ou à direita antes ou depois das vírgulas que separam os campos. No Excel, use o comando @trim para remover espaços em branco.
   * **Data:** certifique-se de que as células de data tenham o formato AAAA-MM-DD.
   * **Investimento:** certifique-se de que não haja vírgulas nas células de investimento.
   * **Delimitadores:** devem ser vírgulas. Se forem ponto e vírgula:
     * Isso ocorre quando as configurações do seu computador estão definidas para um idioma/região região diferente do inglês, especialmente o alemão.
     * A solução varia de acordo com o sistema operacional do seu computador (macOS ou Windows).
     * Para resolver esse problema, procure as orientações mais recentes da <Anchor target="_blank" href="https://support.office.com/en-us/article/import-or-export-text-txt-or-csv-files-5250ac4c-663c-47ce-937b-339e391393ba#ID0EAAFAAA=Office_2016-2010">Microsoft</Anchor> ou de outros fóruns. Use os seguintes termos de pesquisa: alterar o delimitador de arquivos CSV no Excel (macOS ou Windows).

Veja a captura de tela abaixo com um [exemplo de arquivo CSV](https://docs.google.com/spreadsheets/d/e/2PACX-1vQ0oJTWdlNyT1gBHkGaN1QP-tUatugbPBzC2qYVNmjl_T_i3fKo1abYzTp6F7OqGeN_f7bBAJa3hxVz/pub?gid=0&single=true&output=csv) exibido em um editor.

<Image align="center" alt="mceclip1.png" src="https://files.readme.io/1398c5e9bad7a46b697e3b21030e64d656162e33a4a63f39475c64993bbe7a72-360003996197.png" width="672px" />

</Accordion>

<div id="token-for-email-import" />

<Accordion title="Token para importação de e-mail">

O token para importação de e-mail é usado para verificar se o remetente está autorizado a enviar o arquivo do Cost Import.

Os tokens do anunciante e da ad network são diferentes:

* Token do anunciante:
  * O mesmo token é usado para todos os aplicativos da conta.
  * Qualquer usuário da conta pode obter o token.
* Token da ad network:
  * O mesmo token é usado para todos os anunciantes.

Anunciantes e ad networks não devem compartilhar seus tokens entre si!

</Accordion>

<div id="cost-import-permissions-for-ad-networks" />

<Accordion title="Permissões do Cost Import para ad networks">

As ad networks exigem a permissão do anunciante por aplicativo para acessar o Cost Import.

**Para conceder a permissão do Cost Import:**

1. Na AppsFlyer, o **anunciante** precisa acessar o menu lateral e selecionar **Colaborar** > **Integrações ativas.**   
   A página "Parceiros integrados" é exibida.
2. Escolha o parceiro integrado.
3. Acesse a aba de **Permissões**.
4. Ative **Permissões da ad network**, se ainda não fez isso.
5. (Opcional) Adicione os usuários da conta.
6. Ative **Usar Cost Import**.
7. Clique em**Salvar permissões**.

</Accordion>

<div id="troubleshooting-traits-and-limitations" />

## Solução de problemas, características e limitações

<div id="error-messages-and-solutions" />

<Accordion title="Mensagens de erro e soluções">

A tabela abaixo lista todas as mensagens de erro possíveis do Cost Import e suas respectivas soluções.

| Mensagem de erro | Descrição | Solução |
| --- | --- | --- |
| Nenhum dos app IDs fornecidos no arquivo existe na AppsFlyer. Verifique a precisão dos app IDs. | O app ID não existe na conta. | Altere o app ID e reenvie-o. |
| A linha [nome da linha] possui o número errado de colunas. [Número] colunas esperadas, [número] colunas recebidas. | Todas as colunas do arquivo devem ter um valor. | Altere os valores preenchidos no arquivo com base nos headers definidos. |
| Falta "media-source" no header do arquivo. | <ul><li>Falta o header do arquivo "media-source".</li><li>O nome da coluna precisa ser exatamente como está no esquema.</li></ul> | Adicione "media-source" como nome do header. |
| O arquivo pode conter apenas uma fonte de mídia. Várias fontes de mídia encontradas no arquivo: [número de fontes de mídia]. | O arquivo contém mais de uma fonte de mídia. No CSV, linhas vazias ocultas ou linhas inválidas também podem acionar esse erro, mesmo que não estejam visíveis no Excel. | Abra o arquivo em um editor de texto, como o Notepad++, e remova quaisquer linhas vazias ou inválidas. Salve o arquivo e faça upload novamente. Se o arquivo tiver mais de uma fonte de mídia, crie um arquivo para cada uma. |
| O valor fornecido [valor] para [campo] não é válido para esta coluna. | O formato dos dados na coluna está incorreto. Por exemplo, a data é dd-mm-aa em vez de aaaa-mm-dd. | Corrija o formato e reenvie. |
| Várias moedas identificadas para o aplicativo. Use uma moeda única para cada aplicativo no arquivo. Moedas encontradas: %number of currencies%. | Apenas uma moeda pode ser usada para um aplicativo. | Use uma moeda no upload e reenvie. |
| As seguintes colunas no header do arquivo não são compatíveis: [file headers] | O header do arquivo não corresponde ao esquema. Ou seja, o nome da coluna precisa ser exatamente como está no esquema. | Remova as colunas incompatíveis e reenvie. |
| Colunas obrigatórias ausentes no header do arquivo: [file headers] | Falta uma coluna obrigatória no header do arquivo. | Adicione a coluna ausente e seus valores e reenvie. |
| O aplicativo contém uma data futura: [date] | Datas futuras não são permitidas. | Corrija a data para o dia de hoje ou uma data anterior e reenvie. |
| O arquivo está vazio. Não há dados para processar. | O arquivo está vazio. | Preencha os dados no arquivo e reenvie. |
| As duas linhas a seguir apresentam conflito porque têm dimensões idênticas. Forneça uma única linha de investimento por conjunto de dimensões. [conflicting rows] | Existe mais de uma linha com os mesmos campos principais (obrigatórios). | Remova as linhas duplicadas e reenvie. |
| O arquivo pode conter dados somente de uma única conta de anunciante. Diferentes anunciantes encontrados no arquivo: [advertiser names] | O upload de um parceiro não pode ser feito para mais de um anunciante. | Faça upload de um arquivo por anunciante. |
| O aplicativo [app ID] não existe na conta. Verifique o app ID. | O app ID não existe. | Corrija o app ID e reenvie. |
| O código de geolocalização (país) não foi encontrado para o aplicativo [app ID]. Use um código ISO 3166 de 2 letras | A geolocalização não existe. | Corrija a geolocalização e reenvie. |
| O código da moeda não foi encontrado para o aplicativo [app ID]. Use um código ISO 4217 de 3 letras. | A moeda não existe | Altere a moeda para uma moeda válida e reenvie. |
| Ocorreram erros de validação para um ou mais aplicativos no arquivo. Revise as informações do arquivo para obter mais detalhes. | Há mais de um erro no arquivo. | Baixe o arquivo e verifique se há erros. |
| Ocorreu um erro interno ao processar o arquivo. Tente carregá-lo novamente. | <ul><li>Problema de backend ao processar o arquivo.</li><li>Esse problema costuma ser temporário.</li></ul> | Aguarde 1 hora e faça upload novamente. |

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="Características e limitações">

| Caraterística | Observações |
| --- | --- |
| Ad networks | Compatíveis.<br /><br />Exceções:<ul><li>Meta Ads</li><li>X Ads</li><li>ASA</li></ul> |
| Agências | <ul><li>As agências não podem fazer upload de dados. Elas podem preparar seus arquivos e enviá-los ao anunciante para upload.</li><li>Para isso, os arquivos CSV devem conter uma coluna "Agência" com o nome da agência (que é o valor do parâmetro af\_prt). [Ver esquema CSV](/docs/import-cost-data#esquema-csv)</li></ul> |
| Transparência das agências | Indisponível |
| Fuso horário específico do aplicativo | Disponível |
| Moeda específica do aplicativo | Disponível. Os custos da campanha são convertidos para a moeda específica do aplicativo. |
| Nome da campanha | O mesmo nome de campanha não pode ser usado para vários aplicativos, ou o custo de um aplicativo será aplicado a ambos. |
| Nomes dos campos | Se os nomes dos campos na hierarquia da campanha não corresponderem aos nomes dos campos conforme aparecem nos dados de atribuição, eles serão contabilizados separadamente. <br /><br />Por exemplo, se os nomes das campanhas não corresponderem, elas serão consideradas campanhas diferentes, mesmo que tenham os mesmos IDs. |
| Tamanho do arquivo | Ao enviar um arquivo CSV de Cost Import, o limite de tamanho é:<ul><li>Dashboard da AppsFlyer: 2 MB</li><li>E-mail: 5 MB por arquivo</li></ul> |
| Dados orgânicos | Disponíveis |
| Dados não orgânicos | Disponíveis |
| Atualização dos dados | <Anchor target="_blank" href="/marketers/pt/docs/about-data-freshness-and-timezone-support#intraday-during-the-day">Ad spend</Anchor> |
| Dados históricos | Disponíveis. Os custos reportados podem ser revertidos e os dados corrigidos podem ser enviados em até 90 dias. |
| Retargeting | Indisponível. |
| Acesso do usuário à conta | Indisponível para usuários com restrições de geolocalização ou fonte de mídia. |

</Accordion>

<div id="see-also" />

> 📄 **Veja também**
>
> * <Anchor target="_blank" href="/marketers/pt/docs/about-link-structure-and-parameters">Parâmetros e estrutura do link de atribuição</Anchor>
> * Linhas correspondentes

<div data-zendesk-anchors="ad-spend-import=vis%C3%A3o-geral 01H7VYHJ2BN3EFDC4J3YN3P4WM=vis%C3%A3o-geral procedures=instru%C3%A7%C3%B5es h_01HYZBZMNTM0244V4PN6AJ45KR=instru%C3%A7%C3%B5es h_01HYZD52VRTMGJ0BFBFJNGQ50E=prepare-csv-file-with-cost-data ad-spend-csv-schema=esquema-csv 01H7VYHJ2CWF2HWHCTZDEZHT29=esquema-csv csv-format-and-rules=formato-e-regras-csv h_01HYZEDYKCAPTK1WD6VGWTA6PQ=formato-e-regras-csv h_01HYZD52VRWK7D6Q0YBW9SEFK6=upload-file h_01HYZKN3YEPFG8525GFQD0PC5K=email-file h_01HZ4NVKPVHV1KT12V59MZBGPZ=dashboard h_01HZ1SXQQ2CHG77KX96D74J6TQ=cost-import-dashboard h_01HZ4NVKPVSM5ZTG76HJF3GW4J=matched-rows additional-information=informa%C3%A7%C3%B5es-adicionais h_01HYZFNKFEQW13F0BWAG3FZF69=informa%C3%A7%C3%B5es-adicionais h_01HYZFNKFE3AVH1GNGDT511M5B=using-excel-or-google-sheets-to-prepare-csv-file formatting-date-cells-in-excel=formatar-c%C3%A9lulas-de-data 01H7VYHJ2DSWC2J1NY04Q9Q620=formatar-c%C3%A9lulas-de-data formatting-spend-cells-in-excel=formatando-c%C3%A9lulas-de-investimento 01H7VYHJ2DA9JM4Q33V2TF7BD3=formatando-c%C3%A9lulas-de-investimento verify-content-format=verifique-o-formato-do-conte%C3%BAdo h_01HYZJJVC463C141AQ3VY5Z0TQ=verifique-o-formato-do-conte%C3%BAdo h_01HYZFNKFEXK4CYRBZ3ABRCWNJ=token-for-email-import h_01HZ1XV6ZX5FAN9JJPQM9RYD3Z=cost-import-permissions-for-ad-networks troubleshooting-traits-and-limitations=solu%C3%A7%C3%A3o-de-problemas-caracter%C3%ADsticas-e-limita%C3%A7%C3%B5es h_01HZ4PBGAG9R9JMHPXVQC1GX3V=solu%C3%A7%C3%A3o-de-problemas-caracter%C3%ADsticas-e-limita%C3%A7%C3%B5es h_01HZ2859J5P6MFKACKBK46J6GP=error-messages-and-solutions h_01HZ27W0409NF4Y6RNT8WPW8HP=traits-and-limitations h_01KZ8QYNGH1Q6QXQDC14QG96FZ=veja-tamb%C3%A9m" />
