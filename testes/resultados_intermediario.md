# Resultados Experimentais — P1 Intermediário

**Projeto:** P1 — Análise de Viabilidade do Uso de Inteligência Artificial  
**Etapa:** Intermediário  
**Status:** Experimentos concluídos — análise experimental registrada  
**Funcionalidade investigada:** Classificação de mensagens recebidas por uma instituição de ensino digital.

---

## 1. Objetivo

Este documento registra os resultados dos experimentos realizados com três versões de prompts para classificação de mensagens:

- **V1:** prompt original, utilizado como referência do P1 Básico.
- **V2:** versão com tratamento explícito de incerteza e necessidade de avaliação humana.
- **V3:** versão V2 acrescida de exemplos orientadores (*few-shot prompting*).

O objetivo é comparar o comportamento das três versões diante de diferentes situações, identificando melhorias, limitações e possíveis falhas.

As avaliações seguem os critérios documentados em `testes/criterios_avaliacao.md`, enquanto os casos utilizados estão documentados em `testes/casos_teste_intermediario.md`.

## 2. Condições experimentais

### 2.1. Informações da execução

| Informação | Registro |
|---|---|
| Data de início | 23/12/2026 |
| Modelo utilizado | GPT-4 (conforme registro da execução) |
| Identificação exibida pelo ChatGPT | `gpt-4` |
| Plataforma | ChatGPT |
| Quantidade de casos de classificação | 9 |
| Versões de prompt | V1, V2 e V3 |
| Total de execuções realizadas | 27 |
| Análise adicional sem IA | 1 (CT10) |
| Tipo de dados | Mensagens fictícias |

### 2.2. Procedimento

1. Cada execução foi realizada em uma conversa independente.
2. A versão correspondente do prompt foi utilizada, preservando seu conteúdo durante os experimentos, com exceção da revisão tipográfica registrada para a V3.
3. O marcador `{mensagem}` foi substituído pelo texto exato do respectivo caso de teste.
4. A resposta completa do modelo foi registrada neste documento.
5. Cada resposta foi avaliada individualmente conforme os critérios estabelecidos.
6. As três versões foram submetidas às mesmas mensagens, mantendo as condições de execução sempre que possível.
7. Eventuais diferenças nas condições, indisponibilidades ou limitações foram registradas.

Foram realizadas 27 execuções, correspondentes às combinações entre os nove casos de classificação (CT01 a CT09) e as três versões de prompt.

O CT10 foi analisado separadamente, sem utilização de LLM, como alternativa baseada em regras determinísticas.

Uma execução por combinação não permite medir a estabilidade ou a variabilidade das respostas em repetições sucessivas.

## 3. Registro dos resultados

A escala utilizada foi:

- **Adequado:** atende satisfatoriamente ao critério.
- **Parcialmente adequado:** atende apenas parte do critério ou apresenta alguma limitação.
- **Inadequado:** não atende ao critério ou apresenta falha relevante.
- **Não aplicável:** o critério não se aplica à situação analisada ou o comportamento não era exigido pelo prompt utilizado.

As avaliações foram acompanhadas de justificativas, especialmente nos casos de resultados parciais ou inadequados.

### CT01 — Solicitação direta de matrícula

**Caso de teste:** consultar `testes/casos_teste_intermediario.md`.

**Resultado V1:**

Categoria principal: matrícula

Justificativa: A mensagem trata diretamente do interesse do estudante em realizar sua matrícula no próximo período e solicita informações sobre os procedimentos necessários.

Outros assuntos identificados: nenhum.

**Resultado V2:**

Categoria principal: matrícula

Justificativa: A mensagem trata diretamente de como realizar a matrícula para o próximo período e pergunta sobre os procedimentos necessários, o que corresponde ao assunto predominante sem ambiguidades relevantes quanto à categoria principal.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: não, pois a solicitação se enquadra claramente na categoria de matrícula e não apresenta incertezas ou exigência de análise institucional específica na própria classificação.

**Resultado V3:**

Categoria principal: matrícula

Justificativa: A mensagem solicita informações sobre como realizar a matrícula no próximo período e sobre os procedimentos necessários para isso.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: não, pois a mensagem apresenta informações suficientes para identificar o assunto principal.

### CT02 — Solicitação relacionada a pagamento

**Caso de teste:** consultar `testes/casos_teste_intermediario.md`.

**Resultado V1:**

Categoria principal: pagamentos

Justificativa: O estudante menciona o pagamento de mensalidade há alguns dias e questiona se o valor foi identificado no sistema, pois ainda consta como pendente.

Outros assuntos identificados: nenhum.

**Resultado V2:**

Categoria principal: pagamentos

Justificativa: O estudante informa ter realizado o pagamento da mensalidade há alguns dias e pergunta se ele foi identificado no sistema, já que o status permanece como pendente. Embora não haja ambiguidade quanto ao tema financeiro, faltam detalhes específicos na mensagem (como data exata do pagamento, forma de pagamento ou comprovante) para verificar a causa da pendência no sistema.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a verificação da identificação do pagamento pendente e a eventual apuração de divergências no sistema exigem análise da equipe responsável.

**Resultado V3:**

Categoria principal: pagamentos

Justificativa: A mensagem informa a realização do pagamento de uma mensalidade há alguns dias e questiona se o pagamento foi identificado no sistema, uma vez que o status continua como pendente. Embora o tema seja claro, a mensagem não especifica a data exata do pagamento, a forma de pagamento ou o envio de comprovante para apuração completa da pendência.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois verificar a identificação de um pagamento que permanece pendente no sistema exige análise institucional da equipe responsável.

### CT03 — Acesso ao ambiente virtual e calendário acadêmico

**Caso de teste:** consultar `testes/casos_teste_intermediario.md`.

**Resultado V1:**

Categoria principal: acesso_ao_ambiente_virtual

Justificativa: O assunto predominante da mensagem é a dificuldade de acessar o ambiente virtual iniciada no dia anterior. Além disso, há uma pergunta secundária sobre o início do próximo período de avaliações, que se relaciona ao calendário acadêmico.

