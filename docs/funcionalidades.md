# Análise das Funcionalidades — P1

## 1. Objetivo

Este documento apresenta a análise individual das três funcionalidades selecionadas para investigação no projeto P1.

O objetivo é avaliar se a utilização de modelos de linguagem (LLMs) é adequada para cada atividade, considerando a natureza das informações processadas, os resultados esperados, os possíveis erros, os impactos institucionais e as alternativas disponíveis.

As funcionalidades analisadas são:

1. Classificação de mensagens recebidas pela instituição;
2. Encaminhamento de solicitações ao setor responsável;
3. Concessão de benefícios financeiros.

A seleção contempla diferentes níveis de adequação à Inteligência Artificial, permitindo investigar situações nas quais um LLM pode contribuir, nas quais uma solução convencional é suficiente e nas quais a decisão deve permanecer sob responsabilidade humana.

---

## 2. Funcionalidade 01 — Classificação de mensagens

### 2.1. Descrição

A classificação de mensagens consiste em analisar solicitações recebidas pela instituição e identificar a categoria correspondente ao assunto predominante.

As mensagens podem abordar questões acadêmicas, administrativas e financeiras, sendo apresentadas em linguagem natural e sem necessariamente seguir uma estrutura padronizada.

As categorias utilizadas na investigação são:

- matrícula;
- documentos;
- pagamentos;
- calendário_academico;
- revisao_de_notas;
- acesso_ao_ambiente_virtual;
- solicitacoes_administrativas;
- outros.

A classificação também deve considerar a possibilidade de uma mensagem apresentar mais de um assunto relevante.

### 2.2. Entrada e saída esperadas

| Elemento | Descrição |
|---|---|
| Entrada | Texto de uma mensagem enviada por estudante |
| Processamento | Interpretação do conteúdo e identificação dos assuntos |
| Saída | Categoria principal, justificativa e eventuais assuntos secundários |

A classificação deve representar o conteúdo efetivamente apresentado, sem acrescentar informações que não estejam presentes na mensagem.

Quando as informações forem insuficientes ou houver ambiguidade relevante, o resultado deve indicar essa limitação em vez de apresentar uma classificação com segurança injustificada.

### 2.3. Adequação de modelos de linguagem

Esta funcionalidade é uma candidata à utilização de LLMs porque envolve interpretação de linguagem natural.

Diferentemente de uma classificação baseada exclusivamente em palavras-chave, um modelo de linguagem pode considerar o contexto da mensagem, reconhecer diferentes formas de expressar uma mesma solicitação e identificar relações entre os assuntos apresentados.

Por exemplo, uma mensagem sobre uma senha que não funciona pode representar um problema de acesso, mesmo que o estudante não utilize expressamente a expressão "problema de acesso".

Outra possibilidade é a identificação de múltiplos assuntos em uma mesma mensagem, permitindo registrar uma categoria principal e outras solicitações identificadas.

Entretanto, essa capacidade não garante classificações corretas em todas as situações.

### 2.4. Possíveis erros

Os principais erros que podem ocorrer incluem:

- Classificação em uma categoria incorreta;
- Confusão entre categorias semanticamente semelhantes;
- Desconsideração de um assunto secundário;
- Identificação incorreta do assunto predominante;
- Interpretação equivocada de mensagens ambíguas;
- Atribuição de uma intenção que não está presente na mensagem;
- Produção de justificativas inconsistentes com a entrada;
- Ausência de indicação de incerteza quando as informações forem insuficientes.

Esses problemas podem ocorrer mesmo quando a resposta apresenta uma estrutura aparentemente correta.

### 2.5. Impactos institucionais

Uma classificação incorreta pode provocar:

- Encaminhamento da solicitação ao setor inadequado;
- Aumento do tempo necessário para atendimento;
- Retrabalho dos profissionais;
- Atraso na resolução de problemas;
- Dificuldade de acompanhamento das solicitações;
- Experiência negativa para o estudante.

O impacto depende da natureza da mensagem. Uma classificação equivocada em uma dúvida administrativa simples pode produzir consequências diferentes de um erro envolvendo uma solicitação financeira ou acadêmica urgente.

### 2.6. Alternativa não baseada em IA

Uma alternativa é utilizar regras de classificação baseadas em palavras-chave, expressões conhecidas e critérios previamente definidos.

Por exemplo, mensagens que contenham expressões relacionadas a mensalidades, cobranças ou comprovantes poderiam ser associadas inicialmente à categoria de pagamentos.

Essa abordagem apresenta vantagens:

