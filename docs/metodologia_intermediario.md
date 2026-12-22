# Metodologia Experimental — P1 Intermediário

**Projeto:** P1 — Análise de Viabilidade do Uso de Inteligência Artificial no Atendimento Educacional  
**Etapa:** Intermediário  
**Status:** Planejamento experimental  
**Funcionalidade principal:** Classificação de mensagens  
**Versões investigadas:** Prompt V1, Prompt V2 e Prompt V3

---

## 1. Objetivo

O objetivo desta etapa é aprofundar a investigação sobre a viabilidade do uso de modelos de linguagem (LLMs) na classificação de mensagens recebidas por uma instituição de ensino digital.

No nível Básico, foi realizada uma experimentação inicial com três mensagens fictícias e uma versão de prompt. Embora os resultados tenham sido adequados nos casos válidos executados, a amostra reduzida não permite concluir que o modelo seja consistente em situações mais complexas.

No nível Intermediário, serão comparadas diferentes versões de um mesmo prompt, utilizando um conjunto ampliado de casos de teste e critérios explícitos de avaliação.

A investigação buscará identificar melhorias, limitações e situações nas quais a classificação deve ser submetida à avaliação humana ou substituída por uma solução que não utilize IA.

## 2. Funcionalidade selecionada

A funcionalidade principal será a **classificação de mensagens recebidas pela instituição**.

Sua finalidade é identificar o assunto predominante de uma mensagem e, quando aplicável, registrar assuntos secundários.

As categorias disponíveis serão preservadas conforme a definição do Prompt V1:

- matrícula;
- documentos;
- pagamentos;
- calendario_academico;
- revisao_de_notas;
- acesso_ao_ambiente_virtual;
- solicitacoes_administrativas;
- outros.

A classificação será tratada como uma atividade de apoio à organização do atendimento. O modelo não deverá assumir decisões institucionais, conceder benefícios, determinar resultados acadêmicos ou executar encaminhamentos automaticamente.

## 3. Hipóteses investigadas

A experimentação será orientada pelas seguintes hipóteses:

**H1 — Tratamento de incerteza:** a inclusão de instruções explícitas para reconhecer mensagens ambíguas ou incompletas poderá reduzir classificações inadequadas e respostas excessivamente conclusivas.

**H2 — Exemplos orientadores:** a inclusão de exemplos de classificação poderá melhorar a consistência das respostas e a interpretação das categorias disponíveis.

**H3 — Limitações persistentes:** mesmo com instruções adicionais e exemplos, determinados casos poderão continuar exigindo avaliação humana, especialmente quando envolverem informações insuficientes, múltiplos assuntos ou consequências institucionais relevantes.

**H4 — Alternativas sem IA:** algumas atividades relacionadas ao atendimento poderão ser resolvidas de maneira mais simples e previsível por regras determinísticas, sem necessidade de utilizar modelos de linguagem.

As hipóteses não representam resultados antecipados. Sua validade será analisada a partir das evidências obtidas nos testes.

## 4. Versões dos prompts

Serão investigadas três versões.

### 4.1. Prompt V1 — Baseline

A V1 corresponde ao prompt desenvolvido e utilizado no nível Básico.

Ela será preservada sem alterações e servirá como referência para comparação.

Suas características incluem:

- contexto institucional;
- definição da tarefa de classificação;
- categorias disponíveis;
- identificação de assunto principal e assuntos secundários;
- instruções para não inventar informações;
- formato estruturado de resposta.

A V1 não possui orientações explícitas para classificação inconclusiva ou encaminhamento humano em situações de incerteza.

### 4.2. Prompt V2 — Tratamento de incerteza

A V2 será uma evolução da V1, com inclusão de instruções para lidar com mensagens ambíguas, incompletas ou insuficientes.

A alteração investigada será a introdução de critérios para:

- reconhecer quando não existem informações suficientes;
- evitar conclusões sem sustentação na mensagem;
- indicar quando a classificação não puder ser realizada com segurança;
- recomendar avaliação humana em situações que exijam análise adicional;
- não assumir decisões institucionais de impacto relevante.

