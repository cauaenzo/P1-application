# Análise Preliminar de Riscos — P1

## 1. Objetivo

Este documento identifica os principais riscos associados à possível utilização de Inteligência Artificial no processo de atendimento de uma instituição de ensino digital.

A instituição recebe milhares de mensagens mensalmente, incluindo solicitações acadêmicas, administrativas e financeiras. Parte dessas mensagens pode conter dados pessoais, informações sobre pagamentos, documentos e registros relacionados à vida acadêmica dos estudantes.

Nesse contexto, a utilização de modelos de linguagem e outras soluções automatizadas exige uma avaliação que considere não apenas a capacidade técnica das ferramentas, mas também os possíveis impactos de erros, falhas operacionais e tratamentos inadequados de informações.

A análise contempla riscos relacionados à confiabilidade, privacidade, segurança, aspectos éticos e operação institucional.

## 2. Riscos relacionados aos modelos de linguagem

### 2.1. Alucinações e informações incorretas

Modelos de linguagem podem produzir respostas aparentemente coerentes, mas que apresentam informações incorretas ou não fundamentadas nos dados fornecidos.

No contexto institucional, isso pode ocorrer durante a classificação de mensagens, elaboração de respostas ou interpretação de solicitações.

**Exemplo:** um modelo pode elaborar uma resposta afirmando que determinado documento foi recebido ou que um pagamento foi confirmado, mesmo sem possuir evidências dessas informações.

**Possíveis impactos:**
- Orientações incorretas aos estudantes;
- Informações institucionais inconsistentes;
- Aumento de retrabalho;
- Perda de confiança no atendimento.

**Medidas de mitigação:**
- Restringir as respostas às informações disponíveis e verificáveis;
- Utilizar fontes institucionais confiáveis;
- Estabelecer critérios para reconhecimento de incerteza;
- Encaminhar situações não resolvidas para análise humana;
- Avaliar as respostas por meio de casos de teste.

### 2.2. Inconsistência nas respostas

Um mesmo modelo pode produzir respostas diferentes para mensagens semelhantes, especialmente quando existem ambiguidades ou variações na formulação das solicitações.

Essa característica pode dificultar a padronização do atendimento e gerar resultados inconsistentes.

**Possíveis impactos:**
- Classificações divergentes;
- Encaminhamentos inadequados;
- Diferenças no tratamento de solicitações semelhantes;
- Dificuldade de reproduzir resultados.

**Medidas de mitigação:**
- Utilizar prompts estruturados;
- Definir categorias e critérios de classificação;
- Estabelecer formatos de saída;
- Repetir testes com mensagens semelhantes;
- Registrar versões de prompts e modelos utilizados.

### 2.3. Interpretação incorreta de mensagens

Mensagens com linguagem informal, informações incompletas, erros de escrita ou múltiplos assuntos podem dificultar a identificação da intenção principal.

**Possíveis impactos:**
- Identificação incorreta da categoria;
- Omissão de assuntos secundários;
- Encaminhamento ao setor inadequado;
- Atrasos na resolução de solicitações.

**Medidas de mitigação:**
- Ampliar a diversidade dos casos de teste;
- Avaliar mensagens ambíguas e incompletas;
- Permitir identificação de múltiplos assuntos;
- Prever situações de incerteza;
- Estabelecer encaminhamento para revisão humana.

## 3. Riscos relacionados à privacidade e à LGPD

### 3.1. Exposição de dados pessoais

Mensagens recebidas pela instituição podem conter informações que identificam estudantes, como nomes, contatos, documentos e registros acadêmicos.

O envio desses dados a serviços externos de IA pode gerar riscos de exposição ou tratamento inadequado, dependendo das condições contratuais, técnicas e organizacionais do fornecedor.

**Possíveis impactos:**
- Acesso não autorizado a informações pessoais;
- Compartilhamento inadequado de dados;
- Violação de obrigações relacionadas à proteção de dados;
- Prejuízos aos titulares.

**Medidas de mitigação:**
- Utilizar dados fictícios ou adequadamente anonimizados nos experimentos;
- Avaliar o fornecedor e suas condições de tratamento de dados;
- Restringir o compartilhamento de informações ao mínimo necessário;
- Estabelecer controles de acesso;
- Definir procedimentos de retenção e descarte;
- Avaliar a necessidade de uma análise de impacto à proteção de dados.

### 3.2. Tratamento de informações sensíveis

Algumas solicitações podem conter informações pessoais sensíveis ou documentos cujo conteúdo exige proteção reforçada.

O tratamento dessas informações exige atenção especial, inclusive quanto à finalidade, necessidade, segurança e hipótese legal aplicável.

