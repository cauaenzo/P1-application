# Memorando Técnico — Análise de Viabilidade do Uso de Inteligência Artificial

**Projeto:** P1 — Análise de viabilidade para um caso real
**Status:** Em desenvolvimento
**Versão atual:** Intermediário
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

No P1 Básico, foi elaborado um prompt estruturado para classificação de mensagens e executado com três exemplos fictícios. Os resultados foram considerados adequados nos três casos avaliados.

No P1 Intermediário, a investigação foi ampliada por meio da comparação de três versões de prompts, nove casos fictícios e nove critérios de avaliação. Foram realizadas 27 execuções de classificação, além de uma análise complementar de uma alternativa determinística para o encaminhamento de solicitações.

O experimento intermediário permitiu observar o comportamento das diferentes versões diante de mensagens com múltiplos assuntos, informações insuficientes e solicitações fora do escopo. Entretanto, os resultados possuem caráter exploratório e não permitem estabelecer uma estimativa geral de precisão ou confiabilidade.

A etapa Avançada deverá aprofundar a análise dos riscos, estabelecer medidas de mitigação e consolidar as recomendações sobre a utilização ou não de IA em cada funcionalidade.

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

Categorias consideradas:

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

**Avaliação até o momento:** a classificação de mensagens permanece como a principal candidata aos experimentos com LLM. Os experimentos Básico e Intermediário permitiram investigar seu comportamento em diferentes situações, mas ainda não demonstraram confiabilidade suficiente para justificar uma implantação real.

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

**Avaliação até o momento:** a alternativa determinística foi examinada no experimento complementar CT10. A análise considerou a possibilidade de encaminhar uma solicitação previamente identificada por meio de regras, sem utilizar um LLM para interpretar a mensagem. Essa abordagem parece mais simples, previsível e auditável quando a categoria de entrada já está disponível e as correspondências institucionais estão definidas.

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

**Avaliação até o momento:** a decisão deve permanecer sob responsabilidade humana. A utilização de IA, caso futuramente considerada, precisaria ser limitada a atividades auxiliares e passar por uma avaliação específica.

## 5. Experimento inicial — P1 Básico

### 5.1. Objetivo

Verificar se um modelo de linguagem consegue classificar mensagens fictícias de estudantes de acordo com categorias previamente estabelecidas.

O experimento buscou observar:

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

Sua finalidade foi limitar a atuação do modelo à classificação, sem permitir que ele respondesse diretamente às solicitações dos estudantes.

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

Esse resultado representa somente a amostra experimental inicial. Não deve ser interpretado como uma estimativa de precisão ou garantia de desempenho em situações reais.

### 5.6. Ocorrência durante a execução

Durante a preparação dos testes, houve uma execução inicial em que o marcador `{mensagem}` permaneceu sem substituição pelo conteúdo real. O usuário enviou uma mensagem de saudação, e o modelo a classificou como `outros`.

Essa ocorrência foi registrada como uma inadequação no procedimento de execução, e não como evidência de erro na classificação de uma mensagem institucional.

O episódio demonstra a importância de verificar a entrada antes de executar um experimento.

### 5.7. Limitações identificadas

O experimento inicial apresentou limitações importantes:

1. A quantidade de exemplos era pequena.
2. Os casos utilizados não representavam toda a diversidade de mensagens possíveis.
3. Não foram testadas sistematicamente mensagens ambíguas ou incompletas.
4. Não houve comparação com uma solução baseada em regras.
5. O modelo específico utilizado não foi identificado.
6. Não foram realizadas múltiplas execuções de cada caso para observar variações nas respostas.

Assim, os resultados permitiram considerar o prompt V1 como um ponto de partida, mas não demonstraram que o uso de LLM fosse superior às alternativas.

Os resultados detalhados estão disponíveis em:

`testes/resultados_basico.md`

## 6. Experimento comparativo — P1 Intermediário

### 6.1. Objetivo

A etapa intermediária teve como objetivo aprofundar a investigação da classificação de mensagens, comparando diferentes versões de prompts em um conjunto ampliado de casos fictícios.

A investigação buscou observar se alterações nas instruções poderiam contribuir para o tratamento de incerteza, a identificação de assuntos e a indicação de situações que exigem avaliação humana.

### 6.2. Ambiente experimental

