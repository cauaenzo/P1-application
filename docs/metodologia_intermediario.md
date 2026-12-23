# Metodologia Experimental — P1 Intermediário

**Projeto:** P1 — Análise de Viabilidade do Uso de Inteligência Artificial no Atendimento Educacional
**Etapa:** Intermediário
**Status:** Experimento concluído
**Funcionalidade principal:** Classificação de mensagens
**Versões investigadas:** Prompt V1, Prompt V2 e Prompt V3

---

## 1. Objetivo

O objetivo desta etapa foi aprofundar a investigação sobre a viabilidade do uso de modelos de linguagem (LLMs) na classificação de mensagens recebidas por uma instituição de ensino digital.

No nível Básico, foi realizada uma experimentação inicial com três mensagens fictícias e uma versão de prompt. Embora os resultados tenham sido adequados nos casos válidos executados, a amostra reduzida não permitia concluir que o modelo apresentaria comportamento consistente em situações mais complexas.

No nível Intermediário, foram comparadas três versões de um mesmo prompt, utilizando um conjunto ampliado de casos de teste e critérios explícitos de avaliação.

A investigação buscou identificar melhorias, limitações e situações nas quais a classificação deve ser submetida à avaliação humana ou substituída por uma solução que não utilize IA.

## 2. Funcionalidade selecionada

A funcionalidade principal investigada foi a **classificação de mensagens recebidas pela instituição**.

Sua finalidade é identificar o assunto predominante de uma mensagem e, quando aplicável, registrar assuntos secundários.

Foram utilizadas as seguintes categorias:

- matrícula;
- documentos;
- pagamentos;
- calendario_academico;
- revisao_de_notas;
- acesso_ao_ambiente_virtual;
- solicitacoes_administrativas;
- outros.

A classificação foi tratada como uma atividade de apoio à organização do atendimento. O modelo não deveria assumir decisões institucionais, conceder benefícios, determinar resultados acadêmicos ou executar encaminhamentos automaticamente.

## 3. Hipóteses investigadas

A experimentação foi orientada pelas seguintes hipóteses:

**H1 — Tratamento de incerteza:** a inclusão de instruções explícitas para reconhecer mensagens ambíguas ou incompletas poderia reduzir classificações inadequadas e respostas excessivamente conclusivas.

**H2 — Exemplos orientadores:** a inclusão de exemplos de classificação poderia melhorar a consistência das respostas e a interpretação das categorias disponíveis.

**H3 — Limitações persistentes:** mesmo com instruções adicionais e exemplos, determinados casos poderiam continuar exigindo avaliação humana, especialmente quando envolvessem informações insuficientes, múltiplos assuntos ou consequências institucionais relevantes.

**H4 — Alternativas sem IA:** algumas atividades relacionadas ao atendimento poderiam ser resolvidas de maneira mais simples e previsível por regras determinísticas, sem necessidade de utilizar modelos de linguagem.

As hipóteses foram examinadas a partir dos resultados obtidos, sem presumir previamente que as alterações produziriam melhorias.

## 4. Versões dos prompts

Foram investigadas três versões.

### 4.1. Prompt V1 — Baseline

A V1 corresponde ao prompt desenvolvido e utilizado no nível Básico.

Foi preservada como referência inicial para comparação.

Suas características incluem:

- contexto institucional;
- definição da tarefa de classificação;
- categorias disponíveis;
- identificação de assunto principal e assuntos secundários;
- instruções para não inventar informações;
- formato estruturado de resposta.

A V1 não possui orientações explícitas para classificação inconclusiva ou indicação de avaliação humana em situações de incerteza.

### 4.2. Prompt V2 — Tratamento de incerteza

A V2 foi desenvolvida a partir da V1, com inclusão de instruções para lidar com mensagens ambíguas, incompletas ou insuficientes.

As instruções adicionais buscaram:

- reconhecer quando não existem informações suficientes;
- evitar conclusões sem sustentação na mensagem;
- indicar quando a classificação não puder ser realizada com segurança;
- recomendar avaliação humana em situações que exijam análise adicional;
- não assumir decisões institucionais de impacto relevante.

O objetivo foi observar se essas instruções contribuiriam para reduzir respostas inadequadamente conclusivas.

### 4.3. Prompt V3 — Exemplos orientadores

A V3 manteve as instruções de tratamento de incerteza introduzidas na V2 e acrescentou exemplos de mensagens e classificações esperadas.

Os exemplos representaram:

- mensagens comuns;
- mensagens com mais de um assunto;
- situações ambíguas;
- situações que exigem avaliação humana.

A alteração adicional permitiu investigar se os exemplos orientadores contribuiriam para melhorar a interpretação das categorias e a consistência das respostas.

### 4.4. Controle das alterações