**Possíveis impactos:**
- Exposição de informações de natureza sensível;
- Tratamento incompatível com a finalidade informada;
- Uso excessivo de dados;
- Riscos de discriminação ou constrangimento.

**Medidas de mitigação:**
- Identificar previamente quais informações são realmente necessárias;
- Evitar o envio de documentos completos quando informações reduzidas forem suficientes;
- Restringir acessos;
- Avaliar a base legal aplicável ao tratamento;
- Aplicar medidas técnicas e administrativas de segurança.

### 3.3. Conformidade com a LGPD

A utilização de IA não elimina as responsabilidades da instituição relacionadas à Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018).

É necessário avaliar as finalidades do tratamento, as hipóteses legais aplicáveis, os direitos dos titulares, as responsabilidades dos agentes de tratamento e as medidas de segurança.

**Medidas de mitigação:**
- Identificar os papéis da instituição e dos fornecedores envolvidos;
- Documentar as operações de tratamento;
- Definir finalidades específicas;
- Avaliar as bases legais aplicáveis;
- Disponibilizar mecanismos para exercício dos direitos dos titulares;
- Envolver o responsável pela proteção de dados quando necessário.

A conformidade com a LGPD deve ser avaliada considerando o contexto concreto da operação. A simples utilização de uma ferramenta de IA não determina, por si só, a legalidade ou ilegalidade do tratamento.

## 4. Riscos éticos e de discriminação

### 4.1. Vieses nas respostas e classificações

Modelos de linguagem podem reproduzir padrões inadequados presentes nos dados utilizados durante seu desenvolvimento ou apresentar interpretações inconsistentes diante de diferentes formas de expressão.

No atendimento educacional, isso pode resultar em diferenças injustificadas na classificação ou no tratamento de solicitações.

**Possíveis impactos:**
- Tratamento desigual;
- Priorização inconsistente;
- Interpretação inadequada de mensagens;
- Redução da confiança dos estudantes.

**Medidas de mitigação:**
- Utilizar casos de teste variados;
- Avaliar mensagens com diferentes estilos de escrita;
- Verificar a consistência dos resultados;
- Monitorar diferenças injustificadas de tratamento;
- Manter revisão humana em situações relevantes.

### 4.2. Falta de transparência

Uma decisão ou classificação produzida por IA pode ser difícil de explicar quando não existem critérios documentados ou justificativas verificáveis.

Isso se torna especialmente relevante quando o resultado influencia o atendimento ou o tratamento de uma solicitação.

**Possíveis impactos:**
- Dificuldade de contestação;
- Falta de confiança;
- Problemas na identificação da origem de erros;
- Redução da capacidade de auditoria.

**Medidas de mitigação:**
- Registrar os critérios utilizados;
- Armazenar versões dos prompts;
- Manter registros adequados das execuções;
- Informar quando houver participação relevante de sistemas automatizados;
- Permitir revisão e contestação de resultados.

### 4.3. Dependência excessiva da automação

Profissionais podem passar a aceitar resultados produzidos por IA sem verificar sua consistência ou adequação.

Esse comportamento pode transformar uma ferramenta de apoio em uma fonte de decisões não verificadas.

**Possíveis impactos:**
- Redução da supervisão;
- Propagação de erros;
- Dificuldade de identificar falhas;
- Perda de capacidade crítica dos profissionais.

**Medidas de mitigação:**
- Definir responsabilidades humanas;
- Estabelecer procedimentos de revisão;
- Capacitar os profissionais envolvidos;
- Evitar a delegação automática de decisões de alto impacto;
- Avaliar periodicamente a qualidade dos resultados.

## 5. Riscos operacionais e institucionais

### 5.1. Falhas no encaminhamento

Uma classificação incorreta ou uma regra desatualizada pode direcionar uma solicitação ao setor inadequado.

**Impactos:** atrasos, retrabalho e acúmulo de solicitações.

**Mitigação:** manter regras documentadas, revisar correspondências e prever encaminhamento manual para exceções.

### 5.2. Indisponibilidade de serviços

A utilização de fornecedores externos pode introduzir dependência de disponibilidade, conectividade, limites de utilização e alterações nos serviços oferecidos.

**Impactos:** interrupção do atendimento, aumento do tempo de resposta e dependência operacional.

**Mitigação:** manter procedimentos alternativos de atendimento, avaliar a disponibilidade contratada e estabelecer planos de continuidade.

### 5.3. Alterações no comportamento dos modelos

Atualizações de modelos, configurações ou serviços podem modificar os resultados obtidos, mesmo quando o prompt permanece igual.

