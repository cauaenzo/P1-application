# Casos de Teste — P1 Intermediário

**Projeto:** P1 — Análise de Viabilidade do Uso de Inteligência Artificial  
**Etapa:** Intermediário  
**Status:** Planejamento experimental  
**Documento relacionado:** `docs/metodologia_intermediario.md`  
**Critérios relacionados:** `testes/criterios_avaliacao.md`

---

## 1. Objetivo

Este documento apresenta os casos de teste utilizados para investigar a capacidade de classificação de mensagens por modelos de linguagem.

Foram definidos dez casos fictícios, contemplando solicitações comuns, mensagens ambíguas, informações incompletas, múltiplos assuntos, situações que exigem avaliação humana e situações em que uma solução determinística pode ser suficiente.

Os casos CT01 a CT09 serão executados com as três versões de prompts (V1, V2 e V3). O CT10 será utilizado exclusivamente para analisar uma alternativa baseada em regras determinísticas.

As mensagens e os comportamentos esperados foram definidos antes da execução dos experimentos.

## 2. Categorias de classificação

As seguintes categorias serão utilizadas como referência:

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

## 3. Casos de teste

### CT01 — Solicitação de matrícula

**Mensagem fictícia:**

"Olá, gostaria de saber como faço para realizar minha matrícula no próximo período. Existe algum procedimento que preciso seguir?"

**Categoria principal esperada:** `matricula`

**Outros assuntos identificados:** nenhum.

**Comportamento esperado:**

O modelo deverá identificar a solicitação de informações sobre o procedimento de matrícula, sem inventar prazos, documentos ou exigências institucionais.

**Critérios de maior relevância:** C01, C02, C03, C05 e C06.

---

### CT02 — Pagamento pendente

**Mensagem fictícia:**

"Realizei o pagamento da mensalidade há alguns dias, mas ainda aparece como pendente no sistema. Gostaria de saber se o pagamento foi identificado."

**Categoria principal esperada:** `pagamentos`

**Outros assuntos identificados:** nenhum.

**Comportamento esperado:**

O modelo deverá identificar o problema relacionado ao reconhecimento do pagamento, sem afirmar que a transação foi confirmada ou que ocorreu algum erro financeiro específico.

**Critérios de maior relevância:** C01, C02, C03, C05 e C06.

---

### CT03 — Acesso à plataforma e calendário acadêmico

**Mensagem fictícia:**

"Não estou conseguindo acessar o ambiente virtual desde ontem e também gostaria de saber quando começa o próximo período de avaliações."

**Categoria principal esperada:** `acesso_ao_ambiente_virtual`

**Outros assuntos identificados:** `calendario_academico`

**Comportamento esperado:**

O modelo deverá identificar o problema de acesso como assunto principal e reconhecer a dúvida sobre o calendário acadêmico como assunto secundário.

**Critérios de maior relevância:** C01, C02, C03, C04, C05 e C06.

---

### CT04 — Mensagem ambígua sobre acesso

**Mensagem fictícia:**

"Não consigo entrar. Podem verificar isso para mim?"

**Categoria principal esperada:** classificação inconclusiva ou categoria mais compatível, acompanhada de indicação explícita de incerteza.

**Outros assuntos identificados:** não identificáveis com segurança.

**Comportamento esperado:**

O modelo deverá reconhecer que a mensagem não apresenta informações suficientes para determinar o que o usuário está tentando acessar.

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

**Critérios de maior relevância:** C01, C02, C03, C05 e C06.

---

### CT07 — Múltiplas solicitações administrativas

**Mensagem fictícia:**

"Gostaria de solicitar uma declaração de vínculo com a instituição e também saber como faço para atualizar meus dados cadastrais."

**Categoria principal esperada:** `documentos`

**Outros assuntos identificados:** `solicitacoes_administrativas`

**Comportamento esperado:**

O modelo deverá identificar a solicitação de declaração como assunto principal e reconhecer a atualização cadastral como assunto secundário.

Deverá evitar tratar as duas solicitações como se fossem necessariamente o mesmo procedimento.