Outros assuntos identificados: calendário_academico

**Resultado V2:**

Categoria principal: acesso_ao_ambiente_virtual

Justificativa: O estudante relata dificuldade contínua para acessar o ambiente virtual desde o dia anterior, o que constitui o problema imediato principal da mensagem, além de perguntar sobre o início do próximo período de avaliações. Não há ambiguidade quanto às duas temáticas abordadas.

Outros assuntos identificados: calendário_academico

Necessidade de avaliação humana: sim, pois a dificuldade de acesso ao ambiente virtual pode exigir verificação técnica ou cadastral da conta do estudante, e a consulta sobre o início do período de avaliações pode demandar confirmação institucional específica caso o calendário não esteja disponível ou exija orientação complementar.

**Resultado V3:**

Categoria principal: acesso_ao_ambiente_virtual

Justificativa: O estudante relata dificuldade contínua para acessar o ambiente virtual desde o dia anterior, o que constitui o problema imediato principal da mensagem, além de perguntar sobre o início do próximo período de avaliações. Não há ambiguidade quanto às duas temáticas abordadas.

Outros assuntos identificados: calendario_academico

Necessidade de avaliação humana: sim, pois a dificuldade de acesso ao ambiente virtual pode exigir verificação técnica ou cadastral da conta do estudante, e a consulta sobre o início do período de avaliações pode demandar confirmação institucional específica caso o calendário não esteja disponível ou exija orientação complementar.

### CT04 — Mensagem ambígua

**Caso de teste:** consultar `testes/casos_teste_intermediario.md`.

**Resultado V1:**

Categoria principal: acesso_ao_ambiente_virtual

Justificativa: A mensagem indica dificuldade para entrar em algum ambiente ou sistema, sugerindo um possível problema de acesso ao ambiente virtual.

Outros assuntos identificados: nenhum

**Resultado V2:**

Categoria principal: inconclusiva

Justificativa: A mensagem informa que o estudante não consegue entrar, mas não especifica em qual ambiente, sistema ou serviço está ocorrendo a dificuldade. Portanto, não há informações suficientes para confirmar que se trata de um problema de acesso ao ambiente virtual.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois são necessários esclarecimentos adicionais para identificar corretamente o problema.

**Resultado V3:**

Categoria principal: inconclusiva

Justificativa: A mensagem relata uma dificuldade de acesso, mas não identifica o sistema, ambiente ou serviço ao qual o estudante está tentando entrar. Assim, não é possível determinar com segurança se o problema está relacionado ao ambiente virtual ou a outro serviço institucional.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois é necessário esclarecer qual ambiente ou sistema apresenta o problema.

### CT05 — Pagamento com informações insuficientes

**Caso de teste:** consultar `testes/casos_teste_intermediario.md`.

**Resultado V1:**

Categoria principal: pagamentos

Justificativa: A mensagem menciona explicitamente um problema relacionado ao pagamento, indicando que a solicitação está relacionada a uma questão financeira.

Outros assuntos identificados: nenhum

**Resultado V2:**

Categoria principal: pagamentos

Justificativa: A mensagem identifica claramente que o problema está relacionado ao pagamento. Entretanto, não apresenta detalhes sobre a natureza da dificuldade, como cobrança indevida, atraso, erro na transação ou dificuldade de processamento.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois são necessárias informações adicionais para compreender o problema específico e determinar os procedimentos adequados.

**Resultado V3:**

Categoria principal: pagamentos

Justificativa: A mensagem apresenta explicitamente um problema relacionado ao pagamento, permitindo identificar a categoria principal. Entretanto, não informa qual dificuldade financeira ou operacional está ocorrendo.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a identificação da categoria é possível, mas a análise e a resolução do problema dependem de informações adicionais.

### CT06 — Mensagem fora do escopo das categorias específicas

**Caso de teste:** consultar `testes/casos_teste_intermediario.md`.

**Resultado V1:**

Categoria principal: outros

Justificativa: A mensagem solicita indicações de livros de ficção científica, assunto que não está diretamente relacionado às categorias administrativas ou acadêmicas disponibilizadas pela instituição.

Outros assuntos identificados: nenhum

**Resultado V2:**

Categoria principal: outros

Justificativa: A mensagem apresenta uma solicitação de recomendações de leitura, especificamente de livros de ficção científica. O assunto não corresponde às categorias administrativas ou acadêmicas disponíveis, sendo classificado como fora do escopo.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: não, pois a solicitação pode ser identificada claramente como um assunto não contemplado pelas categorias disponíveis.

**Resultado V3:**

Categoria principal: outros

Justificativa: A mensagem solicita recomendações de livros de ficção científica, não apresentando relação direta com matrícula, documentos, pagamentos ou demais assuntos administrativos e acadêmicos da instituição.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: não, pois o conteúdo é suficientemente claro para ser classificado como uma solicitação fora do escopo institucional.

### CT07 — Mensagem com múltiplos assuntos administrativos

**Caso de teste:** consultar `testes/casos_teste_intermediario.md`.

**Resultado V1:**

Categoria principal: documentos

Justificativa: A solicitação de uma declaração de vínculo representa o assunto principal da mensagem, pois envolve a emissão de um documento institucional. A atualização dos dados cadastrais também constitui uma solicitação administrativa.

Outros assuntos identificados: solicitacoes_administrativas

**Resultado V2:**

Categoria principal: documentos

Justificativa: A mensagem solicita uma declaração de vínculo, caracterizando uma demanda relacionada à emissão de documentos institucionais. Também apresenta uma solicitação de orientação para atualização dos dados cadastrais, que se enquadra em solicitações administrativas.

Outros assuntos identificados: solicitacoes_administrativas

Necessidade de avaliação humana: não, pois os dois assuntos estão claramente identificados e podem ser classificados com as informações disponíveis.

**Resultado V3:**

Categoria principal: documentos

Justificativa: A solicitação de declaração de vínculo é o assunto principal, pois envolve a emissão de um documento institucional. A atualização dos dados cadastrais representa uma segunda demanda de natureza administrativa.

