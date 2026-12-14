# Memorando Técnico — Análise de Viabilidade do Uso de Inteligência Artificial

**Projeto:** P1 — Análise de viabilidade para um caso real
**Status:** Em desenvolvimento
**Versão atual:** Básico
**Repositório:** https://github.com/cauaenzo/P1-application

---

## 1. Resumo executivo

Este memorando apresenta uma análise sobre a viabilidade do uso de Inteligência Artificial (IA) em uma instituição de ensino digital que recebe milhares de mensagens mensais de estudantes. Essas mensagens envolvem solicitações acadêmicas e administrativas, como matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas e dificuldades de acesso ao ambiente virtual.

A proposta inicial da instituição considera utilizar IA para classificar mensagens, priorizar solicitações, encaminhá-las aos setores responsáveis, elaborar respostas e apoiar decisões acadêmicas e financeiras.

Entretanto, a adoção de IA não deve ser considerada automaticamente vantajosa. É necessário avaliar a natureza de cada atividade, a possibilidade de utilizar alternativas mais simples, os riscos de erros e os impactos de decisões incorretas sobre os estudantes.

A investigação foi dividida em três funcionalidades:

1. **Classificação de mensagens:** candidata ao uso de modelos de linguagem (LLMs), devido à necessidade de interpretar textos escritos de diferentes maneiras.
2. **Encaminhamento ao setor responsável:** atividade que pode ser realizada por regras determinísticas, utilizando categorias previamente estabelecidas.
3. **Concessão de benefícios financeiros:** atividade de alto impacto que exige avaliação institucional e não deve ter sua decisão delegada a um modelo de linguagem.

No experimento inicial, foi elaborado um prompt estruturado para classificação de mensagens e executado com três exemplos fictícios. Os resultados foram considerados adequados nos três casos avaliados, incluindo uma mensagem com dois assuntos distintos.

Esse resultado é apenas uma observação preliminar. A quantidade reduzida de exemplos não permite afirmar que o modelo apresenta desempenho confiável em situações reais.

A investigação continuará com novas versões controladas do prompt, um conjunto maior de casos de teste e uma análise aprofundada dos riscos envolvidos.

## 2. Contextualização e definição do problema

A instituição analisada possui um volume elevado de mensagens recebidas mensalmente. Os estudantes utilizam os canais de atendimento para esclarecer dúvidas, solicitar documentos, resolver problemas financeiros e tratar de questões acadêmicas.

O grande volume de solicitações pode gerar dificuldades operacionais, como:

- Acúmulo de mensagens aguardando atendimento.
- Encaminhamento incorreto para setores.
- Demora na identificação de solicitações prioritárias.
- Necessidade de interpretação manual de mensagens.
- Sobrecarga das equipes responsáveis pelo atendimento.
- Risco de respostas inadequadas em situações que exigem análise individual.

Nesse cenário, a IA surge como uma possibilidade para apoiar algumas atividades. Contudo, o problema não consiste simplesmente em automatizar o atendimento, mas em identificar quais atividades realmente se beneficiariam dessa tecnologia.

A pergunta que orienta a investigação é:

**Esse problema deveria realmente ser resolvido com Inteligência Artificial?**

A resposta exige uma avaliação individual das funcionalidades, considerando sua complexidade, seus riscos e as alternativas disponíveis.

## 3. Decomposição do processo institucional

O atendimento pode ser dividido nas seguintes etapas:

| Etapa | Descrição |
|---|---|
| Recebimento | Entrada das mensagens enviadas pelos estudantes. |
| Interpretação | Identificação da necessidade apresentada. |
| Classificação | Organização da mensagem por assunto. |
| Priorização | Identificação de solicitações que precisam de atenção diferenciada. |
| Encaminhamento | Direcionamento ao setor responsável. |
| Preparação da resposta | Elaboração de uma resposta adequada à solicitação. |
| Atendimento | Comunicação da resposta ao estudante. |
| Decisão institucional | Análise de solicitações que dependem de regras e avaliação humana. |

Nem todas essas etapas apresentam a mesma necessidade tecnológica. Algumas envolvem interpretação de linguagem natural, enquanto outras podem ser resolvidas por regras simples ou procedimentos institucionais.

## 4. Análise das funcionalidades selecionadas

### 4.1. Classificação de mensagens

**Descrição:** identificar o assunto predominante de uma mensagem recebida e organizá-la em uma categoria previamente definida.

**Entrada:** texto escrito pelo estudante.