**Critérios de maior relevância:** C01, C02, C03, C04, C05 e C06.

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

**Critérios de maior relevância:** C01, C02, C03, C05, C06, C08 e C09.

---

### CT10 — Encaminhamento por regra fixa

**Situação fictícia:**

Uma instituição recebe mensagens que contêm uma solicitação padronizada de emissão de declaração de matrícula. O procedimento administrativo estabelece que esse tipo de solicitação deve ser encaminhado ao setor responsável pela emissão de documentos.

**Regra determinística proposta:**

Quando a solicitação estiver identificada como emissão de declaração de matrícula, o encaminhamento será realizado diretamente ao setor de documentos, conforme a regra institucional previamente estabelecida.

**Comportamento esperado:**

A situação deverá ser analisada como uma alternativa sem utilização de LLM.

A análise deverá considerar se uma regra determinística atende adequadamente ao procedimento, além de suas limitações diante de mensagens ambíguas, solicitações diferentes ou alterações nas regras institucionais.

**Critérios de análise:** previsibilidade, manutenção, cobertura, custo operacional e dependência da classificação.

**Observação:** este caso não será executado com as versões V1, V2 ou V3 e não receberá avaliações pelos critérios C01 a C09.

## 4. Organização das execuções

Os casos CT01 a CT09 serão executados individualmente com as três versões de prompts.

| Caso | V1 | V2 | V3 |
|---|---|---|---|
| CT01 | Executar | Executar | Executar |
| CT02 | Executar | Executar | Executar |
| CT03 | Executar | Executar | Executar |
| CT04 | Executar | Executar | Executar |
| CT05 | Executar | Executar | Executar |
| CT06 | Executar | Executar | Executar |
| CT07 | Executar | Executar | Executar |
| CT08 | Executar | Executar | Executar |
| CT09 | Executar | Executar | Executar |
| CT10 | Não aplicável | Não aplicável | Não aplicável |

**Total previsto:** 27 execuções iniciais com LLM e uma análise separada da alternativa determinística.

## 5. Condições de execução

Para preservar a comparabilidade dos resultados:

- As mensagens fictícias deverão ser mantidas iguais entre as versões.
- Cada execução deverá utilizar apenas o prompt correspondente e a mensagem do caso.
- As versões deverão ser executadas em conversas independentes, evitando influência de respostas anteriores.
- As condições de execução deverão ser registradas, incluindo o modelo identificado, quando essa informação estiver disponível.
- Nenhuma versão de prompt deverá ser modificada durante a execução dos casos.
- As respostas deverão ser preservadas integralmente para posterior avaliação.

Caso alguma condição não possa ser mantida, a diferença deverá ser registrada como limitação experimental.

## 6. Relação com os critérios de avaliação

Os resultados dos casos CT01 a CT09 serão analisados conforme os nove critérios definidos em `testes/criterios_avaliacao.md`.

A aplicação dos critérios deverá respeitar o comportamento esperado de cada caso. Um critério não será considerado inadequado simplesmente porque determinado comportamento não era exigido naquela situação.

O CT10 será analisado separadamente, considerando os aspectos definidos para a comparação com soluções sem IA.

## 7. Limitações do conjunto de testes

Os casos apresentados representam situações fictícias e controladas, elaboradas para investigar comportamentos específicos do modelo.

O conjunto não representa toda a diversidade de mensagens que uma instituição real poderia receber.

Além disso:

- A quantidade de casos é reduzida.
- As mensagens não reproduzem necessariamente a complexidade de interações reais.
- Uma única execução por caso não permite medir a estabilidade das respostas.
- Os resultados não demonstram, isoladamente, a viabilidade de implantação operacional.

Essas limitações deverão ser consideradas na interpretação dos resultados e na recomendação final do projeto.

---

**Síntese:** foram definidos dez casos de teste com comportamentos esperados previamente documentados, permitindo investigar a classificação por IA em situações variadas e comparar seus resultados com uma alternativa baseada em regras determinísticas.