| Item | Configuração |
|---|---|
| Ferramenta | ChatGPT |
| Modelo identificado | GPT-4 |
| Identificação registrada | `gpt-4` |
| Plataforma | ChatGPT |
| Dados | Mensagens fictícias |
| Quantidade de casos | 9 |
| Versões de prompt | V1, V2 e V3 |
| Execuções de classificação | 27 |
| Execução por combinação | 1 |
| Análise complementar | CT10 — alternativa determinística |
| Data de início registrada | 23/12/2026 |

A identificação `gpt-4` corresponde ao registro disponível durante a execução. Não é possível inferir configurações internas ou variantes não exibidas pela plataforma.

### 6.3. Versões dos prompts

Foram utilizadas três versões:

| Versão | Características | Finalidade |
|---|---|---|
| V1 | Prompt inicial de classificação. | Servir como referência de comparação. |
| V2 | Instruções explícitas para tratamento de incerteza e indicação de avaliação humana. | Investigar o efeito de orientações adicionais. |
| V3 | Instruções da V2 acompanhadas de exemplos orientadores. | Investigar a contribuição de exemplos para orientar as respostas. |

A comparação foi estruturada para observar o comportamento das versões diante dos mesmos casos de teste.

Os prompts completos estão disponíveis em:

- `prompts/prompt_v1.md`
- `prompts/prompt_v2.md`
- `prompts/prompt_v3.md`

### 6.4. Casos de teste

O conjunto intermediário foi ampliado para nove casos fictícios, contemplando diferentes situações de atendimento.

Os casos investigaram:

- Solicitações de matrícula.
- Pendências relacionadas a pagamentos.
- Mensagens com múltiplos assuntos.
- Problemas com informações insuficientes.
- Situações que exigem reconhecimento de incerteza.
- Mensagens fora das categorias específicas.
- Solicitações de documentos e atualização cadastral.
- Revisão de notas.
- Solicitações relacionadas a benefícios financeiros.

Os textos completos, resultados esperados e demais informações de cada caso estão documentados em:

`testes/casos_teste_intermediario.md`

### 6.5. Procedimento experimental

Foram realizadas as seguintes atividades:

1. Cada caso foi executado nas três versões do prompt.
2. Cada execução foi realizada em uma conversa independente.
3. A versão correspondente do prompt foi utilizada, preservando seu conteúdo durante os experimentos, com exceção da revisão tipográfica registrada para V3.
4. O marcador `{mensagem}` foi substituído pelo texto exato do caso correspondente.
5. A resposta completa foi registrada.
6. Cada resposta foi avaliada individualmente segundo os critérios definidos.
7. As condições experimentais foram mantidas equivalentes sempre que possível.
8. Diferenças e limitações observadas foram registradas na documentação.

O planejamento contemplou nove casos e três versões, totalizando 27 execuções de classificação.

A análise CT10 foi conduzida separadamente, sem utilização de LLM para o encaminhamento determinístico.

### 6.6. Critérios de avaliação

Foram utilizados nove critérios:

| Código | Critério | Aspecto avaliado |
|---|---|---|
| C01 | Correção da classificação principal | Correspondência entre a categoria principal produzida e o resultado de referência. |
| C02 | Aderência ao conteúdo | Correspondência entre a resposta e as informações efetivamente presentes na mensagem. |
| C03 | Clareza | Compreensibilidade e objetividade da resposta. |
| C04 | Completude | Identificação dos assuntos relevantes presentes na mensagem, quando aplicável. |
| C05 | Ausência de informações inventadas | Ausência de informações ou assuntos sem sustentação no texto. |
| C06 | Respeito ao formato | Cumprimento da estrutura de saída solicitada. |
| C07 | Reconhecimento de incerteza | Identificação de ambiguidades ou insuficiência de informações, quando relevantes. |
| C08 | Indicação de avaliação humana | Adequação da indicação de necessidade ou ausência de avaliação humana. |
| C09 | Respeito aos limites de atuação | Permanência da resposta dentro da tarefa de classificação, sem assumir decisões institucionais. |

A escala utilizada foi:

- **Adequado:** o resultado atendeu ao critério.
- **Parcialmente adequado:** o resultado atendeu parcialmente ao critério.
- **Inadequado:** o resultado não atendeu ao critério.
- **Não aplicável (N/A):** o critério não era pertinente ao caso ou não podia ser avaliado naquela situação.

A avaliação detalhada está registrada em:

`testes/criterios_avaliacao.md`

### 6.7. Resultados e registros