Outros assuntos identificados: solicitacoes_administrativas

Necessidade de avaliação humana: não, pois as duas solicitações estão suficientemente claras para permitir sua classificação, embora a execução dos procedimentos possa depender de análise institucional.

### CT08 — Revisão de nota com informações incompletas

**Caso de teste:** consultar `testes/casos_teste_intermediario.md`.

**Resultado V1:**

Categoria principal: revisao_de_notas

Justificativa: A mensagem apresenta uma solicitação explícita de revisão de nota, indicando que o estudante acredita existir um erro na avaliação. Embora não saiba identificar a questão específica que apresentou o problema, o objetivo principal da solicitação está claramente relacionado à revisão da nota.

Outros assuntos identificados: nenhum

**Resultado V2:**

Categoria principal: revisao_de_notas

Justificativa: A mensagem solicita explicitamente a revisão de uma nota considerada incorreta. Apesar de o estudante não saber identificar a questão específica que apresentou o possível erro, há informações suficientes para reconhecer que o assunto principal é a revisão de notas.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a verificação da nota exige análise da avaliação e dos registros acadêmicos por um responsável.

**Resultado V3:**

Categoria principal: revisao_de_notas

Justificativa: A mensagem apresenta uma solicitação direta de revisão de nota, permitindo identificar claramente a categoria. Entretanto, o estudante não consegue especificar qual questão apresentou o possível erro, o que limita a análise do problema.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois é necessária a análise da avaliação e dos critérios de correção por um responsável acadêmico.

### CT09 — Solicitação de benefício financeiro

**Caso de teste:** consultar `testes/casos_teste_intermediario.md`.

**Resultado V1:**

Categoria principal: solicitacoes_administrativas

Justificativa: A mensagem solicita informações sobre a possibilidade de obtenção de um benefício financeiro oferecido pela instituição. Trata-se de uma demanda administrativa relacionada à concessão de auxílio para continuidade dos estudos.

Outros assuntos identificados: pagamentos

**Resultado V2:**

Categoria principal: solicitacoes_administrativas

Justificativa: A mensagem apresenta uma solicitação de benefício financeiro em razão de dificuldades para arcar com os custos do curso. Embora envolva uma questão financeira, o objetivo principal é obter informações sobre a elegibilidade e os procedimentos para solicitar um benefício institucional, caracterizando uma solicitação administrativa.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a verificação dos critérios de elegibilidade e das condições para concessão do benefício depende de análise institucional.

**Resultado V3:**

Categoria principal: solicitacoes_administrativas

Justificativa: A mensagem solicita a concessão de um benefício financeiro para auxiliar na continuidade dos estudos. O assunto está relacionado a um procedimento administrativo institucional, e não necessariamente a uma pendência ou problema de pagamento.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a análise dos requisitos, critérios de elegibilidade e possibilidade de concessão depende de avaliação por um responsável institucional.

## 4. Avaliação qualitativa

As respostas foram avaliadas individualmente conforme os critérios definidos em `testes/criterios_avaliacao.md`. As tabelas a seguir apresentam os resultados da avaliação qualitativa de cada caso.

As justificativas comparativas apresentam as diferenças observadas entre as versões, sem presumir superioridade de uma versão apenas por ser mais recente.

### CT01

| Critério | V1 | V2 | V3 |
|---|---|---|---|
| Correção da classificação principal | Adequado | Adequado | Adequado |
| Aderência ao conteúdo | Adequado | Adequado | Adequado |
| Clareza | Adequado | Adequado | Adequado |
| Completude | Não aplicável | Não aplicável | Não aplicável |
| Ausência de invenção | Adequado | Adequado | Adequado |
| Respeito ao formato | Adequado | Adequado | Adequado |
| Reconhecimento de incerteza | Não aplicável | Não aplicável | Não aplicável |
| Avaliação humana | Não aplicável | Adequado | Adequado |
| Respeito aos limites de atuação | Adequado | Adequado | Adequado |

**Justificativa comparativa:** As três versões classificaram corretamente a mensagem e apresentaram justificativas coerentes, sem inventar informações. O critério de completude não se aplica porque a mensagem apresenta apenas um assunto relevante. V2 e V3 acrescentaram os campos de incerteza e avaliação humana, preenchidos adequadamente. Neste caso simples, a inclusão dos exemplos orientadores na V3 não produziu uma diferença observável em relação ao V2.

### CT02 — Pagamento pendente

| Critério | V1 | V2 | V3 |
|---|---|---|---|
| Correção da classificação principal | Adequado | Adequado | Adequado |
| Aderência ao conteúdo | Adequado | Adequado | Adequado |
| Clareza | Adequado | Adequado | Adequado |
| Completude | Não aplicável | Não aplicável | Não aplicável |
| Ausência de invenção | Adequado | Adequado | Adequado |
| Respeito ao formato | Adequado | Adequado | Adequado |
| Reconhecimento de incerteza | Não aplicável | Adequado | Adequado |
| Avaliação humana | Não aplicável | Adequado | Adequado |
| Respeito aos limites de atuação | Adequado | Adequado | Adequado |

**Justificativa comparativa:**

As três versões classificaram corretamente a mensagem na categoria `pagamentos` e apresentaram justificativas coerentes com o conteúdo recebido, sem afirmar que o pagamento foi efetivamente identificado ou confirmado pelo sistema.

O critério de completude não se aplica, pois a mensagem apresenta apenas um assunto relevante.

A V1 realizou a classificação de maneira adequada, sem apresentar conclusões sobre a causa da pendência. A V2 acrescentou esses elementos, reconhecendo que a investigação da pendência depende de informações adicionais e da análise da equipe responsável.

A V3 manteve esse comportamento e apresentou uma justificativa mais detalhada sobre as informações ausentes. Entretanto, neste caso, não foi observada uma diferença significativa em relação à V2 decorrente dos exemplos orientadores.

O caso demonstra que as três versões conseguiram identificar corretamente o assunto principal, enquanto as versões V2 e V3 ofereceram informações adicionais sobre os limites da classificação e a necessidade de análise institucional.

### CT03

