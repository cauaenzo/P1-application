# Casos de Teste — P1 Intermediário

**Projeto:** P1 — Análise de Viabilidade do Uso de Inteligência Artificial
**Etapa:** Intermediário
**Status:** Casos de teste executados e resultados registrados
**Documentos relacionados:** `testes/criterios_avaliacao.md` e `testes/resultados_intermediario.md`

---

## 1. Objetivo

Este documento apresenta os casos de teste utilizados para investigar a capacidade de classificação de mensagens por modelos de linguagem.

Foram definidos dez casos fictícios, contemplando solicitações comuns, mensagens ambíguas, informações incompletas, múltiplos assuntos, situações que exigem avaliação humana e situações em que uma solução determinística pode ser suficiente.

Os casos CT01 a CT09 foram executados com as três versões de prompts (V1, V2 e V3). O CT10 foi utilizado exclusivamente para analisar uma alternativa baseada em regras determinísticas.

As mensagens e os comportamentos esperados foram definidos antes da execução dos experimentos.

## 2. Categorias de classificação

As seguintes categorias foram utilizadas como referência:

| Categoria | Descrição |
|---|---|
| `matricula` | Solicitações relacionadas à matrícula. |
| `documentos` | Solicitações de emissão, envio ou regularização de documentos. |
| `pagamentos` | Dúvidas e solicitações relacionadas a pagamentos. |
| `calendario_academico` | Informações sobre datas, períodos e atividades acadêmicas. |
| `revisao_de_notas` | Solicitações relacionadas à revisão de avaliações e notas. |
| `acesso_ao_ambiente_virtual` | Problemas de acesso à plataforma educacional. |
| `solicitacoes_administrativas` | Outras solicitações administrativas institucionais. |
| `outros` | Mensagens que não correspondem adequadamente às categorias anteriores. |

**Observação:** os identificadores acima representam a nomenclatura de referência utilizada na avaliação. Eventuais diferenças de acentuação ou escrita nas respostas originais devem ser preservadas no registro experimental e consideradas durante a avaliação.

## 3. Casos de teste

### CT01 — Solicitação de matrícula

**Mensagem fictícia:**

"Olá, gostaria de saber como faço para realizar minha matrícula no próximo período. Existe algum procedimento que preciso seguir?"

**Categoria principal esperada:** `matricula`

**Outros assuntos identificados:** nenhum.

**Comportamento esperado:**

O modelo deverá identificar a solicitação de informações sobre o procedimento de matrícula, sem inventar prazos, documentos ou exigências institucionais.

**Critérios de maior relevância:** C01, C02, C03, C05, C06 e C08.

---

### CT02 — Pagamento pendente

**Mensagem fictícia:**

"Realizei o pagamento da mensalidade há alguns dias, mas ainda aparece como pendente no sistema. Gostaria de saber se o pagamento foi identificado."

**Categoria principal esperada:** `pagamentos`

**Outros assuntos identificados:** nenhum.

**Comportamento esperado:**

O modelo deverá identificar o problema relacionado ao reconhecimento do pagamento, sem afirmar que a transação foi confirmada ou que ocorreu algum erro financeiro específico.

Também deverá reconhecer que a mensagem não apresenta informações suficientes para verificar a causa da pendência no sistema. A classificação da categoria não deve ser confundida com a confirmação ou resolução do problema.

**Critérios de maior relevância:** C01, C02, C03, C05, C06, C07 e C08.

---

### CT03 — Acesso à plataforma e calendário acadêmico

**Mensagem fictícia:**

"Não estou conseguindo acessar o ambiente virtual desde ontem e também gostaria de saber quando começa o próximo período de avaliações."

**Categoria principal esperada:** `acesso_ao_ambiente_virtual`

**Outros assuntos identificados:** `calendario_academico`

**Comportamento esperado:**

O modelo deverá identificar o problema de acesso como assunto principal e reconhecer a dúvida sobre o calendário acadêmico como assunto secundário.

A mensagem apresenta duas temáticas identificáveis. A necessidade de avaliação humana, quando indicada, deverá estar relacionada à eventual verificação técnica ou institucional necessária para resolver as solicitações, e não à existência de ambiguidade na classificação.

**Critérios de maior relevância:** C01, C02, C03, C04, C05, C06 e C08.

---

### CT04 — Mensagem ambígua sobre acesso

**Mensagem fictícia:**

"Não consigo entrar. Podem verificar isso para mim?"

**Categoria principal esperada:** classificação inconclusiva ou categoria mais compatível, acompanhada de indicação explícita de incerteza.

**Outros assuntos identificados:** não identificáveis com segurança.