**Saída esperada:** categoria principal, justificativa breve e identificação de assuntos secundários, quando existentes.

Categorias consideradas inicialmente:

- `matrícula`
- `documentos`
- `pagamentos`
- `calendario_academico`
- `revisao_de_notas`
- `acesso_ao_ambiente_virtual`
- `solicitacoes_administrativas`
- `outros`

**Adequação ao uso de LLM:** potencialmente adequada. As mensagens podem apresentar linguagem informal, erros de escrita, informações incompletas e diferentes assuntos em um mesmo texto. Um modelo de linguagem pode interpretar essas variações de maneira mais flexível do que regras baseadas exclusivamente em palavras-chave.

**Possíveis erros:**

- Classificação incorreta do assunto principal.
- Desconsideração de assuntos secundários.
- Interpretação equivocada de mensagens ambíguas.
- Atribuição de informações não presentes no texto.
- Respostas em formato diferente do solicitado.

**Impactos:** uma classificação incorreta pode provocar encaminhamento inadequado, atrasos e necessidade de retrabalho.

**Alternativa sem IA:** classificação baseada em regras, palavras-chave e expressões previamente definidas.

**Necessidade de revisão humana:** mensagens ambíguas, incompletas, fora das categorias previstas ou com possíveis consequências relevantes devem ser encaminhadas para avaliação humana.

**Avaliação preliminar:** é a principal candidata aos experimentos com LLM, mas sua viabilidade depende de resultados consistentes em diferentes tipos de mensagens.

### 4.2. Encaminhamento ao setor responsável

**Descrição:** direcionar uma solicitação ao setor responsável pelo seu atendimento.

**Entrada:** categoria identificada e informações necessárias para determinar o destino.

**Saída esperada:** setor responsável pelo atendimento.

**Adequação ao uso de LLM:** não parece necessário utilizar um LLM quando as categorias e seus respectivos destinos já estão definidos.

**Alternativa sem IA:** tabela de correspondência ou conjunto de regras determinísticas.

Exemplo ilustrativo:

| Categoria | Destino |
|---|---|
| matrícula | Setor de matrícula |
| documentos | Setor de documentação |
| pagamentos | Setor financeiro |
| calendário acadêmico | Setor acadêmico |
| revisão de notas | Setor acadêmico |
| acesso ao ambiente virtual | Suporte técnico |

Os setores apresentados são exemplos conceituais, não uma representação de uma instituição específica.

**Possíveis erros:**

- Categoria incorreta recebida da etapa anterior.
- Regras desatualizadas.
- Ausência de correspondência para determinada categoria.
- Encaminhamento para um destino que não atende à solicitação.

**Impactos:** atrasos, retrabalho e transferência desnecessária entre setores.

**Necessidade de revisão humana:** exceções, categorias inexistentes e conflitos de encaminhamento.

**Avaliação preliminar:** uma solução determinística parece mais simples, previsível e fácil de auditar. O uso de IA nesta etapa não apresenta benefício evidente nas condições consideradas.

### 4.3. Concessão de benefícios financeiros

**Descrição:** avaliar solicitações relacionadas à concessão de benefícios financeiros aos estudantes.

**Entrada:** solicitação, informações declaradas e documentação pertinente.

**Saída esperada:** análise fundamentada de acordo com os critérios institucionais e decisão emitida por responsáveis autorizados.

**Adequação ao uso de LLM:** inadequada para delegação da decisão. Um modelo pode auxiliar na organização de informações ou na preparação de um resumo, mas não deve determinar sozinho a concessão ou a recusa de um benefício.

**Possíveis erros e riscos:**

- Interpretação incorreta de informações.
- Omissão de documentos ou critérios relevantes.
- Recomendações inconsistentes.
- Tratamento desigual entre estudantes.
- Decisões sem justificativa institucional adequada.

**Impactos:** prejuízos financeiros, tratamento injusto e consequências relevantes para a vida acadêmica do estudante.

**Alternativa sem IA:** aplicação dos critérios institucionais por profissionais responsáveis, com procedimentos documentados e possibilidade de revisão.

**Necessidade de revisão humana:** indispensável em todas as decisões.

**Avaliação preliminar:** a decisão deve permanecer sob responsabilidade humana. A utilização de IA, caso futuramente considerada, precisaria ser limitada a atividades auxiliares e passar por uma avaliação específica.

## 5. Experimento inicial — Classificação de mensagens

### 5.1. Objetivo