**Impactos:** perda de consistência e redução da confiabilidade de resultados anteriormente avaliados.

**Mitigação:**
- Registrar modelos e versões quando disponíveis;
- Manter histórico de prompts;
- Reexecutar testes após alterações relevantes;
- Comparar resultados antes e depois de atualizações.

### 5.4. Custos e dependência tecnológica

A utilização contínua de serviços de IA pode gerar custos variáveis e dependência de fornecedores.

**Impactos:**
- Aumento de despesas operacionais;
- Dificuldade de substituição de fornecedores;
- Dependência de serviços externos;
- Necessidade de manutenção e acompanhamento.

**Mitigação:**
- Comparar custos com alternativas convencionais;
- Avaliar o volume de utilização;
- Considerar a possibilidade de substituição do fornecedor;
- Evitar utilizar IA em tarefas que possam ser resolvidas de forma mais simples.

## 6. Riscos específicos por funcionalidade

| Funcionalidade | Principais riscos | Controle recomendado |
|---|---|---|
| Classificação de mensagens | Erros de categoria, ambiguidades e omissão de assuntos | Testes diversificados e revisão humana |
| Encaminhamento | Regras incorretas ou desatualizadas | Correspondências determinísticas e tratamento de exceções |
| Concessão de benefícios financeiros | Decisões injustas, erros documentais e exposição de dados | Critérios institucionais, avaliação humana e proteção de dados |

A gravidade dos riscos depende do contexto de utilização, do tipo de informação processada e das consequências de cada erro.

## 7. Matriz preliminar de riscos

A matriz abaixo apresenta uma avaliação qualitativa inicial. As classificações deverão ser revisadas quando houver maior conhecimento sobre o contexto operacional e os controles existentes.

| Risco | Probabilidade preliminar | Impacto potencial |
|---|---|---|
| Classificação incorreta | Média | Médio |
| Geração de informação incorreta | Média | Alto |
| Exposição de dados pessoais | Variável | Alto |
| Tratamento inadequado de dados sensíveis | Variável | Alto |
| Encaminhamento incorreto | Média | Médio |
| Viés no tratamento de solicitações | Indeterminada | Alto |
| Indisponibilidade do fornecedor | Variável | Médio |
| Dependência excessiva da automação | Média | Alto |

As classificações não representam medições estatísticas. São hipóteses qualitativas para orientar a investigação e não devem ser interpretadas como avaliação definitiva de risco institucional.

## 8. Princípios para uma eventual utilização de IA

Caso a instituição decida investigar ou utilizar soluções de Inteligência Artificial, recomenda-se observar os seguintes princípios:

1. **Finalidade definida:** utilizar IA somente quando existir uma necessidade institucional identificada.
2. **Necessidade:** evitar processamento de informações além do necessário para a atividade.
3. **Proporcionalidade:** avaliar se os benefícios justificam a complexidade e os riscos.
4. **Transparência:** documentar a participação de sistemas automatizados.
5. **Supervisão humana:** manter pessoas responsáveis pelas atividades que exigem avaliação ou decisão.
6. **Segurança:** aplicar medidas técnicas e administrativas de proteção.
7. **Rastreabilidade:** registrar configurações, versões e resultados relevantes.
8. **Avaliação contínua:** revisar o desempenho e os riscos periodicamente.

## 9. Direcionamento para o P1 Avançado

A análise preliminar estabelece uma base para a avaliação aprofundada dos riscos no terceiro marco do projeto.

No P1 Avançado, deverão ser consolidados:

- Riscos éticos, operacionais e relacionados à LGPD;
- Medidas concretas de prevenção e mitigação;
- Responsabilidades humanas;
- Critérios de transparência e rastreabilidade;
- Condições necessárias para um eventual piloto;
- Recomendação final para cada funcionalidade.

Também será necessário avaliar se as medidas propostas são suficientes para justificar a utilização da tecnologia ou se determinadas funcionalidades devem permanecer sem IA.

## 10. Conclusão

A utilização de Inteligência Artificial no atendimento de uma instituição de ensino digital apresenta riscos que ultrapassam a possibilidade de erros técnicos.

A geração de informações incorretas, a classificação inadequada de solicitações, a exposição de dados pessoais e a dependência excessiva de sistemas automatizados podem produzir consequências relevantes para estudantes e para a instituição.

Por isso, a viabilidade da tecnologia deve ser avaliada considerando os riscos específicos de cada funcionalidade, a existência de alternativas mais simples e a capacidade institucional de estabelecer controles adequados.

A adoção de IA somente deverá ser considerada quando houver justificativa clara, benefícios demonstráveis e condições apropriadas de segurança, transparência e supervisão humana.