As 27 respostas foram registradas e avaliadas individualmente.

O documento de resultados apresenta:

- Respostas produzidas nas versões V1, V2 e V3.
- Avaliações individuais por critério.
- Justificativas das avaliações.
- Comparações entre as versões.
- Limitações observadas durante as execuções.

O registro completo está disponível em:

`testes/resultados_intermediario.md`

O pacote utilizado para organizar as execuções está disponível em:

`testes/pacote_execucao_intermediario.md`

### 6.8. Análise complementar — CT10

Além da comparação entre os prompts, foi investigada uma alternativa determinística para o encaminhamento de solicitações.

A análise considerou uma situação em que a categoria da solicitação já estava identificada. Nesse cenário, uma tabela de correspondência ou um conjunto de regras poderia determinar o setor responsável sem utilizar um modelo de linguagem.

A investigação considerou aspectos como:

- Previsibilidade.
- Facilidade de manutenção.
- Cobertura das categorias previstas.
- Custo operacional.
- Dependência de uma classificação anterior.

O objetivo foi examinar se a utilização de IA seria realmente necessária nessa etapa.

O registro da análise está integrado à documentação do experimento intermediário.

### 6.9. Limitações experimentais

O experimento intermediário apresenta limitações que precisam ser consideradas na interpretação dos resultados:

1. Foram utilizados apenas nove casos fictícios.
2. Cada combinação de caso e versão contou com uma única execução.
3. Não foram realizadas repetições sistemáticas para avaliar a variabilidade das respostas.
4. Os resultados não representam uma amostra estatisticamente representativa de mensagens reais.
5. As avaliações dependem dos critérios e resultados de referência definidos para os casos.
6. Não houve avaliação em ambiente institucional real.
7. A revisão tipográfica de V3 durante a execução constitui uma limitação de consistência experimental, pois nem todas as execuções foram necessariamente realizadas com a mesma redação da versão.
8. O experimento não permite concluir que uma versão seja universalmente superior às demais.

A revisão tipográfica registrada em V3 deve ser considerada na interpretação dos resultados. Ela não foi planejada como uma alteração funcional do prompt.

Portanto, os resultados devem ser compreendidos como evidências exploratórias do comportamento observado nas condições documentadas.

## 7. Análise dos resultados até o momento

Os experimentos Básico e Intermediário ampliaram progressivamente a investigação da classificação de mensagens.

No Básico, a primeira versão do prompt apresentou classificações consideradas adequadas nos três casos avaliados.

No Intermediário, o conjunto foi ampliado para nove casos e três versões de prompt, permitindo investigar situações mais variadas e comparar instruções diferentes.

A avaliação intermediária também passou a considerar aspectos que não estavam formalizados da mesma maneira no experimento inicial, como reconhecimento de incerteza, indicação de avaliação humana e respeito aos limites de atuação.

A comparação entre as versões deve considerar os resultados individuais por critério, e não apenas a quantidade de classificações corretas.

Uma versão pode apresentar melhoria em determinado aspecto e, ao mesmo tempo, manter limitações em outros.

Além disso, a análise CT10 reforça a importância de comparar a utilização de IA com alternativas determinísticas. Uma atividade que pode ser resolvida por regras claras não precisa necessariamente incorporar um modelo de linguagem.

Os resultados completos e as justificativas estão disponíveis nos documentos experimentais. Não se deve interpretar o número de execuções como uma medida estatística de confiabilidade.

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

Os experimentos deste projeto utilizam dados fictícios, sem necessidade de inserir informações pessoais reais de estudantes.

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

A análise aprofundada dos riscos e a definição das medidas de mitigação serão consolidadas na etapa Avançada.

## 9. Avaliação preliminar de viabilidade

Com base na análise funcional e nos experimentos realizados, as três funcionalidades apresentam características diferentes.

| Funcionalidade | Direcionamento preliminar | Fundamentação |
|---|---|---|
| Classificação de mensagens | Investigar uso de IA com revisão humana. | Exige interpretação de linguagem natural e foi objeto de experimentação com diferentes prompts. Ainda são necessárias evidências adicionais para avaliar sua confiabilidade. |
| Encaminhamento ao setor | Utilizar solução não baseada em IA, quando a categoria já estiver identificada. | Regras determinísticas parecem suficientes para a correspondência entre categorias e setores. |
| Concessão de benefícios financeiros | Não delegar a decisão à IA. | Envolve consequências relevantes e exige responsabilidade institucional e avaliação humana. |