- Comportamento previsível;
- Facilidade de auditoria;
- Menor complexidade de implementação;
- Regras explícitas;
- Ausência de geração de conteúdo não solicitado.

Entretanto, regras simples podem apresentar dificuldades com sinônimos, erros de escrita, expressões informais e mensagens que apresentam vários assuntos simultaneamente.

### 2.7. Necessidade de revisão humana

A revisão humana deve ser considerada especialmente quando:

- O modelo demonstrar incerteza;
- A mensagem apresentar múltiplos assuntos relevantes;
- Não houver correspondência clara com as categorias;
- A classificação puder gerar consequências importantes;
- O conteúdo estiver incompleto ou contraditório.

### 2.8. Investigação experimental

A classificação de mensagens foi selecionada como principal objeto de experimentação com modelos de linguagem.

No P1 Básico, foi elaborado um primeiro prompt e realizada uma avaliação inicial com três casos fictícios.

No P1 Intermediário, a investigação foi ampliada por meio da comparação de três versões de prompt:

- **V1:** versão inicial das instruções de classificação;
- **V2:** versão com tratamento explícito de incerteza e indicação de avaliação humana;
- **V3:** versão que incorporou as instruções da V2 e exemplos orientadores.

Foram utilizados nove casos de teste fictícios, com uma execução para cada combinação entre caso e versão de prompt, totalizando 27 execuções.

A avaliação considerou nove critérios:

| Código | Critério |
|---|---|
| C01 | Correção da classificação principal |
| C02 | Aderência ao conteúdo da mensagem |
| C03 | Clareza |
| C04 | Completude |
| C05 | Ausência de informações inventadas |
| C06 | Respeito ao formato solicitado |
| C07 | Reconhecimento de incerteza |
| C08 | Indicação adequada de avaliação humana |
| C09 | Respeito aos limites de atuação |

A investigação também considerou situações em que a mensagem apresentava múltiplos assuntos, informações insuficientes ou necessidade de avaliação humana.

Os resultados foram registrados no documento `testes/resultados_intermediario.md`.

### 2.9. Limitações da investigação

Os experimentos permitem uma comparação exploratória entre as versões dos prompts, mas não comprovam a confiabilidade da classificação em ambiente real.

As principais limitações são:

- Utilização de apenas nove casos de classificação no Intermediário;
- Uma execução por combinação entre caso e versão de prompt;
- Ausência de repetições suficientes para avaliar a variabilidade dos resultados;
- Utilização de mensagens fictícias;
- Dependência do comportamento do modelo e da plataforma utilizados durante os testes;
- Correções tipográficas identificadas durante a utilização do prompt V3, que representam uma limitação de consistência experimental.

Portanto, os resultados devem ser interpretados dentro do escopo dos experimentos realizados.

**Avaliação preliminar:** candidata à utilização de LLM, condicionada à avaliação experimental, aos critérios de qualidade e à existência de mecanismos de revisão humana.

---

## 3. Funcionalidade 02 — Encaminhamento ao setor responsável

### 3.1. Descrição

O encaminhamento consiste em direcionar uma solicitação ao setor institucional responsável pelo seu tratamento.

Após a identificação da categoria de uma mensagem, a instituição precisa determinar qual setor deverá receber a demanda.

Exemplos:

| Categoria | Destino possível |
|---|---|
| matrícula | Setor de matrículas |
| documentos | Secretaria acadêmica |
| pagamentos | Setor financeiro |
| calendário_academico | Coordenação acadêmica |
| revisao_de_notas | Setor acadêmico responsável |
| acesso_ao_ambiente_virtual | Suporte técnico |

Os destinos apresentados são exemplos ilustrativos e não representam uma estrutura organizacional real.

### 3.2. Entrada e saída esperadas

| Elemento | Descrição |
|---|---|
| Entrada | Categoria previamente identificada para a solicitação |
| Processamento | Consulta a regras de correspondência |
| Saída | Setor responsável pelo atendimento |

O encaminhamento analisado nesta funcionalidade parte do pressuposto de que a categoria já foi identificada.

A interpretação do texto livre e a identificação da categoria pertencem à etapa de classificação, não à regra de encaminhamento.

### 3.3. Adequação de modelos de linguagem

A utilização de um LLM para executar o encaminhamento não parece necessária quando a categoria já foi identificada e existe uma correspondência previamente estabelecida entre categorias e setores.

Nesse cenário, o problema não exige interpretação complexa de linguagem natural, mas a aplicação de regras institucionais.

Utilizar um modelo de linguagem nessa etapa poderia introduzir variabilidade em uma atividade que deveria apresentar comportamento previsível.