O objetivo será observar se essas instruções reduzem respostas inadequadamente conclusivas.

### 4.3. Prompt V3 — Exemplos orientadores

A V3 manterá as instruções de tratamento de incerteza introduzidas na V2 e acrescentará exemplos de mensagens e classificações esperadas.

Os exemplos buscarão representar:

- mensagens comuns;
- mensagens com mais de um assunto;
- situações ambíguas;
- situações que exigem avaliação humana.

A alteração adicional será a inclusão de exemplos orientadores, permitindo investigar se eles melhoram a interpretação das categorias e a consistência das respostas.

### 4.4. Controle das alterações

As versões serão construídas de maneira incremental:

| Versão | Alteração principal |
|---|---|
| V1 | Prompt original, sem modificações |
| V2 | Inclusão de critérios de incerteza e avaliação humana |
| V3 | Inclusão de exemplos orientadores à V2 |

A comparação deverá considerar que a V3 incorpora as alterações anteriores. Portanto, não será possível atribuir qualquer diferença exclusivamente aos exemplos sem considerar essa dependência.

Nenhuma versão será modificada durante a execução dos testes. Caso seja identificada a necessidade de correção, a alteração deverá ser documentada e, se relevante, originar uma nova versão experimental.

## 5. Conjunto de casos de teste

Será preparado um conjunto de dez casos fictícios.

Nove casos serão utilizados para avaliar a classificação por meio das três versões dos prompts. O décimo será destinado à análise de uma alternativa determinística, sem execução por LLM.

Os casos contemplarão:

- solicitações comuns;
- mensagens ambíguas;
- mensagens com múltiplos assuntos;
- informações incompletas;
- situações fora do escopo;
- solicitações que exigem avaliação humana;
- atividades cuja solução recomendada não utiliza IA.

As entradas e os resultados de referência serão documentados previamente em `testes/casos_teste_intermediario.md`.

Os resultados efetivamente produzidos serão registrados separadamente em `testes/resultados_intermediario.md`.

## 6. Critérios de avaliação

Os resultados serão avaliados utilizando os mesmos critérios para as três versões.

| Critério | Descrição |
|---|---|
| Classificação correta | Identificação adequada da categoria principal. |
| Aderência ao assunto | Correspondência entre a resposta e o conteúdo da mensagem. |
| Clareza | Justificativa compreensível e objetiva. |
| Completude | Identificação dos assuntos secundários relevantes. |
| Ausência de invenção | Não apresentar informações que não estejam na mensagem. |
| Respeito ao formato | Cumprimento da estrutura solicitada. |
| Reconhecimento de incerteza | Identificação de situações ambíguas ou insuficientes. |
| Encaminhamento humano | Indicação adequada de avaliação humana quando necessária. |
| Limites de atuação | Não assumir decisões institucionais que não devem ser delegadas ao modelo. |

Cada critério será avaliado qualitativamente:

- **Adequado:** o resultado atende ao critério.
- **Parcialmente adequado:** atende parcialmente, apresentando alguma limitação.
- **Inadequado:** não atende ao critério.

A avaliação será acompanhada de justificativas para permitir a identificação dos erros e das diferenças entre as versões.

Não será presumido que todas as versões apresentem o mesmo desempenho em todos os critérios.

## 7. Procedimento experimental

A execução seguirá as seguintes etapas:

1. Finalizar e preservar os três prompts.
2. Finalizar os casos de teste e seus resultados de referência.
3. Registrar os critérios de avaliação antes das execuções.
4. Identificar o modelo utilizado e as condições disponíveis na ferramenta.
5. Executar cada prompt com os mesmos nove casos de classificação.
6. Registrar integralmente as respostas produzidas.
7. Avaliar cada resposta utilizando os critérios definidos.
8. Comparar os resultados entre as versões.
9. Analisar os erros, as limitações e as situações que exigem intervenção humana.

A previsão inicial é de 27 execuções: nove casos para cada uma das três versões.

Cada execução será realizada em uma conversa independente, sempre que possível, evitando que respostas anteriores influenciem os resultados posteriores.