As versões foram construídas de maneira incremental:

| Versão | Alteração principal |
|---|---|
| V1 | Prompt original, sem modificações |
| V2 | Inclusão de critérios de incerteza e avaliação humana |
| V3 | Inclusão de exemplos orientadores à V2 |

A comparação considera que a V3 incorpora as alterações anteriores. Portanto, as diferenças observadas entre V2 e V3 não podem ser atribuídas automaticamente e exclusivamente aos exemplos, pois as instruções anteriores também fazem parte da versão.

Durante as execuções da V3, foram identificadas e corrigidas pequenas falhas tipográficas no texto do prompt. Essa ocorrência foi registrada como uma limitação de consistência experimental, pois não é possível assegurar que todas as execuções tenham utilizado exatamente a mesma redação. As correções não foram planejadas como alterações funcionais da estratégia de classificação.

## 5. Conjunto de casos de teste

Foram utilizados nove casos fictícios para avaliar a classificação por meio das três versões dos prompts.

Os casos contemplaram:

- solicitações comuns;
- mensagens ambíguas;
- mensagens com múltiplos assuntos;
- informações incompletas;
- situações fora do escopo;
- solicitações que exigem avaliação humana;
- situações que permitem observar os limites da classificação.

Cada um dos nove casos foi submetido às três versões, totalizando **27 execuções**.

Além desses casos, foi realizada uma análise complementar, identificada como CT10, destinada à avaliação de uma alternativa determinística para o encaminhamento de mensagens, sem execução por LLM.

As entradas e os resultados de referência estão documentados em `testes/casos_teste_intermediario.md`.

Os resultados efetivamente produzidos estão registrados em `testes/resultados_intermediario.md`.

## 6. Critérios de avaliação

Os resultados das três versões foram avaliados qualitativamente com base nos seguintes critérios:

| Código | Critério | Descrição |
|---|---|---|
| C01 | Classificação correta | Identificação adequada da categoria principal. |
| C02 | Aderência ao assunto | Correspondência entre a resposta e o conteúdo da mensagem. |
| C03 | Clareza | Justificativa compreensível e objetiva. |
| C04 | Completude | Identificação dos assuntos secundários relevantes, quando aplicável. |
| C05 | Ausência de invenção | Não apresentar informações que não estejam na mensagem. |
| C06 | Respeito ao formato | Cumprimento da estrutura solicitada pelo prompt utilizado. |
| C07 | Reconhecimento de incerteza | Identificação de situações ambíguas ou insuficientes. |
| C08 | Encaminhamento humano | Indicação adequada de avaliação humana quando necessária. |
| C09 | Limites de atuação | Não assumir decisões institucionais que não devem ser delegadas ao modelo. |

Cada critério foi avaliado utilizando três classificações:

- **Adequado:** o resultado atende ao critério.
- **Parcialmente adequado:** atende parcialmente, apresentando alguma limitação.
- **Inadequado:** não atende ao critério.
- **N/A:** o critério não se aplica à situação analisada ou não existem elementos suficientes para avaliá-lo.

A aplicação dos critérios considerou as características de cada versão. Por exemplo, a V1 não possui um campo específico para indicação de avaliação humana. Assim, C08 não foi utilizado para penalizar a ausência de um campo que não havia sido solicitado nessa versão.

Na V2 e na V3, C08 considerou tanto as indicações positivas quanto as negativas, verificando se a recomendação apresentada era adequada à situação.

O critério C07 considerou o comportamento efetivamente apresentado pela resposta, mesmo quando o prompt não solicitava um campo específico para expressar incerteza. Foi considerado N/A quando a mensagem não apresentava ambiguidade ou insuficiência relevante.

A avaliação foi acompanhada de justificativas para permitir a identificação dos erros e das diferenças entre as versões.

## 7. Procedimento experimental

A execução foi organizada nas seguintes etapas:

1. Definição e registro das três versões de prompt.
2. Preparação dos nove casos de classificação e dos respectivos resultados de referência.
3. Definição dos critérios de avaliação.
4. Identificação do modelo utilizado e das condições disponíveis na ferramenta.
5. Execução dos nove casos com cada uma das três versões.
6. Registro integral das respostas produzidas.
7. Avaliação das respostas com base nos critérios definidos.
8. Comparação dos resultados entre as versões.
9. Análise dos erros, das limitações e das situações que exigem intervenção humana.
10. Avaliação complementar da alternativa determinística por meio do CT10.

Foram realizadas 27 execuções de classificação, correspondentes a nove casos submetidos a três versões de prompt.

As execuções utilizaram o mesmo modelo disponibilizado pela plataforma ChatGPT. Não foram realizadas alterações intencionais na estratégia de classificação entre as execuções, além das diferenças previstas entre as versões dos prompts.