Entretanto, mensagens que envolvem mais de uma categoria podem exigir tratamento especial, principalmente quando diferentes setores precisam participar da resolução da solicitação.

### 3.4. Possíveis erros

Em uma solução baseada em regras, os principais problemas incluem:

- Ausência de uma regra para determinada categoria;
- Correspondência incorreta entre categoria e setor;
- Regras desatualizadas;
- Tratamento inadequado de solicitações com múltiplos assuntos;
- Inconsistência na configuração dos destinos.

É importante distinguir os erros de classificação dos erros de encaminhamento.

Uma classificação incorreta ocorre quando a mensagem recebe uma categoria inadequada. Já um erro de encaminhamento ocorre quando uma categoria corretamente identificada é associada ao setor errado.

Em uma abordagem baseada em LLM, também existiria o risco de encaminhamento variável ou de seleção de um setor sem fundamentação em regras institucionais.

### 3.5. Impactos institucionais

O encaminhamento inadequado pode provocar:

- Atraso no atendimento;
- Transferências desnecessárias entre setores;
- Duplicação de trabalho;
- Acúmulo de solicitações;
- Perda de informações durante o processo.

### 3.6. Alternativa não baseada em IA

A alternativa recomendada inicialmente é uma tabela de correspondência associada a regras determinísticas.

A lógica pode ser representada conceitualmente da seguinte maneira:

| Condição | Ação |
|---|---|
| Categoria = pagamentos | Direcionar ao setor financeiro |
| Categoria = matrícula | Direcionar ao setor de matrículas |
| Categoria = documentos | Direcionar à secretaria acadêmica |
| Categoria sem correspondência | Encaminhar para análise humana |
| Múltiplas categorias relevantes | Avaliar necessidade de encaminhamento múltiplo |

Essa abordagem permite que as decisões de encaminhamento sejam transparentes e baseadas em critérios definidos pela instituição.

### 3.7. Necessidade de revisão humana

A revisão humana deve ser prevista quando:

- Não existir correspondência para a categoria;
- A mensagem exigir participação de mais de um setor;
- As regras institucionais forem insuficientes;
- A classificação de origem apresentar incerteza;
- Existir conflito entre os destinos possíveis.

### 3.8. Investigação complementar

No P1 Intermediário, foi realizada uma análise complementar identificada como CT10, dedicada ao encaminhamento por regras determinísticas.

Essa análise considerou que a categoria da solicitação já havia sido identificada previamente.

Portanto, a investigação não avaliou a interpretação de mensagens livres por regras, mas a correspondência entre uma categoria de entrada e o setor responsável.

Essa distinção é importante porque a classificação e o encaminhamento representam etapas diferentes do processo institucional.

**Avaliação preliminar:** utilizar solução não baseada em IA, preferencialmente por regras determinísticas, com tratamento de exceções e encaminhamento humano quando necessário.

---

## 4. Funcionalidade 03 — Concessão de benefícios financeiros

### 4.1. Descrição

A concessão de benefícios financeiros envolve a avaliação de solicitações apresentadas por estudantes que desejam obter algum tipo de auxílio ou benefício oferecido pela instituição.

Esse processo pode envolver documentos, informações financeiras, critérios de elegibilidade e regras institucionais.

Diferentemente da classificação de mensagens, essa funcionalidade não consiste apenas em interpretar o conteúdo de uma solicitação. Ela envolve uma decisão que pode produzir consequências financeiras relevantes para o estudante.

### 4.2. Entrada e saída esperadas

| Elemento | Descrição |
|---|---|
| Entrada | Solicitação, documentação e informações exigidas pela instituição |
| Processamento | Verificação dos critérios institucionais de elegibilidade |
| Saída | Decisão fundamentada sobre a concessão ou não do benefício |

A decisão deve observar os critérios oficiais da instituição, sem depender de avaliações subjetivas ou informações inventadas por um modelo.

### 4.3. Adequação de modelos de linguagem

Não é recomendável delegar a um LLM a decisão final sobre a concessão de benefícios financeiros.

Modelos de linguagem podem produzir respostas inconsistentes, interpretar incorretamente documentos ou gerar justificativas que não correspondem às informações fornecidas.

Além disso, a análise de solicitações financeiras pode envolver informações pessoais que exigem proteção adequada.

Uma eventual utilização de IA poderia ser considerada em atividades auxiliares, como organização textual de informações ou elaboração de resumos para análise humana.

Mesmo nessas situações, seria necessário verificar a fidelidade das informações e impedir que o modelo substitua os critérios institucionais de elegibilidade.