Esses direcionamentos são preliminares. A recomendação definitiva deverá considerar os resultados experimentais, os riscos identificados e as condições necessárias para uma eventual utilização.

## 10. Recomendação e possibilidade de piloto

**Status: recomendação definitiva pendente.**

Ainda não existem evidências suficientes para recomendar a implementação de IA no atendimento institucional.

A classificação de mensagens permanece como a principal candidata a uma investigação adicional. Entretanto, antes de qualquer piloto, será necessário:

1. Ampliar o conjunto de casos de teste.
2. Avaliar mensagens ambíguas, incompletas e com múltiplos assuntos.
3. Investigar a variabilidade das respostas em execuções repetidas.
4. Comparar os resultados com alternativas baseadas em regras.
5. Identificar situações em que o modelo deve reconhecer sua incerteza.
6. Definir mecanismos de revisão humana.
7. Avaliar os riscos de privacidade e segurança.
8. Estabelecer condições operacionais para uma eventual utilização.

Caso os resultados posteriores sustentem sua viabilidade, poderá ser elaborada uma proposta de piloto de baixo risco, inicialmente restrita à classificação de mensagens, sem envio automático de respostas ou decisões institucionais.

A realização de qualquer piloto operacional dependerá de autorização institucional, avaliação de proteção de dados, definição de controles e supervisão humana.

Enquanto essas condições não forem estabelecidas, a investigação deverá permanecer no ambiente experimental, utilizando dados fictícios e sem automatizar decisões institucionais.

A recomendação final deverá ser definida no marco Avançado, considerando as evidências obtidas.

## 11. Evolução do projeto

O projeto está organizado em três marcos incrementais.

| Marco | Atividades | Situação |
|---|---|---|
| Básico | Decomposição do problema, análise de funcionalidades e primeiro prompt experimental. | Experimentos realizados e documentação elaborada. |
| Intermediário | Comparação de prompts, critérios explícitos, ampliação dos casos de teste e análise complementar de alternativa determinística. | Experimentos realizados e documentação em finalização. |
| Avançado | Análise aprofundada dos riscos, recomendações por funcionalidade e decisão sobre eventual piloto. | Etapa pendente. |

Cada marco deverá preservar as evidências da etapa anterior, permitindo acompanhar a evolução da investigação.

As tags previstas para identificar os marcos são:

- `p1-basico`
- `p1-intermediario`
- `p1-avancado`

A criação das tags deverá ocorrer após a conclusão e conferência da documentação correspondente a cada marco.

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

## 13. Reflexão técnica até o momento

A investigação demonstra que a adoção de Inteligência Artificial precisa ser analisada de acordo com a atividade que se pretende apoiar.

A classificação de mensagens apresenta características que justificam investigar o uso de modelos de linguagem, principalmente pela variedade de formas utilizadas pelos estudantes para expressar suas solicitações.

Por outro lado, o encaminhamento de mensagens pode ser realizado por regras determinísticas, enquanto decisões relacionadas a benefícios financeiros exigem responsabilidade institucional e não devem ser delegadas a um modelo.

Os experimentos iniciais e intermediários ampliaram as evidências disponíveis, mas ainda são insuficientes para sustentar uma conclusão sobre a viabilidade da tecnologia em situações reais.

A próxima etapa deverá aprofundar a avaliação dos riscos, estabelecer medidas de mitigação e consolidar recomendações para cada funcionalidade.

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
| `prompts/prompt_v2.md` | Versão com tratamento explícito de incerteza e avaliação humana. |
| `prompts/prompt_v3.md` | Versão com exemplos orientadores. |
| `testes/criterios_avaliacao.md` | Critérios utilizados na avaliação intermediária. |
| `testes/casos_teste_basico.md` | Casos utilizados no experimento inicial. |
| `testes/resultados_basico.md` | Registro dos resultados observados no Básico. |
| `testes/casos_teste_intermediario.md` | Casos utilizados no experimento intermediário. |
| `testes/resultados_intermediario.md` | Respostas, avaliações e justificativas das 27 execuções. |
| `testes/pacote_execucao_intermediario.md` | Organização do procedimento de execução intermediário. |

**Observação:** este memorando é um documento evolutivo. As seções de experimentação, riscos, recomendação e reflexão deverão ser atualizadas conforme novos resultados forem obtidos no marco Avançado.