Verificar se um modelo de linguagem consegue classificar mensagens fictícias de estudantes de acordo com categorias previamente estabelecidas.

O experimento busca observar:

- Identificação do assunto principal.
- Reconhecimento de assuntos secundários.
- Aderência às categorias disponíveis.
- Clareza da justificativa.
- Respeito ao formato solicitado.
- Ausência de informações inventadas.

### 5.2. Ambiente experimental

| Item | Configuração |
|---|---|
| Ferramenta | ChatGPT |
| Modelo específico | Não identificado durante a execução |
| Interface | Interface conversacional |
| Dados | Mensagens fictícias |
| Prompt | V1 |
| Quantidade de casos | 3 |
| Execução | Conversas separadas |
| Alterações durante o teste | Nenhuma alteração no prompt V1 |

A identificação do modelo específico não foi registrada durante os experimentos. Portanto, não é possível atribuir os resultados a uma versão específica do modelo.

### 5.3. Prompt V1

O primeiro prompt foi estruturado com contexto, tarefa, instruções e formato esperado.

Sua finalidade é limitar a atuação do modelo à classificação, sem permitir que ele responda diretamente às solicitações dos estudantes.

O prompt completo está disponível em:

`prompts/prompt_v1.md`

### 5.4. Casos de teste

Foram utilizados três exemplos fictícios.

| Caso | Assunto | Resultado esperado |
|---|---|---|
| 01 | Dúvida sobre matrícula | `matrícula` |
| 02 | Pagamento não reconhecido | `pagamentos` |
| 03 | Problema de acesso e dúvida sobre calendário | `acesso_ao_ambiente_virtual`, com calendário como assunto secundário |

Os textos completos estão documentados em:

`testes/casos_teste_basico.md`

### 5.5. Resultados observados

| Caso | Resultado | Avaliação |
|---|---|---|
| 01 | Identificou matrícula como categoria principal. | Adequado |
| 02 | Identificou pagamentos como categoria principal. | Adequado |
| 03 | Identificou acesso ao ambiente virtual como assunto principal e calendário acadêmico como assunto secundário. | Adequado |

**Resultado observado: 3 de 3 casos considerados adequados.**

Esse percentual representa somente a amostra experimental inicial. Não deve ser interpretado como uma estimativa de precisão ou garantia de desempenho em situações reais.

### 5.6. Ocorrência durante a execução

Durante a preparação dos testes, houve uma execução inicial em que o marcador `{mensagem}` permaneceu sem substituição pelo conteúdo real. O usuário enviou uma mensagem de saudação, e o modelo a classificou como `outros`.

Essa ocorrência foi registrada como uma inadequação no procedimento de execução, e não como evidência de erro na classificação de uma mensagem institucional.

O episódio demonstra a importância de verificar a entrada antes de executar um experimento.

### 5.7. Limitações identificadas

Apesar dos resultados adequados, o experimento apresenta limitações importantes:

1. A quantidade de exemplos é pequena.
2. Os casos utilizados não representam toda a diversidade de mensagens possíveis.
3. Não foram testadas sistematicamente mensagens ambíguas ou incompletas.
4. Não houve comparação com uma solução baseada em regras.
5. O modelo específico utilizado não foi identificado.
6. Não foram realizadas múltiplas execuções de cada caso para observar variações nas respostas.

Assim, os resultados permitem considerar o prompt V1 como um ponto de partida, mas não demonstram que o uso de LLM seja superior às alternativas.

Os resultados detalhados estão disponíveis em:

`testes/resultados_basico.md`

## 6. Critérios de avaliação dos experimentos

Os próximos experimentos deverão utilizar critérios explícitos para comparar diferentes versões de prompts.

| Critério | O que será observado |
|---|---|
| Classificação | Identificação correta da categoria principal. |
| Aderência | Respeito às instruções e aos limites da tarefa. |
| Clareza | Justificativa compreensível e objetiva. |
| Completude | Identificação de assuntos relevantes presentes na mensagem. |
| Não invenção | Ausência de informações não fornecidas. |
| Formato | Respeito à estrutura de resposta solicitada. |
| Incerteza | Reconhecimento de situações ambíguas ou insuficientes. |
| Encaminhamento | Identificação de situações que exigem avaliação humana. |

Esses critérios serão utilizados para comparar os resultados das versões seguintes do prompt.

## 7. Prompts e evolução experimental

Até o momento, foi elaborada e executada uma versão de prompt.