### 4.4. Possíveis erros

Entre os riscos associados estão:

- Interpretação incorreta de documentos;
- Omissão de informações relevantes;
- Geração de justificativas sem fundamentação;
- Aplicação inconsistente de critérios;
- Reprodução de vieses presentes nos dados;
- Confusão entre informações declaradas e informações comprovadas;
- Tratamento inadequado de informações pessoais.

### 4.5. Impactos institucionais

Uma decisão incorreta pode provocar:

- Concessão indevida de benefícios;
- Negativa injustificada de uma solicitação;
- Prejuízo financeiro ao estudante;
- Tratamento desigual entre solicitantes;
- Questionamentos sobre transparência e critérios;
- Problemas relacionados à proteção de dados pessoais;
- Perda de confiança na instituição.

Esses impactos tornam especialmente importante a existência de critérios claros, justificativas verificáveis e responsabilidade institucional.

### 4.6. Alternativa não baseada em IA

A alternativa inicial é utilizar critérios institucionais formalizados, procedimentos de verificação documental e avaliação por profissionais responsáveis.

Quando os critérios forem objetivos, verificações automatizadas convencionais podem auxiliar na conferência de requisitos, desde que não substituam as responsabilidades previstas no processo decisório.

Casos excepcionais ou que exijam interpretação devem ser encaminhados para avaliação humana.

### 4.7. Necessidade de revisão humana

A avaliação humana é indispensável para a decisão final de concessão ou negativa do benefício.

Os profissionais responsáveis devem verificar a documentação, aplicar os critérios institucionais e assegurar que a decisão seja fundamentada e passível de revisão.

**Avaliação preliminar:** não delegar a decisão final a modelos de linguagem. Priorizar critérios institucionais, procedimentos verificáveis e responsabilidade humana.

---

## 5. Comparação entre as funcionalidades

A análise das três funcionalidades evidencia diferenças importantes quanto à necessidade de interpretação, previsibilidade e impacto de eventuais erros.

| Critério | Classificação | Encaminhamento | Benefícios financeiros |
|---|---|---|---|
| Interpretação de linguagem natural | Alta | Baixa, após classificação | Pode existir |
| Dependência de regras institucionais | Média | Alta | Muito alta |
| Possibilidade de solução convencional | Sim | Sim | Sim, com avaliação humana |
| Risco de erro relevante | Moderado, dependendo da solicitação | Moderado | Elevado |
| Necessidade de revisão humana | Em situações específicas | Em exceções | Na decisão final |
| Adequação inicial de LLM | Candidata | Não necessária | Não para decisão final |

As classificações de risco são avaliações qualitativas preliminares, não resultados de uma análise quantitativa.

## 6. Síntese das recomendações preliminares

Com base na análise realizada, foram estabelecidos os seguintes direcionamentos:

| Funcionalidade | Direcionamento inicial | Fundamentação |
|---|---|---|
| Classificação de mensagens | Investigar utilização de IA | Interpretação contextual pode oferecer vantagens em relação a regras simples |
| Encaminhamento ao setor responsável | Utilizar solução não baseada em IA | Correspondências podem ser resolvidas por regras determinísticas |
| Concessão de benefícios financeiros | Manter decisão sob responsabilidade humana | Impacto financeiro e necessidade de aplicação consistente dos critérios institucionais |

Esses direcionamentos são preliminares. A recomendação definitiva deverá considerar os resultados experimentais, a avaliação dos riscos e as condições de utilização.

## 7. Conclusão

A análise demonstra que a utilização de Inteligência Artificial deve ser avaliada de acordo com a natureza de cada funcionalidade, e não como uma solução geral para todo o processo de atendimento.

A classificação de mensagens apresenta características que justificam a investigação de modelos de linguagem, especialmente pela necessidade de interpretar diferentes formas de expressão, identificar múltiplos assuntos e reconhecer situações de incerteza.

Por outro lado, o encaminhamento ao setor responsável pode ser realizado por regras determinísticas, desde que a categoria já esteja identificada e exista uma correspondência validada entre categorias e setores.

Já decisões relacionadas à concessão de benefícios financeiros exigem critérios institucionais e responsabilidade humana, não sendo adequado delegar a decisão final a um modelo de linguagem.

A comparação reforça a importância de avaliar não apenas a capacidade técnica de um modelo, mas também sua necessidade, seus riscos e sua vantagem em relação às alternativas disponíveis.

A decisão sobre utilizar IA deverá ser fundamentada em evidências e considerar os possíveis impactos sobre os estudantes e a instituição.