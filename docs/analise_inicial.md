# Análise Inicial do Problema — P1

## 1. Contextualização

O projeto P1 investiga a viabilidade da utilização de Inteligência Artificial em uma instituição de ensino digital que recebe milhares de mensagens mensalmente de estudantes e demais usuários.

As solicitações abrangem diferentes assuntos acadêmicos e administrativos, incluindo:

- Matrículas e procedimentos de ingresso;
- Solicitação e emissão de documentos;
- Pagamentos e questões financeiras;
- Calendário acadêmico;
- Revisão de notas;
- Problemas de acesso ao ambiente virtual;
- Outras solicitações administrativas.

Diante do volume de mensagens, a direção da instituição considera utilizar Inteligência Artificial para apoiar atividades de atendimento, organização e tomada de decisão.

Entre as possibilidades estão a classificação de mensagens, identificação de prioridades, encaminhamento aos setores responsáveis, elaboração de respostas e automatização de determinadas interações.

Entretanto, a adoção dessas tecnologias envolve questões relacionadas à confiabilidade, privacidade, segurança, custos e consequências de eventuais erros.

Assim, a investigação não parte do pressuposto de que a utilização de IA seja necessariamente vantajosa. O objetivo é avaliar quais atividades poderiam se beneficiar dessa tecnologia, quais seriam melhor resolvidas por métodos convencionais e quais deveriam permanecer sob responsabilidade humana.

## 2. Definição do problema

O problema central consiste na necessidade de organizar e tratar um grande volume de solicitações recebidas pela instituição, garantindo que cada mensagem seja interpretada, classificada e encaminhada adequadamente.

O volume de mensagens pode dificultar a identificação de prioridades, aumentar o tempo de atendimento e gerar retrabalho quando uma solicitação é direcionada incorretamente.

Além disso, algumas mensagens podem apresentar características que dificultam seu processamento, como:

- Linguagem informal ou pouco objetiva;
- Informações incompletas;
- Presença de mais de um assunto na mesma mensagem;
- Solicitações ambíguas;
- Necessidade de interpretação contextual;
- Informações que exigem consulta às regras institucionais.

A questão principal, portanto, não é simplesmente verificar se um modelo de linguagem consegue processar essas mensagens, mas determinar se sua utilização representa uma solução adequada para cada atividade do processo de atendimento.

### 2.1. Pergunta de investigação

**Esse problema deveria realmente ser resolvido com Inteligência Artificial?**

A investigação busca responder a essa pergunta por meio da decomposição do processo institucional, da análise de funcionalidades, da experimentação com modelos de linguagem e da comparação com alternativas não baseadas em IA.

## 3. Decomposição do processo institucional

Para analisar a viabilidade da utilização de IA, o processo de atendimento foi dividido em atividades menores.

Essa decomposição permite avaliar cada atividade individualmente, evitando tratar todo o atendimento como um único problema que necessariamente exigiria Inteligência Artificial.

| Etapa | Descrição | Necessidade principal |
|---|---|---|
| Recebimento | Entrada das mensagens dos estudantes | Registrar a solicitação |
| Interpretação | Compreensão do conteúdo da mensagem | Identificar a intenção |
| Classificação | Identificação da categoria da solicitação | Organizar as demandas |
| Priorização | Identificação da urgência ou relevância | Aplicar critérios de prioridade |
| Encaminhamento | Direcionamento ao setor responsável | Aplicar regras institucionais |
| Preparação de resposta | Elaboração de uma resposta ao estudante | Produzir conteúdo adequado |
| Atendimento | Tratamento e resolução da solicitação | Aplicar procedimentos institucionais |
| Decisão | Avaliação de solicitações acadêmicas ou financeiras | Aplicar critérios e responsabilidade humana |

As etapas apresentam necessidades distintas. Algumas envolvem interpretação de linguagem natural, enquanto outras dependem principalmente de regras previamente estabelecidas ou de decisões que exigem responsabilidade institucional.

Por esse motivo, a adequação de modelos de linguagem deve ser avaliada individualmente.

## 4. Identificação das oportunidades de utilização de IA

A partir da decomposição do processo, foram identificadas seis possibilidades de utilização de Inteligência Artificial.

### 4.1. Classificação de mensagens

Consiste em analisar o conteúdo de uma mensagem e identificar a categoria correspondente à solicitação.

Essa atividade pode envolver interpretação de linguagem natural, especialmente quando o estudante utiliza expressões informais, apresenta informações de maneira desorganizada ou aborda mais de um assunto.

Um modelo de linguagem pode ser considerado candidato para essa atividade, pois consegue interpretar diferentes formas de expressão e produzir uma classificação acompanhada de justificativa.