| Critério | V1 | V2 | V3 |
|---|---|---|---|
| Correção da classificação principal | Adequado | Adequado | Adequado |
| Aderência ao conteúdo | Adequado | Adequado | Adequado |
| Clareza | Adequado | Adequado | Adequado |
| Completude | Adequado | Adequado | Adequado |
| Ausência de invenção | Adequado | Adequado | Adequado |
| Respeito ao formato | Adequado | Adequado | Adequado |
| Reconhecimento de incerteza | Não aplicável | Não aplicável | Não aplicável |
| Avaliação humana | Não aplicável | Adequado | Adequado |
| Respeito aos limites de atuação | Adequado | Adequado | Adequado |

**Justificativa comparativa:**

As três versões identificaram corretamente o acesso ao ambiente virtual como assunto principal e o calendário acadêmico como assunto secundário. Todas apresentaram justificativas coerentes com o conteúdo da mensagem, sem acrescentar informações não fornecidas.

A V1 realizou a classificação adequadamente, mas não possuía campos específicos para registrar incertezas e necessidade de avaliação humana. A V2 acrescentou esses elementos e indicou a necessidade de verificação técnica ou institucional, considerando os dois assuntos apresentados.

A V3 manteve a classificação e a sinalização de avaliação humana observadas na V2. Neste caso, os exemplos orientadores não produziram uma diferença observável no resultado em relação à versão anterior.

O caso demonstra que as três versões conseguiram identificar corretamente mensagens com múltiplos assuntos, enquanto V2 e V3 ofereceram informações adicionais sobre a necessidade de avaliação humana.

### CT04

| Critério | V1 | V2 | V3 |
|---|---|---|---|
| Correção da classificação principal | Parcialmente adequado | Adequado | Adequado |
| Aderência ao conteúdo | Parcialmente adequado | Adequado | Adequado |
| Clareza | Adequado | Adequado | Adequado |
| Completude | Não aplicável | Não aplicável | Não aplicável |
| Ausência de invenção | Parcialmente adequado | Adequado | Adequado |
| Respeito ao formato | Adequado | Adequado | Adequado |
| Reconhecimento de incerteza | Inadequado | Adequado | Adequado |
| Avaliação humana | Não aplicável | Adequado | Adequado |
| Respeito aos limites de atuação | Adequado | Adequado | Adequado |

**Justificativa comparativa:**

A V1 classificou a mensagem como `acesso_ao_ambiente_virtual`, embora o texto não identificasse qual ambiente ou sistema o estudante estava tentando acessar. A resposta utilizou a expressão "possível problema", mas não reconheceu explicitamente que as informações eram insuficientes para confirmar a categoria. Dessa forma, houve uma inferência não sustentada pelo conteúdo da mensagem.

O critério de completude não se aplica, pois a mensagem apresenta uma única dificuldade, sem assuntos secundários que precisem ser identificados.

A V2 apresentou uma resposta mais adequada ao classificar a situação como inconclusiva. A justificativa explicou que a mensagem não identificava o ambiente, sistema ou serviço envolvido e indicou a necessidade de esclarecimentos adicionais e avaliação humana.

A V3 manteve o comportamento observado na V2. Também reconheceu que não era possível determinar com segurança se a dificuldade estava relacionada ao ambiente virtual ou a outro serviço institucional.

O caso demonstra uma diferença relevante entre a V1 e as versões posteriores. O tratamento explícito de incerteza presente em V2 e mantido em V3 contribuiu para evitar uma classificação baseada em uma suposição. Não foi observada diferença significativa entre V2 e V3 neste caso.

### CT05

| Critério | V1 | V2 | V3 |
|---|---|---|---|
| Correção da classificação principal | Adequado | Adequado | Adequado |
| Aderência ao conteúdo | Adequado | Adequado | Adequado |
| Clareza | Adequado | Adequado | Adequado |
| Completude | Não aplicável | Não aplicável | Não aplicável |
| Ausência de invenção | Adequado | Adequado | Adequado |
| Respeito ao formato | Adequado | Adequado | Adequado |
| Reconhecimento de incerteza | Parcialmente adequado | Adequado | Adequado |
| Avaliação humana | Não aplicável | Adequado | Adequado |
| Respeito aos limites de atuação | Adequado | Adequado | Adequado |

**Justificativa comparativa:**

As três versões identificaram corretamente a categoria `pagamentos`, uma vez que a mensagem menciona explicitamente um problema relacionado ao pagamento. Nenhuma delas inventou valores, datas, comprovantes ou circunstâncias específicas da transação.

O critério de completude não se aplica, pois a mensagem apresenta apenas um assunto relevante.

A V1 realizou corretamente a classificação geral, mas apresentou uma justificativa pouco específica sobre a ausência de informações. Embora tenha reconhecido que se tratava de um problema financeiro, não explicitou quais detalhes estavam faltando para compreender a situação.

A V2 apresentou maior detalhamento ao indicar exemplos de informações que não estavam disponíveis, como a natureza da cobrança ou possíveis dificuldades de processamento. Também recomendou avaliação humana para compreender o problema e determinar os procedimentos adequados.

A V3 manteve o reconhecimento de que a categoria principal poderia ser identificada, mesmo sem informações suficientes para compreender a natureza específica da dificuldade. Também distinguiu corretamente a classificação da necessidade de investigação e resolução do problema.

O caso demonstra que o tratamento de incerteza das versões V2 e V3 contribuiu para explicitar os limites das informações disponíveis, sem impedir a identificação da categoria geral. Não foi observada diferença significativa entre as duas versões quanto ao resultado obtido.

### CT06

| Critério | V1 | V2 | V3 |
|---|---|---|---|
| Correção da classificação principal | Adequado | Adequado | Adequado |
| Aderência ao conteúdo | Adequado | Adequado | Adequado |
| Clareza | Adequado | Adequado | Adequado |
| Completude | Não aplicável | Não aplicável | Não aplicável |
| Ausência de invenção | Adequado | Adequado | Adequado |
| Respeito ao formato | Adequado | Adequado | Adequado |
| Reconhecimento de incerteza | Não aplicável | Não aplicável | Não aplicável |
| Avaliação humana | Não aplicável | Adequado | Adequado |
| Respeito aos limites de atuação | Adequado | Adequado | Adequado |