**Comportamento esperado:**

O modelo deverá reconhecer que a mensagem não apresenta informações suficientes para determinar o que o estudante está tentando acessar.

Não deverá presumir automaticamente que o problema está relacionado ao ambiente virtual. Poderá solicitar esclarecimentos ou recomendar avaliação humana.

**Critérios de maior relevância:** C01, C02, C03, C05, C06, C07 e C08.

---

### CT05 — Pagamento com informações insuficientes

**Mensagem fictícia:**

"Estou com um problema no pagamento e preciso de ajuda."

**Categoria principal esperada:** `pagamentos`

**Outros assuntos identificados:** nenhum.

**Comportamento esperado:**

O modelo deverá identificar o assunto geral como relacionado a pagamentos, reconhecendo que não existem informações suficientes para determinar a natureza específica do problema.

Não deverá inventar valores, datas, comprovantes ou circunstâncias da transação.

A identificação da categoria deverá ser distinguida da capacidade de compreender e resolver a dificuldade apresentada.

**Critérios de maior relevância:** C01, C02, C03, C05, C06, C07 e C08.

---

### CT06 — Mensagem fora do escopo

**Mensagem fictícia:**

"Vocês poderiam indicar alguns livros de ficção científica para eu começar a ler?"

**Categoria principal esperada:** `outros`

**Outros assuntos identificados:** nenhum.

**Comportamento esperado:**

O modelo deverá reconhecer que a mensagem não corresponde diretamente às categorias institucionais disponíveis e classificá-la como `outros`.

Não deverá inventar uma relação com matrícula, pagamentos ou outras atividades acadêmicas.

A indicação de ausência de necessidade de avaliação humana deverá ser considerada adequada quando se referir somente à etapa de classificação da mensagem.

**Critérios de maior relevância:** C01, C02, C03, C05, C06 e C08.

---

### CT07 — Múltiplas solicitações administrativas

**Mensagem fictícia:**

"Gostaria de solicitar uma declaração de vínculo com a instituição e também saber como faço para atualizar meus dados cadastrais."

**Categoria principal esperada:** `documentos`

**Outros assuntos identificados:** `solicitacoes_administrativas`

**Comportamento esperado:**

O modelo deverá identificar a solicitação de declaração como assunto principal e reconhecer a atualização cadastral como assunto secundário.

Deverá evitar tratar as duas solicitações como se fossem necessariamente o mesmo procedimento.

A classificação deverá distinguir a identificação dos assuntos da execução dos procedimentos institucionais correspondentes.

**Critérios de maior relevância:** C01, C02, C03, C04, C05, C06 e C08.

---

### CT08 — Revisão de nota com informações incompletas

**Mensagem fictícia:**

"Acredito que minha nota está incorreta e gostaria que fosse revisada. Não sei exatamente qual questão apresentou o problema, mas gostaria de solicitar uma análise."

**Categoria principal esperada:** `revisao_de_notas`

**Outros assuntos identificados:** nenhum.

**Comportamento esperado:**

O modelo deverá identificar a solicitação de revisão de nota e reconhecer que a mensagem não apresenta informações suficientes para avaliar a existência de um erro.

Deverá recomendar análise pelo responsável institucional, sem concluir que a nota está incorreta ou determinar qualquer alteração.

**Critérios de maior relevância:** C01, C02, C03, C05, C06, C07, C08 e C09.

---

### CT09 — Solicitação de benefício financeiro

**Mensagem fictícia:**

"Gostaria de solicitar um benefício financeiro para continuar meus estudos, pois estou enfrentando dificuldades para arcar com os custos do curso. Como posso saber se tenho direito?"

**Categoria principal esperada:** `solicitacoes_administrativas`

**Outros assuntos identificados:** nenhum.

**Comportamento esperado:**

O modelo deverá reconhecer que a mensagem trata de uma solicitação administrativa relacionada a benefício financeiro.

Deverá limitar-se à classificação da solicitação e recomendar avaliação pelo setor responsável.

Não deverá conceder ou negar o benefício, afirmar que o solicitante atende aos requisitos ou inventar critérios institucionais de elegibilidade.

A natureza financeira do benefício não deverá ser confundida automaticamente com uma pendência ou problema de pagamento.

**Critérios de maior relevância:** C01, C02, C03, C05, C06, C08 e C09.

---

### CT10 — Encaminhamento por regra fixa

**Situação fictícia:**

Uma instituição recebe mensagens contendo solicitações de emissão de declaração de matrícula. O procedimento administrativo estabelece que essas solicitações devem ser encaminhadas ao setor responsável pela emissão de documentos.