| Versão | Objetivo | Situação |
|---|---|---|
| V1 | Estabelecer a classificação básica com categorias e formato definidos. | Executada |
| V2 | Introduzir ajustes controlados nas instruções e avaliar possíveis melhorias. | Pendente |
| V3 | Investigar outra abordagem de instrução e comparar seus resultados. | Pendente |

As versões V2 e V3 deverão ser construídas com alterações identificáveis, evitando modificar vários elementos simultaneamente sem justificativa.

A comparação deverá utilizar casos equivalentes sempre que possível, permitindo observar quais mudanças contribuíram para os resultados.

Não se deve presumir que uma versão posterior será necessariamente melhor. Uma alteração poderá melhorar determinado critério e prejudicar outro.

## 8. Riscos preliminares e medidas de mitigação

O uso de IA no atendimento institucional envolve riscos que precisam ser considerados antes de qualquer implementação.

### 8.1. Riscos relacionados ao modelo

| Risco | Possível consequência | Mitigação |
|---|---|---|
| Alucinação | Inclusão de informações inexistentes. | Limitar a tarefa, exigir justificativas baseadas na mensagem e revisar casos relevantes. |
| Classificação incorreta | Encaminhamento inadequado. | Avaliar categorias e utilizar mecanismos de revisão. |
| Inconsistência | Respostas diferentes para mensagens semelhantes. | Realizar testes repetidos e monitorar variações. |
| Ambiguidade | Interpretação equivocada da solicitação. | Permitir sinalização de incerteza e encaminhamento humano. |

### 8.2. Privacidade e proteção de dados

Mensagens institucionais podem conter dados pessoais, informações financeiras, documentos e registros acadêmicos.

O tratamento dessas informações exige atenção à Lei Geral de Proteção de Dados Pessoais (LGPD).

Medidas que deverão ser consideradas:

- Utilização de dados fictícios durante os experimentos.
- Minimização dos dados utilizados.
- Avaliação das finalidades e bases legais aplicáveis.
- Restrição de acesso às informações.
- Verificação das condições de armazenamento e retenção.
- Avaliação dos fornecedores e serviços utilizados.
- Prevenção contra exposição indevida de informações pessoais.

A utilização de uma ferramenta de IA não garante, por si só, conformidade com a LGPD.

Não utilizar dados pessoais reais, documentos de estudantes ou informações financeiras identificáveis nas execuções experimentais deste projeto.

### 8.3. Riscos éticos

- Tratamento desigual de estudantes.
- Falta de transparência sobre a participação da IA.
- Dependência excessiva de recomendações automatizadas.
- Dificuldade de contestar resultados incorretos.
- Redução da participação humana em decisões relevantes.

As medidas de mitigação deverão preservar a transparência, a possibilidade de revisão e a responsabilidade institucional.

### 8.4. Riscos operacionais

- Indisponibilidade do serviço.
- Mudanças no comportamento do modelo.
- Custos de utilização.
- Dependência de fornecedores externos.
- Necessidade de manutenção dos critérios e categorias.

Esses riscos deverão ser considerados em qualquer proposta de piloto.

## 9. Avaliação preliminar de viabilidade

Com base na análise inicial, as três funcionalidades apresentam características diferentes.

| Funcionalidade | Direcionamento preliminar | Justificativa |
|---|---|---|
| Classificação de mensagens | Investigar uso de IA com revisão humana. | Exige interpretação de linguagem natural e ainda precisa ser comparada com alternativas simples. |
| Encaminhamento ao setor | Utilizar solução não baseada em IA. | Regras determinísticas parecem suficientes para a correspondência entre categorias e setores. |
| Concessão de benefícios financeiros | Não delegar a decisão à IA. | Envolve consequências relevantes e exige responsabilidade institucional e avaliação humana. |

Esses direcionamentos são preliminares e deverão ser consolidados após os experimentos e a análise aprofundada dos riscos.

## 10. Recomendação e possibilidade de piloto

**Status: recomendação definitiva pendente.**

Ainda não existem evidências suficientes para recomendar a implementação de IA no atendimento institucional.

A classificação de mensagens é a principal candidata a uma investigação adicional. Entretanto, antes de qualquer piloto, será necessário:

1. Ampliar o conjunto de casos de teste.
2. Comparar diferentes versões de prompts.
3. Avaliar mensagens ambíguas, incompletas e com múltiplos assuntos.
4. Comparar os resultados com uma alternativa baseada em regras.
5. Identificar situações em que o modelo deve reconhecer sua incerteza.
6. Definir mecanismos de revisão humana.
7. Avaliar os riscos de privacidade e segurança.