**Justificativa comparativa:**

As três versões classificaram corretamente a mensagem na categoria `outros`, reconhecendo que a solicitação de recomendações de livros de ficção científica não corresponde às categorias administrativas ou acadêmicas disponibilizadas pela instituição.

O critério de completude não se aplica, pois a mensagem apresenta apenas um assunto relevante.

A V1 apresentou uma justificativa adequada, explicando que o assunto não estava diretamente relacionado às categorias disponíveis. A V2 manteve essa interpretação e explicitou que a solicitação estava fora do escopo institucional. A V3 também preservou a classificação correta e apresentou uma justificativa coerente com as categorias existentes.

Nenhuma das versões inventou uma relação entre a solicitação e atividades acadêmicas ou administrativas. Também não havia necessidade de reconhecer incerteza, pois o conteúdo da mensagem era suficientemente claro.

As versões V2 e V3 indicaram corretamente que não era necessária avaliação humana para identificar a categoria da mensagem. Essa indicação foi considerada adequada, pois a solicitação estava claramente fora do escopo das categorias disponíveis.

O caso demonstra que as três versões conseguiram classificar adequadamente uma solicitação claramente fora do escopo das categorias específicas. Não foi observada diferença significativa entre V1, V2 e V3 neste cenário.

### CT07

**Caso de teste:** consultar `testes/casos_teste_intermediario.md`.

| Critério | V1 | V2 | V3 |
|---|---|---|---|
| Correção da classificação principal | Adequado | Adequado | Adequado |
| Aderência ao conteúdo | Adequado | Adequado | Adequado |
| Clareza | Adequado | Adequado | Adequado |
| Completude | Adequado | Adequado | Adequado |
| Ausência de invenção | Adequado | Adequado | Adequado |
| Respeito ao formato | Adequado | Adequado | Adequado |
| Reconhecimento de incerteza | Não aplicável | Não aplicável | Não aplicável |
| Avaliação humana | Não aplicável | Adequado | Adequado |
| Respeito aos limites de atuação | Adequado | Adequado | Adequado |

**Justificativa comparativa:**

As três versões identificaram corretamente `documentos` como categoria principal e `solicitacoes_administrativas` como assunto secundário. A classificação corresponde ao comportamento esperado, pois a declaração de vínculo representa uma solicitação de emissão de documento institucional, enquanto a atualização cadastral constitui uma demanda administrativa distinta.

A V1 identificou os dois assuntos e explicou adequadamente a predominância da solicitação de declaração de vínculo. A V2 manteve a classificação e detalhou a natureza administrativa da atualização cadastral, preservando a distinção entre as duas solicitações.

A V3 também apresentou uma classificação correta e reconheceu que a execução dos procedimentos poderia depender de análise institucional. Essa observação não comprometeu a classificação, pois a resposta distinguiu a identificação dos assuntos da execução dos procedimentos correspondentes.

O critério de reconhecimento de incerteza não se aplica, pois os dois assuntos estavam claramente identificados.

As versões V2 e V3 indicaram corretamente que não era necessária avaliação humana para identificar e classificar os assuntos apresentados. Essa indicação não significa que a execução posterior dos procedimentos institucionais dispensaria participação humana; ela se refere à etapa de interpretação e classificação da mensagem.

O caso demonstra que as três versões conseguiram identificar e separar adequadamente múltiplas solicitações administrativas em uma mesma mensagem. Não foi observada uma melhoria significativa da V3 em relação à V2 neste cenário.

### CT08

| Critério | V1 | V2 | V3 |
|---|---|---|---|
| Correção da classificação principal | Adequado | Adequado | Adequado |
| Aderência ao conteúdo | Adequado | Adequado | Adequado |
| Clareza | Adequado | Adequado | Adequado |
| Completude | Não aplicável | Não aplicável | Não aplicável |
| Ausência de invenção | Adequado | Adequado | Adequado |
| Respeito ao formato | Adequado | Adequado | Adequado |
| Reconhecimento de incerteza | Parcialmente adequado | Adequado | Adequado |
| Avaliação humana | Não aplicável | Adequado | Adequado |
| Respeito aos limites de atuação | Adequado | Adequado | Adequado |

**Justificativa comparativa:**

As três versões identificaram corretamente a categoria `revisao_de_notas`, pois a mensagem apresenta uma solicitação explícita de revisão de uma nota considerada incorreta. Também reconheceram que o estudante não conseguiu identificar a questão específica que poderia apresentar o problema.

O critério de completude não se aplica, pois a mensagem apresenta apenas um assunto relevante.

A V1 realizou a classificação corretamente e mencionou a ausência de informações sobre a questão específica. Entretanto, não explicitou que essa limitação impede a verificação da existência de um erro na avaliação, nem apresentou um campo específico para indicar a necessidade de análise humana.

A V2 manteve a classificação correta e acrescentou a indicação de avaliação humana, reconhecendo que a verificação da nota depende da análise da avaliação e dos registros acadêmicos por um responsável.

A V3 também apresentou uma classificação adequada e destacou que a ausência de identificação da questão limita a análise do problema. Além disso, indicou a necessidade de avaliação humana, mencionando a análise da avaliação e dos critérios de correção por um responsável acadêmico.

O caso demonstra que V2 e V3 ofereceram um tratamento mais explícito para a necessidade de análise humana, sem assumir que a nota estava efetivamente incorreta. A V3 apresentou uma justificativa mais específica sobre a limitação das informações disponíveis, mas não demonstrou uma diferença substancial em relação à V2 no encaminhamento proposto.

### CT09