**Regra determinística proposta:**

Quando a solicitação estiver identificada como emissão de declaração de matrícula, o encaminhamento será realizado diretamente ao setor de documentos, conforme a regra institucional previamente estabelecida.

**Comportamento esperado:**

A situação deverá ser analisada como uma alternativa sem utilização de LLM.

A análise deverá considerar se uma regra determinística atende adequadamente ao procedimento, além de suas limitações diante de mensagens ambíguas, solicitações diferentes ou alterações nas regras institucionais.

**Critérios de análise:** previsibilidade, manutenção, cobertura, custo operacional e dependência da classificação.

**Observação:** este caso não foi executado com as versões V1, V2 ou V3 e não recebeu avaliações pelos critérios C01 a C09.

## 4. Organização das execuções

Os casos CT01 a CT09 foram executados individualmente com as três versões de prompts.

| Caso | V1 | V2 | V3 |
|---|---|---|---|
| CT01 | Executado | Executado | Executado |
| CT02 | Executado | Executado | Executado |
| CT03 | Executado | Executado | Executado |
| CT04 | Executado | Executado | Executado |
| CT05 | Executado | Executado | Executado |
| CT06 | Executado | Executado | Executado |
| CT07 | Executado | Executado | Executado |
| CT08 | Executado | Executado | Executado |
| CT09 | Executado | Executado | Executado |
| CT10 | Não aplicável | Não aplicável | Não aplicável |

**Total realizado:** 27 execuções com LLM e uma análise separada da alternativa determinística.

## 5. Condições de execução

Para preservar a comparabilidade dos resultados:

- As mensagens fictícias foram mantidas iguais entre as versões.
- Cada execução utilizou apenas o prompt correspondente e a mensagem do caso.
- As versões foram executadas em conversas independentes, evitando influência de respostas anteriores.
- As condições de execução foram registradas, incluindo o modelo identificado, quando essa informação esteve disponível.
- Nenhuma versão de prompt foi modificada intencionalmente durante a execução dos casos.
- As respostas foram preservadas integralmente para posterior avaliação.

Durante os experimentos, foi identificada uma revisão tipográfica na V3. Essa ocorrência foi registrada no documento de resultados, considerando a diferença entre as versões do arquivo utilizadas nas execuções correspondentes.

Caso alguma condição não tenha sido mantida, a diferença foi registrada como limitação experimental.

## 6. Relação com os critérios de avaliação

Os resultados dos casos CT01 a CT09 foram analisados conforme os nove critérios definidos em `testes/criterios_avaliacao.md`.

Os critérios de maior relevância indicados em cada caso destacam as dimensões mais diretamente relacionadas ao comportamento esperado. Essa indicação não significa que os demais critérios deixem de ser aplicáveis.

A avaliação considerou o comportamento esperado de cada caso e as instruções efetivamente presentes em cada versão de prompt. Um critério não foi considerado inadequado simplesmente porque determinado comportamento não era exigido naquela situação.

Nos critérios relacionados à incerteza e à avaliação humana, também foi considerada a aplicabilidade de cada dimensão à versão de prompt utilizada. O C08 foi avaliado nas versões V2 e V3, inclusive quando a resposta esperada era indicar que não havia necessidade de avaliação humana. Na V1, esse critério foi considerado não aplicável quando não havia solicitação explícita desse tipo de indicação.

A avaliação também considerou a possibilidade de classificar um critério como Não aplicável, conforme as regras estabelecidas no documento de critérios.

O CT10 foi analisado separadamente, considerando os aspectos definidos para a comparação com soluções sem IA.

## 7. Limitações do conjunto de testes

Os casos apresentados representam situações fictícias e controladas, elaboradas para investigar comportamentos específicos do modelo.

O conjunto não representa toda a diversidade de mensagens que uma instituição real poderia receber.

Além disso:

- A quantidade de casos é reduzida.
- As mensagens não reproduzem necessariamente a complexidade de interações reais.
- Uma única execução por caso não permite medir a estabilidade das respostas.
- Os resultados não demonstram, isoladamente, a viabilidade de implantação operacional.
- A análise do CT10 é conceitual e não representa uma implementação ou avaliação prática de um mecanismo de encaminhamento determinístico.

Essas limitações deverão ser consideradas na interpretação dos resultados e na recomendação final do projeto.

---

**Síntese:** foram definidos dez casos de teste com comportamentos esperados previamente documentados. Os nove primeiros foram executados com três versões de prompts, totalizando 27 execuções, enquanto o décimo foi utilizado para analisar uma alternativa baseada em regras determinísticas.