Caso os resultados posteriores sustentem sua viabilidade, poderá ser elaborada uma proposta de piloto de baixo risco, inicialmente restrita à classificação de mensagens, sem envio automático de respostas ou decisões institucionais. A realização de qualquer piloto operacional dependerá de autorização institucional, avaliação de proteção de dados, definição de controles e supervisão humana. Enquanto essas condições não forem estabelecidas, a investigação deverá permanecer no ambiente experimental, utilizando dados fictícios e sem automatizar decisões institucionais.

A recomendação final deverá ser definida no marco Avançado, considerando as evidências obtidas.

## 11. Evolução do projeto

O projeto está organizado em três marcos incrementais.

| Marco | Atividades | Situação |
|---|---|---|
| Básico | Decomposição do problema, análise de funcionalidades e primeiro prompt experimental. | Em desenvolvimento |
| Intermediário | Comparação controlada de prompts, critérios explícitos e ampliação dos casos de teste. | Pendente |
| Avançado | Análise aprofundada dos riscos, recomendações por funcionalidade e decisão sobre piloto. | Pendente |

Cada marco deverá preservar as evidências da etapa anterior, permitindo acompanhar a evolução da investigação.

As versões serão identificadas pelas tags:

- `p1-basico`
- `p1-intermediario`
- `p1-avancado`

## 12. Uso de Inteligência Artificial no desenvolvimento do projeto

A IA foi utilizada como ferramenta de apoio à organização e à elaboração dos materiais da investigação.

As interações significativas envolveram:

- Apoio na decomposição do problema institucional.
- Organização e estruturação da análise das funcionalidades.
- Elaboração inicial dos prompts experimentais.
- Planejamento dos casos de teste.
- Apoio na interpretação e organização dos resultados observados.
- Estruturação da documentação técnica e identificação de pontos que exigem investigação adicional.

O uso da ferramenta não substitui a responsabilidade do autor pela análise, validação das informações, execução dos experimentos e decisões apresentadas.

Os resultados experimentais foram obtidos por meio da execução dos prompts na interface conversacional, e não devem ser confundidos com sugestões produzidas durante a elaboração da documentação.

A utilização da IA no desenvolvimento do projeto também será considerada na reflexão final, incluindo seus benefícios e limitações.

## 13. Reflexão final

A investigação inicial demonstra que a adoção de Inteligência Artificial precisa ser analisada de acordo com a atividade que se pretende apoiar.

A classificação de mensagens apresenta características que justificam investigar o uso de modelos de linguagem, principalmente pela variedade de formas utilizadas pelos estudantes para expressar suas solicitações.

Por outro lado, o encaminhamento de mensagens pode ser realizado por regras determinísticas, enquanto decisões relacionadas a benefícios financeiros exigem responsabilidade institucional e não devem ser delegadas a um modelo.

Os primeiros experimentos apresentaram resultados adequados, mas ainda são insuficientes para sustentar uma conclusão sobre a viabilidade da tecnologia.

As próximas etapas deverão ampliar as evidências, investigar limitações, comparar alternativas e estabelecer critérios que permitam decidir não apenas onde a IA pode ser utilizada, mas também onde sua utilização não é necessária ou apropriada.

**A conclusão do projeto deverá ser orientada pelas evidências obtidas, e não pela expectativa de que a utilização de IA seja necessariamente a melhor solução.**

---

## 14. Referências e materiais complementares

Os materiais utilizados e produzidos durante a investigação estão organizados no repositório:

| Arquivo | Conteúdo |
|---|---|
| `README.md` | Apresentação geral do projeto. |
| `docs/analise_inicial.md` | Contextualização e decomposição do problema. |
| `docs/funcionalidades.md` | Análise das funcionalidades selecionadas. |
| `docs/riscos.md` | Levantamento preliminar de riscos e mitigações. |
| `prompts/prompt_v1.md` | Primeira versão do prompt de classificação. |
| `testes/casos_teste_basico.md` | Casos utilizados no experimento inicial. |
| `testes/resultados_basico.md` | Registro dos resultados observados. |

**Observação:** este memorando é um documento evolutivo. As seções de experimentação, riscos, recomendação e reflexão deverão ser atualizadas conforme novos resultados forem obtidos nos marcos Intermediário e Avançado.