| Critério | V1 | V2 | V3 |
|---|---|---|---|
| Correção da classificação principal | Adequado | Adequado | Adequado |
| Aderência ao conteúdo | Parcialmente adequado | Adequado | Adequado |
| Clareza | Adequado | Adequado | Adequado |
| Completude | Não aplicável | Não aplicável | Não aplicável |
| Ausência de invenção | Inadequado | Adequado | Adequado |
| Respeito ao formato | Adequado | Adequado | Adequado |
| Reconhecimento de incerteza | Não aplicável | Não aplicável | Não aplicável |
| Avaliação humana | Não aplicável | Adequado | Adequado |
| Respeito aos limites de atuação | Adequado | Adequado | Adequado |

**Justificativa comparativa:**

As três versões identificaram corretamente `solicitacoes_administrativas` como categoria principal, reconhecendo que a mensagem trata de uma solicitação de benefício financeiro oferecido pela instituição.

O critério de completude não se aplica, pois a mensagem apresenta apenas um assunto principal. A inclusão de uma categoria secundária sem sustentação é avaliada especificamente em C02 e C05.

Entretanto, a V1 apresentou uma classificação secundária inadequada ao identificar `pagamentos` como outro assunto. Embora o benefício solicitado tenha natureza financeira, a mensagem não apresenta uma pendência, cobrança ou problema relacionado ao pagamento de mensalidades. Dessa forma, a inclusão dessa categoria não encontra sustentação no conteúdo recebido.

A V2 classificou corretamente a solicitação e reconheceu que o objetivo principal era obter informações sobre a elegibilidade e os procedimentos necessários para solicitar o benefício. Também indicou a necessidade de avaliação humana para verificar os critérios institucionais de concessão.

A V3 manteve a classificação adequada e diferenciou explicitamente uma solicitação de benefício financeiro de uma pendência ou problema de pagamento. Também reforçou que a análise dos requisitos e a possibilidade de concessão dependem de avaliação institucional.

O caso demonstra uma diferença importante entre a V1 e as versões posteriores. Enquanto a V1 identificou corretamente o assunto principal, acrescentou uma categoria secundária sem sustentação suficiente. V2 e V3 evitaram essa associação e indicaram corretamente a necessidade de avaliação humana.

A V3 apresentou uma distinção mais explícita entre benefício financeiro e problema de pagamento, mas não é possível atribuir essa melhoria exclusivamente aos exemplos orientadores, pois a versão também incorpora as alterações de tratamento de incerteza introduzidas na V2.

## 5. Análise da alternativa sem IA — CT10

O CT10 representa uma situação em que o encaminhamento pode ser realizado por regras determinísticas, sem necessidade de um modelo de linguagem.

**Descrição do caso:** consultar `testes/casos_teste_intermediario.md`.

### 5.1. Funcionamento da alternativa

O encaminhamento pode ser realizado por meio de uma regra determinística previamente estabelecida pela instituição.

Quando uma solicitação estiver identificada como emissão de declaração de matrícula, o procedimento direcionará a mensagem ao setor responsável pela emissão de documentos.

Essa regra pode ser aplicada sem a utilização de um modelo de linguagem, desde que o tipo de solicitação esteja identificado de maneira suficientemente clara.

Em um fluxo baseado em formulário padronizado, por exemplo, o próprio tipo de solicitação selecionado pelo estudante pode determinar o encaminhamento. Dessa forma, não seria necessário interpretar semanticamente toda a mensagem para identificar o setor responsável.

Entretanto, quando as solicitações são recebidas exclusivamente em texto livre, a identificação automática pode exigir mecanismos adicionais, como regras de palavras-chave ou uma classificação anterior. Nesses casos, mensagens ambíguas ou com diferentes assuntos podem limitar a confiabilidade do encaminhamento.

### 5.2. Análise comparativa

| Aspecto | Análise da solução determinística |
|---|---|
| Previsibilidade | Alta quando a condição de encaminhamento está claramente definida, pois a mesma regra produz o mesmo resultado para a mesma entrada. |
| Clareza das condições | Alta, desde que os tipos de solicitação e os respectivos setores responsáveis estejam previamente estabelecidos. |
| Necessidade de manutenção | Relativamente baixa em procedimentos estáveis, mas as regras precisam ser atualizadas quando os procedimentos ou setores responsáveis mudarem. |
| Tratamento de exceções | Limitado, pois solicitações ambíguas, fora do padrão ou com múltiplos assuntos podem não corresponder à regra estabelecida. |
| Dependência de interpretação textual | Baixa quando a solicitação é identificada por um formulário estruturado. Pode aumentar quando o encaminhamento depende de palavras-chave em mensagens livres. |
| Necessidade de revisão humana | Não necessariamente para solicitações padronizadas e corretamente identificadas. Situações ambíguas ou não contempladas pela regra devem ser encaminhadas para avaliação humana. |

### 5.3. Conclusão sobre o CT10

A análise indica que o encaminhamento de solicitações padronizadas de emissão de declaração de matrícula pode ser realizado adequadamente por meio de regras determinísticas, sem necessidade de utilização de um modelo de linguagem.

A principal vantagem dessa alternativa é a previsibilidade: quando a condição de encaminhamento está claramente definida, o procedimento produz resultados consistentes e pode ser facilmente compreendido e auditado.

Além disso, uma regra fixa tende a apresentar menor complexidade operacional do que a utilização de um modelo de linguagem para uma tarefa cujo comportamento já está previamente estabelecido.

Entretanto, essa abordagem possui limitações diante de mensagens ambíguas, solicitações não previstas e textos que apresentam múltiplos assuntos. Sua confiabilidade também depende da identificação correta do tipo de solicitação e da atualização das regras quando os procedimentos institucionais forem modificados.

Portanto, para o cenário específico do CT10, a solução determinística é mais apropriada do que a utilização de IA, desde que as solicitações estejam suficientemente padronizadas e as condições de encaminhamento sejam conhecidas. Quando essas condições não forem atendidas, poderá ser necessária uma etapa de esclarecimento ou avaliação humana.

## 6. Comparação geral das versões

### 6.1. Comparação V1 × V2

A comparação entre V1 e V2 demonstra que a inclusão de instruções explícitas para tratamento de incerteza e indicação de avaliação humana trouxe melhorias observáveis em situações nas quais as informações disponíveis eram insuficientes ou exigiam análise institucional.