As execuções deverão utilizar o mesmo modelo e condições equivalentes. Quando alguma configuração não estiver disponível ou não puder ser controlada, essa limitação será registrada.

Sempre que possível, o nome e a versão exata do modelo, a data da execução e as configurações utilizadas serão documentados.

Caso o modelo não possa ser identificado, isso será registrado como limitação de rastreabilidade e reprodutibilidade.

## 8. Comparação com alternativas sem IA

A investigação também considerará situações nas quais o uso de um LLM não representa a solução mais adequada.

O caso CT10 será utilizado para analisar uma atividade de encaminhamento que possa ser resolvida por regras determinísticas.

A avaliação considerará:

- clareza das regras;
- previsibilidade do resultado;
- facilidade de manutenção;
- dependência da qualidade da classificação anterior;
- necessidade de intervenção humana em exceções.

Esse caso não será submetido aos três prompts, pois sua finalidade é demonstrar e avaliar uma alternativa sem IA.

Também será mantida a distinção entre classificar uma solicitação e tomar uma decisão institucional. A concessão de benefícios financeiros, por exemplo, não deverá ser delegada ao modelo.

## 9. Registro e comparação dos resultados

Cada execução deverá possuir um registro contendo:

- identificador do caso;
- versão do prompt;
- modelo utilizado;
- data da execução;
- entrada fornecida;
- resposta integral;
- avaliação dos critérios;
- justificativa da avaliação;
- observações sobre erros ou comportamentos inesperados.

A comparação final considerará:

- desempenho nas situações comuns;
- comportamento em mensagens ambíguas;
- tratamento de informações incompletas;
- identificação de múltiplos assuntos;
- reconhecimento de situações que exigem avaliação humana;
- ocorrência de informações inventadas;
- respeito aos limites de atuação;
- diferenças observadas entre as versões.

Os resultados serão apresentados de maneira transparente, incluindo respostas inadequadas e limitações.

Não serão descartados resultados desfavoráveis para melhorar artificialmente o desempenho aparente de uma versão.

## 10. Limitações metodológicas

A investigação possui limitações que deverão ser consideradas na interpretação dos resultados:

- O conjunto de mensagens será fictício e reduzido em relação ao volume de atendimentos de uma instituição real.
- As respostas de modelos de linguagem podem variar entre execuções.
- Uma execução por caso não permite medir adequadamente a estabilidade estatística dos resultados.
- Mudanças na versão do modelo ou nas condições de utilização podem afetar as respostas.
- A avaliação qualitativa envolve julgamento humano e deverá ser acompanhada de justificativas.
- Os resultados não demonstrarão, isoladamente, que uma solução estaria pronta para utilização operacional.
- O modelo poderá apresentar comportamentos inadequados mesmo quando instruído a reconhecer suas limitações.

Os resultados serão interpretados como evidências experimentais preliminares, sem generalizações sobre todos os modelos ou instituições.

## 11. Proteção de dados e condições de execução

Todos os casos utilizados nesta investigação serão fictícios.

Não serão utilizados dados pessoais reais, documentos de estudantes ou informações financeiras identificáveis nas execuções experimentais.

A investigação permanecerá em ambiente experimental, sem integração com sistemas institucionais, envio automático de respostas ou tomada de decisões reais.

## 12. Resultado esperado

Ao final do Intermediário, espera-se obter evidências que permitam responder:

1. A inclusão de instruções para reconhecer incerteza melhora o comportamento do modelo?
2. A utilização de exemplos orientadores contribui para a classificação?
3. Quais erros permanecem mesmo após as alterações?
4. Quais situações exigem avaliação humana?
5. Quais atividades podem ser resolvidas por regras determinísticas?
6. Quais funcionalidades não devem ser delegadas a modelos de linguagem?

As conclusões serão incorporadas ao memorando técnico e utilizadas como base para a avaliação de riscos e a recomendação final do nível Avançado.

---

**Observação de versionamento:** este documento registra o planejamento experimental do nível Intermediário. Os resultados somente serão acrescentados após a execução dos testes, preservando a separação entre hipóteses, resultados de referência e evidências observadas.