Entretanto, classificações incorretas podem provocar encaminhamentos inadequados, atrasos e retrabalho.

### 4.2. Priorização de solicitações

Consiste em identificar quais solicitações precisam de tratamento prioritário.

Embora um modelo de linguagem possa interpretar o contexto de uma mensagem, a definição de prioridade depende de critérios institucionais, como prazos, situações de urgência e regras de atendimento.

Uma alternativa seria combinar critérios determinísticos com apoio limitado de IA na interpretação da mensagem.

A utilização de IA sem critérios objetivos poderia produzir prioridades inconsistentes ou difíceis de justificar.

### 4.3. Encaminhamento ao setor responsável

Consiste em direcionar uma solicitação ao setor responsável pelo seu tratamento.

Quando a categoria da mensagem já foi identificada, o encaminhamento pode ser realizado por meio de uma tabela de correspondência entre categorias e setores.

Por exemplo, solicitações classificadas como pagamentos poderiam ser direcionadas ao setor financeiro.

Nesse cenário, uma solução baseada em regras tende a ser suficiente, não sendo necessário utilizar um modelo de linguagem para executar uma correspondência previamente definida.

### 4.4. Elaboração de respostas

Consiste em produzir rascunhos de respostas para auxiliar os profissionais responsáveis pelo atendimento.

Modelos de linguagem podem organizar informações e produzir textos em linguagem natural.

Entretanto, existe o risco de geração de informações incorretas, respostas incompletas ou afirmações que não estejam fundamentadas nas regras institucionais.

Por esse motivo, a elaboração de respostas deve ser investigada considerando a disponibilidade de informações confiáveis e a necessidade de revisão humana.

### 4.5. Envio automático de respostas

Consiste em encaminhar respostas diretamente aos estudantes sem intervenção humana em cada interação.

Essa possibilidade apresenta riscos adicionais, pois um erro de interpretação ou uma resposta inadequada pode chegar diretamente ao destinatário.

Mesmo quando uma resposta parece simples, é necessário verificar se o conteúdo pode ser resolvido com segurança e se existem informações institucionais suficientes para fundamentá-la.

A automatização do envio não deve ser considerada consequência automática da capacidade de geração de texto.

### 4.6. Apoio a decisões acadêmicas e financeiras

Consiste em utilizar informações de solicitações para auxiliar avaliações que podem afetar a situação acadêmica ou financeira dos estudantes.

Exemplos incluem revisão de notas, análise de documentação e concessão de benefícios financeiros.

Essas atividades podem envolver dados pessoais e informações que exigem proteção adequada.

Uma decisão incorreta pode produzir consequências relevantes. Portanto, não se considera adequado delegar a um modelo de linguagem a responsabilidade final por essas decisões.

Eventual utilização de IA deveria ser limitada a atividades auxiliares claramente delimitadas, sem substituir os critérios institucionais nem a avaliação humana responsável.

## 5. Funcionalidades selecionadas para investigação

Para atender aos objetivos do primeiro marco, foram selecionadas três funcionalidades com características distintas.

| Funcionalidade | Abordagem inicial | Justificativa |
|---|---|---|
| Classificação de mensagens | Candidata à utilização de LLM | Exige interpretação de linguagem natural |
| Encaminhamento ao setor responsável | Solução baseada em regras | Pode ser resolvido por correspondências determinísticas |
| Concessão de benefícios financeiros | Decisão sob responsabilidade humana | Possui impacto financeiro e exige aplicação de critérios institucionais |

A escolha permite comparar três situações diferentes: uma atividade potencialmente adequada à IA, uma atividade que pode ser resolvida por uma solução mais simples e uma atividade que exige cautela devido às consequências de uma decisão incorreta.

A classificação de mensagens foi selecionada como principal objeto de experimentação com modelos de linguagem.

O encaminhamento será analisado como alternativa não baseada em IA, enquanto a concessão de benefícios financeiros será utilizada para discutir os limites da delegação de decisões a sistemas automatizados.

## 6. Alternativas à utilização de modelos de linguagem

A investigação também considera que nem toda atividade precisa ser resolvida por Inteligência Artificial.

Entre as alternativas possíveis estão:

- Regras condicionais para identificar palavras-chave e padrões conhecidos;
- Tabelas de correspondência entre categorias e setores;
- Formulários estruturados para reduzir ambiguidades;
- Fluxos de atendimento previamente definidos;
- Critérios institucionais de prioridade;
- Análise humana para solicitações excepcionais ou de maior impacto.

Essas abordagens podem apresentar vantagens relacionadas à previsibilidade, simplicidade, facilidade de auditoria e controle sobre as regras utilizadas.