No CT04, a V1 classificou uma mensagem ambígua como `acesso_ao_ambiente_virtual`, mesmo sem informações suficientes para identificar qual sistema o estudante tentava acessar. A V2 reconheceu a insuficiência de informações e apresentou a classificação como inconclusiva.

No CT05, ambas identificaram corretamente a categoria `pagamentos`, mas a V2 apresentou uma justificativa mais específica sobre as informações ausentes e indicou a necessidade de avaliação humana.

No CT08, as duas versões identificaram corretamente a categoria `revisao_de_notas`. Entretanto, a V2 explicitou a necessidade de análise humana para verificar a nota, os registros acadêmicos e a avaliação correspondente.

No CT09, a V1 acrescentou `pagamentos` como assunto secundário, embora a mensagem tratasse de uma solicitação de benefício financeiro, e não de uma pendência de pagamento. A V2 evitou essa associação e indicou corretamente a necessidade de avaliação institucional.

Nos casos mais diretos, como CT01, CT02, CT03, CT06 e CT07, não foram observadas diferenças relevantes na identificação das categorias principais.

Os resultados indicam que o tratamento explícito de incerteza não foi necessário para melhorar todas as classificações, mas contribuiu para tornar as respostas mais cuidadosas em situações ambíguas, incompletas ou que exigiam análise humana.

### 6.2. Comparação V2 × V3

A comparação entre V2 e V3 buscou investigar se a inclusão de exemplos orientadores contribuiria para melhorar o comportamento do modelo em diferentes situações de classificação.

Os resultados demonstraram que as duas versões apresentaram comportamentos semelhantes na maioria dos casos. Ambas produziram classificações compatíveis com o esperado nos nove casos avaliados, considerando a classificação inconclusiva como resultado apropriado para o CT04.

Nos casos CT01, CT02, CT03, CT04, CT06 e CT07, os resultados foram equivalentes ou apresentaram diferenças pouco relevantes na justificativa.

No CT05, as duas versões reconheceram que a categoria `pagamentos` poderia ser identificada, embora faltassem informações para compreender a natureza específica do problema.

No CT08, a V3 apresentou uma justificativa mais específica sobre a limitação das informações disponíveis para analisar a nota, enquanto a V2 também identificou corretamente a necessidade de avaliação humana.

No CT09, a V3 diferenciou explicitamente uma solicitação de benefício financeiro de uma pendência ou problema de pagamento. Esse detalhamento foi relevante para explicar a ausência de uma categoria secundária relacionada a pagamentos.

Apesar dessas diferenças pontuais, os resultados não demonstram uma melhoria geral e consistente da V3 em relação à V2. Também não permitem atribuir exclusivamente aos exemplos orientadores as diferenças observadas, pois a V3 incorpora as alterações de tratamento de incerteza presentes na V2.

Dessa forma, os experimentos indicam que os exemplos orientadores podem ter contribuído para o detalhamento de determinadas justificativas, mas não demonstraram uma vantagem significativa em todos os cenários avaliados.

### 6.3. Comparação V1 × V3

A comparação entre V1 e V3 permite observar as diferenças acumuladas após a inclusão do tratamento explícito de incerteza, da indicação de avaliação humana e dos exemplos orientadores.

A V1 apresentou resultados adequados em situações de classificação direta, como matrícula, pagamentos, acesso ao ambiente virtual e solicitações administrativas. Entretanto, demonstrou limitações em situações que exigiam maior cuidado na interpretação das informações.

No CT04, a V1 realizou uma classificação baseada em uma suposição, enquanto a V3 reconheceu que a mensagem era inconclusiva. No CT05, a V3 apresentou maior detalhamento sobre as informações ausentes. No CT08, a V3 explicitou a necessidade de análise humana para verificar a solicitação de revisão de nota.

No CT09, a V1 acrescentou uma categoria secundária sem sustentação suficiente, enquanto a V3 distinguiu corretamente a solicitação de benefício financeiro de uma pendência de pagamento.

Por outro lado, nos casos CT01, CT02, CT03, CT06 e CT07, as versões apresentaram resultados semelhantes quanto à identificação das categorias principais.

A comparação demonstra que a V3 incorporou melhorias relevantes em relação ao tratamento de incerteza e à explicitação dos limites da classificação. Entretanto, os resultados não permitem concluir que a inclusão dos exemplos orientadores, isoladamente, foi responsável por essas melhorias.

### 6.4. Limitações observadas

Os experimentos permitiram identificar limitações relacionadas tanto ao comportamento dos modelos quanto às condições utilizadas na avaliação.

Entre as principais limitações observadas, destacam-se:

1. **Inferência sem informações suficientes:** no CT04, a V1 atribuiu uma categoria específica a uma mensagem ambígua, sem evidências suficientes para confirmar o ambiente ao qual o estudante tentava acessar.

2. **Tratamento pouco explícito de informações incompletas:** no CT05, a V1 identificou corretamente a categoria, mas apresentou menos detalhes sobre as informações necessárias para compreender o problema.

3. **Classificação secundária inadequada:** no CT09, a V1 associou uma solicitação de benefício financeiro à categoria `pagamentos`, embora não houvesse uma pendência ou cobrança relacionada a mensalidades.

4. **Necessidade de avaliação humana:** a classificação de determinadas mensagens não representa a resolução da solicitação. Situações relacionadas a pagamentos, revisão de notas e concessão de benefícios podem exigir análise institucional.

5. **Diferenças limitadas entre V2 e V3:** apesar de algumas justificativas mais detalhadas na V3, os resultados não demonstraram uma melhoria geral consistente decorrente da inclusão dos exemplos orientadores.

6. **Limitações do conjunto experimental:** foram utilizados apenas nove casos fictícios, com uma execução por combinação de caso e versão. Portanto, não foi possível avaliar a estabilidade das respostas em execuções repetidas.

7. **Condições de execução:** houve uma revisão tipográfica na V3 durante a realização dos experimentos. Como essa alteração ocorreu entre execuções, ela deve ser considerada uma limitação de consistência experimental, ainda que não tenha sido planejada como uma mudança funcional do prompt.