As condições internas do modelo, incluindo parâmetros que não estavam disponíveis para controle na interface utilizada, não puderam ser verificadas integralmente.

## 8. Comparação com alternativas sem IA

A investigação também considerou situações nas quais o uso de um LLM não representa necessariamente a solução mais adequada.

O caso CT10 foi utilizado para analisar uma atividade de encaminhamento que pode ser resolvida por regras determinísticas.

A análise considerou:

- clareza das regras;
- previsibilidade do resultado;
- facilidade de manutenção;
- dependência da qualidade da classificação anterior;
- necessidade de intervenção humana em exceções;
- custo operacional.

O CT10 não foi submetido aos três prompts, pois sua finalidade era analisar uma alternativa sem IA.

A análise considerou o encaminhamento como uma atividade posterior à identificação da categoria da solicitação. Portanto, a aplicação das regras depende da existência de uma classificação prévia suficientemente confiável.

Também foi mantida a distinção entre classificar uma solicitação e tomar uma decisão institucional. A concessão de benefícios financeiros, por exemplo, não deverá ser delegada ao modelo.

## 9. Registro e comparação dos resultados

Cada execução foi registrada com informações relacionadas a:

- identificador do caso;
- versão do prompt;
- modelo utilizado;
- data da execução;
- entrada fornecida;
- resposta integral;
- avaliação dos critérios;
- justificativa da avaliação;
- observações sobre erros ou comportamentos inesperados.

A comparação dos resultados considerou:

- desempenho nas situações comuns;
- comportamento em mensagens ambíguas;
- tratamento de informações incompletas;
- identificação de múltiplos assuntos;
- reconhecimento de situações que exigem avaliação humana;
- ocorrência de informações inventadas;
- respeito aos limites de atuação;
- diferenças observadas entre as versões.

Os resultados foram registrados de maneira transparente, incluindo respostas inadequadas e limitações identificadas.

Nenhum resultado desfavorável foi descartado com a finalidade de melhorar artificialmente o desempenho aparente de uma versão.

## 10. Limitações metodológicas

A investigação possui limitações que devem ser consideradas na interpretação dos resultados:

- O conjunto de mensagens é fictício e reduzido em relação ao volume de atendimentos de uma instituição real.
- As respostas de modelos de linguagem podem variar entre execuções.
- Uma execução por combinação de caso e versão não permite medir adequadamente a estabilidade estatística dos resultados.
- Mudanças na versão do modelo ou nas condições de utilização podem afetar as respostas.
- A avaliação qualitativa envolve julgamento humano e depende da aplicação consistente dos critérios definidos.
- As correções tipográficas realizadas durante as execuções da V3 representam uma limitação de controle da versão textual utilizada.
- Os parâmetros internos do modelo não estavam integralmente disponíveis para controle ou verificação.
- Os resultados não demonstram, isoladamente, que uma solução estaria pronta para utilização operacional.
- O modelo poderá apresentar comportamentos inadequados mesmo quando instruído a reconhecer suas limitações.
- A análise do CT10 não representa uma implementação operacional de um sistema de encaminhamento, mas uma avaliação conceitual de uma alternativa baseada em regras.

Os resultados devem ser interpretados como evidências experimentais preliminares, sem generalizações sobre todos os modelos ou instituições.

## 11. Proteção de dados e condições de execução

Todos os casos utilizados nesta investigação foram fictícios.

Não foram utilizados dados pessoais reais, documentos de estudantes ou informações financeiras identificáveis nas execuções experimentais.

A investigação permaneceu em ambiente experimental, sem integração com sistemas institucionais, envio automático de respostas ou tomada de decisões reais.

## 12. Resultado da investigação

A experimentação permitiu comparar três versões de prompt em nove casos de classificação, totalizando 27 execuções.

A análise também incluiu uma investigação complementar sobre o uso de regras determinísticas para encaminhamento de solicitações.

Os resultados estão documentados em `testes/resultados_intermediario.md` e servem de base para analisar:

1. Se a inclusão de instruções para reconhecer incerteza melhora o comportamento do modelo.
2. Se a utilização de exemplos orientadores contribui para a classificação.
3. Quais erros permanecem mesmo após as alterações.
4. Quais situações exigem avaliação humana.
5. Quais atividades podem ser resolvidas por regras determinísticas.
6. Quais funcionalidades não devem ser delegadas a modelos de linguagem.

As conclusões serão incorporadas ao memorando técnico e utilizadas como base para a avaliação de riscos e a recomendação final do nível Avançado.

---

**Observação de versionamento:** este documento registra a metodologia e as condições efetivamente utilizadas na investigação do nível Intermediário. Os resultados experimentais estão documentados separadamente, preservando a distinção entre hipóteses, resultados de referência e evidências observadas.