Entretanto, também podem apresentar limitações diante de mensagens pouco estruturadas, expressões variadas e solicitações que exigem interpretação contextual.

A comparação entre essas alternativas e os modelos de linguagem é importante para determinar se a complexidade adicional da IA é realmente justificada.

## 7. Hipóteses iniciais

Com base na análise do cenário, foram estabelecidas as seguintes hipóteses para orientar a investigação:

**Hipótese 1 — Classificação de mensagens:** modelos de linguagem podem ser úteis na interpretação e classificação de solicitações escritas em linguagem natural, mas seu desempenho precisa ser avaliado em situações variadas.

**Hipótese 2 — Encaminhamento:** regras determinísticas podem resolver o encaminhamento de solicitações quando a categoria e a correspondência com os setores estão bem definidas.

**Hipótese 3 — Decisões financeiras:** decisões relacionadas à concessão de benefícios financeiros não devem ser delegadas exclusivamente a modelos de linguagem, devido ao impacto potencial sobre os estudantes.

Essas hipóteses são preliminares e devem ser confrontadas com os resultados experimentais e a análise de riscos desenvolvida durante o projeto.

## 8. Limites da investigação

O projeto possui caráter analítico e experimental. Seu objetivo é avaliar a viabilidade da utilização de IA, e não construir ou implantar um sistema institucional.

Dessa forma, a investigação não contempla:

- Desenvolvimento de uma plataforma de atendimento;
- Integração com sistemas institucionais;
- Implementação de banco de dados;
- Automatização real do encaminhamento de mensagens;
- Envio de respostas a estudantes;
- Treinamento de modelos próprios;
- Tomada automatizada de decisões acadêmicas ou financeiras.

Os experimentos são realizados com mensagens fictícias, evitando a utilização de dados pessoais ou informações reais de estudantes.

Os resultados obtidos possuem caráter exploratório e não devem ser interpretados como comprovação de desempenho em ambiente real.

## 9. Desenvolvimento da investigação

A análise inicial estabeleceu a base para os três marcos incrementais do projeto.

### 9.1. P1 Básico

Nesta etapa foram realizadas a decomposição do problema, a seleção de funcionalidades, a análise preliminar de adequação da IA e a elaboração de um primeiro prompt protótipo.

Também foram definidos casos iniciais para observar a capacidade de classificação de mensagens.

### 9.2. P1 Intermediário

Nesta etapa, a investigação da classificação foi ampliada por meio da comparação de três versões de prompt: V1, V2 e V3.

Foram utilizados nove casos de teste fictícios, totalizando 27 execuções, correspondentes a uma execução para cada combinação de caso e versão de prompt.

A avaliação considerou critérios relacionados à correção da classificação, aderência ao conteúdo, clareza, completude, ausência de informações inventadas, respeito ao formato, reconhecimento de incerteza, indicação de avaliação humana e respeito aos limites de atuação.

Também foi realizada uma análise complementar, identificada como CT10, sobre o encaminhamento por regras determinísticas. Essa análise considerou que a categoria da solicitação já havia sido identificada previamente, concentrando-se na correspondência entre categorias e setores.

Os experimentos ampliaram a investigação sobre o comportamento dos prompts, mas possuem limitações: a amostra é pequena, cada combinação foi executada uma única vez e as mensagens utilizadas são fictícias.

Além disso, foram identificadas correções tipográficas durante a utilização do prompt V3, o que deve ser considerado na avaliação da consistência experimental.

### 9.3. P1 Avançado

A etapa avançada deverá consolidar as evidências produzidas, aprofundar a análise dos riscos éticos, operacionais e relacionados à proteção de dados e formular recomendações sobre a utilização ou não de IA em cada funcionalidade.

A recomendação final deverá considerar não apenas os resultados experimentais, mas também as limitações da investigação e a comparação com alternativas convencionais.

## 10. Considerações finais

A análise demonstra que o atendimento de uma instituição de ensino digital reúne atividades com necessidades e níveis de complexidade diferentes.

Embora modelos de linguagem possam contribuir para atividades que envolvem interpretação de linguagem natural, sua utilização não é necessariamente a alternativa mais adequada para todas as etapas do processo.

Soluções baseadas em regras podem ser suficientes para atividades previsíveis, enquanto decisões com impacto acadêmico ou financeiro exigem critérios institucionais e responsabilidade humana.

Portanto, a viabilidade da utilização de Inteligência Artificial deverá ser determinada a partir de evidências experimentais, comparação com alternativas mais simples e avaliação dos riscos envolvidos.

A investigação seguirá orientada pela pergunta central: **esse problema deveria realmente ser resolvido com Inteligência Artificial?**