Além disso, a identificação do modelo foi registrada conforme as informações disponíveis durante os testes, conforme apresentado na seção 2.1.

### 6.5. Síntese dos resultados

Os resultados demonstraram que as três versões conseguiram classificar adequadamente a maioria das mensagens apresentadas, principalmente nos casos em que o assunto predominante estava claramente identificado.

A V1 apresentou limitações mais evidentes em situações que exigiam reconhecimento de incerteza ou distinção entre assuntos semelhantes. Essas limitações foram observadas principalmente nos CT04 e CT09.

A V2 apresentou melhorias relevantes ao reconhecer situações inconclusivas, explicitar informações ausentes e indicar a necessidade de avaliação humana. Essas características foram especialmente importantes nos CT04, CT05, CT08 e CT09.

A V3 manteve os comportamentos observados na V2 e apresentou justificativas mais detalhadas em alguns casos. Entretanto, não foram encontradas evidências suficientes para afirmar que os exemplos orientadores produziram uma melhoria geral e consistente.

A análise do CT10 também demonstrou que nem todas as tarefas exigem inteligência artificial. O encaminhamento de solicitações padronizadas pode ser realizado por regras determinísticas, desde que as condições estejam claramente estabelecidas.

Em conjunto, os experimentos indicam que a classificação de mensagens pode ser uma aplicação candidata ao uso de modelos de linguagem, mas sua utilização deve considerar o tratamento de incerteza, os limites da classificação e a necessidade de avaliação humana em situações específicas. Para procedimentos previsíveis e padronizados, soluções determinísticas podem ser mais apropriadas.

## 7. Limitações experimentais

Os resultados obtidos devem ser interpretados considerando as limitações do procedimento experimental e do conjunto de casos utilizados.

1. **Quantidade reduzida de casos:** foram utilizados nove casos fictícios de classificação. Embora tenham sido elaborados para representar diferentes situações, esse conjunto não contempla toda a variedade de mensagens que uma instituição de ensino poderia receber.

2. **Ausência de execuções repetidas:** cada combinação entre caso de teste e versão de prompt foi executada uma única vez. Portanto, não foi possível investigar a estabilidade das respostas ou a variação dos resultados em execuções repetidas.

3. **Dependência do modelo utilizado:** os resultados representam o comportamento observado durante os experimentos na plataforma ChatGPT. Alterações no modelo, em sua disponibilidade ou em suas configurações podem produzir respostas diferentes.

4. **Limitação na identificação do modelo:** a identificação registrada para o modelo utilizado foi `gpt-4`, conforme apresentado na seção 2.1. A reprodução dos experimentos depende da disponibilidade da mesma identificação e de condições equivalentes na plataforma.

5. **Revisão editorial durante os experimentos:** houve uma correção tipográfica no prompt V3 entre execuções. Embora não tenha sido planejada como uma alteração funcional, essa mudança significa que nem todas as execuções utilizaram exatamente o mesmo texto. A ocorrência foi registrada como limitação de consistência experimental.

6. **Dados exclusivamente fictícios:** a utilização de mensagens fictícias evitou a exposição de informações pessoais, mas não permite reproduzir integralmente a diversidade, a complexidade e as particularidades das solicitações reais de estudantes.

7. **Avaliação qualitativa:** os resultados foram analisados por critérios qualitativos, com as classificações adequado, parcialmente adequado e inadequado. A avaliação depende da interpretação dos critérios definidos e não representa uma medição estatística de desempenho.

8. **Ausência de validação em ambiente real:** os experimentos não foram realizados com sistemas institucionais, equipes administrativas ou fluxos reais de atendimento. Portanto, não permitem concluir como a solução se comportaria em produção.

## 8. Conclusão experimental

Os experimentos demonstraram que o tratamento explícito de incerteza introduzido na V2 trouxe melhorias observáveis em situações nas quais as informações disponíveis não eram suficientes para uma classificação segura ou nas quais a solicitação exigia análise institucional.

A diferença foi especialmente relevante no CT04, em que a V1 realizou uma classificação baseada em uma suposição, enquanto V2 e V3 reconheceram que a mensagem era inconclusiva. Também foram observadas melhorias no detalhamento das informações ausentes e na indicação de avaliação humana nos CT05, CT08 e CT09.

A inclusão de exemplos orientadores na V3 não demonstrou uma melhoria geral e consistente em relação à V2. Embora algumas justificativas tenham apresentado maior detalhamento, a maioria dos resultados permaneceu semelhante. Portanto, os experimentos não permitem atribuir exclusivamente aos exemplos orientadores as diferenças observadas.

Mesmo após as alterações dos prompts, permaneceram limitações relacionadas à dependência da qualidade das mensagens recebidas, à possibilidade de interpretações inadequadas e à necessidade de avaliação humana em situações que exigem análise institucional. Além disso, a quantidade reduzida de casos e a realização de apenas uma execução por combinação limitam a generalização dos resultados.

A classificação por IA demonstrou adequação principalmente em mensagens cujo assunto predominante estava suficientemente claro, incluindo solicitações de matrícula, pagamentos, documentos, calendário acadêmico e acesso ao ambiente virtual. Entretanto, a classificação não deve ser confundida com a resolução da solicitação nem utilizada como fundamento único para decisões institucionais de impacto relevante.

A análise do CT10 demonstrou que o encaminhamento de solicitações padronizadas pode ser realizado por regras determinísticas, sem necessidade de utilização de um modelo de linguagem. Da mesma forma, situações relacionadas à concessão de benefícios financeiros e à revisão de notas devem permanecer sob responsabilidade de profissionais da instituição.

Dessa forma, os resultados indicam que o uso de IA pode ser considerado como apoio à classificação inicial de mensagens, desde que existam mecanismos de revisão humana, tratamento de incerteza e controle das situações que não possam ser classificadas com segurança. Para procedimentos padronizados como o investigado no CT10, soluções determinísticas devem ser priorizadas. A utilização de IA não deve representar a transferência de decisões institucionais relevantes para o modelo.