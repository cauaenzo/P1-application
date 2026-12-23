# Análise de Riscos do Uso de Inteligência Artificial

## 1. Objetivo

Este documento identifica e analisa os principais riscos associados à possível utilização de Inteligência Artificial (IA) no atendimento de uma instituição de ensino digital.

A análise considera as três funcionalidades investigadas no projeto:

1. **Classificação de mensagens:** identificação do assunto principal de uma solicitação recebida.
2. **Encaminhamento de solicitações:** direcionamento das mensagens ao setor responsável, conforme regras previamente estabelecidas.
3. **Concessão de benefícios financeiros:** avaliação de solicitações relacionadas à concessão de benefícios, que não deve ter sua decisão final delegada a um modelo de IA.

O objetivo é identificar possíveis problemas técnicos, operacionais, éticos e relacionados à privacidade, além de estabelecer medidas que poderiam reduzir esses riscos em uma eventual utilização da tecnologia.

A análise é preliminar e não representa uma certificação de segurança ou uma avaliação jurídica da solução.

## 2. Riscos relacionados ao uso de modelos de linguagem

### 2.1. Geração de informações incorretas

Modelos de linguagem podem produzir respostas incorretas ou apresentar informações que não estão presentes na mensagem original.

No contexto analisado, isso poderia resultar em uma classificação inadequada, justificativas inconsistentes ou identificação incorreta das necessidades de um estudante.

**Possíveis consequências:**
- Classificação incorreta de solicitações.
- Interpretação equivocada do problema apresentado.
- Direcionamento inadequado de uma mensagem, caso a classificação seja utilizada como entrada para o encaminhamento.
- Necessidade de retrabalho por parte dos funcionários responsáveis.

**Medidas de mitigação:**
- Utilizar categorias previamente definidas.
- Estabelecer instruções claras nos prompts.
- Exigir respostas estruturadas.
- Avaliar a consistência das classificações por meio de casos de teste.
- Prever revisão humana para situações ambíguas ou de maior impacto.

### 2.2. Inconsistência nas respostas

Um modelo de linguagem pode apresentar resultados diferentes diante de mensagens semelhantes ou produzir respostas distintas em execuções separadas.

Essa característica representa um risco quando a instituição depende de classificações consistentes para organizar suas solicitações.

**Possíveis consequências:**
- Tratamento diferente para mensagens com conteúdos semelhantes.
- Dificuldade de estabelecer um padrão confiável de classificação.
- Aumento da necessidade de revisão humana.
- Redução da previsibilidade do processo.

**Medidas de mitigação:**
- Definir critérios objetivos de classificação.
- Manter versões controladas dos prompts.
- Registrar as configurações utilizadas durante os experimentos.
- Realizar execuções repetidas para avaliar a variabilidade dos resultados.
- Monitorar o comportamento do modelo durante uma eventual utilização.

### 2.3. Interpretação incorreta ou incompleta

Mensagens de estudantes podem apresentar múltiplos assuntos, informações insuficientes, linguagem informal ou descrições pouco claras.

O modelo pode identificar apenas parte da solicitação, ignorar informações relevantes ou interpretar incorretamente a necessidade apresentada.

**Possíveis consequências:**
- Identificação incorreta do assunto principal.
- Omissão de assuntos secundários relevantes.
- Classificação inadequada de mensagens ambíguas.
- Ausência de identificação de situações que exigem avaliação humana.

**Medidas de mitigação:**
- Orientar o modelo a identificar o assunto principal e os assuntos secundários.
- Permitir que o modelo reconheça quando as informações são insuficientes.
- Prever uma categoria para situações que não se enquadram adequadamente nas opções disponíveis.
- Estabelecer critérios para encaminhar casos ambíguos à avaliação humana.

### 2.4. Dependência excessiva do modelo

A utilização de IA sem mecanismos adequados de supervisão pode levar à dependência excessiva das classificações produzidas pelo modelo.

Esse risco é especialmente relevante quando os resultados influenciam processos administrativos ou decisões que afetam diretamente os estudantes.

**Possíveis consequências:**
- Aceitação automática de resultados incorretos.
- Redução da capacidade de avaliação crítica dos funcionários.
- Dificuldade de identificar falhas recorrentes.
- Delegação inadequada de responsabilidades ao sistema.

**Medidas de mitigação:**
- Manter a supervisão humana.
- Definir claramente os limites de atuação da IA.
- Não delegar decisões institucionais de maior impacto ao modelo.
- Estabelecer procedimentos para contestação e correção de resultados.

## 3. Riscos relacionados à privacidade e à proteção de dados

### 3.1. Exposição de dados pessoais

Mensagens recebidas por uma instituição de ensino podem conter informações pessoais, como nomes, endereços, documentos de identificação, contatos e outros dados relacionados aos estudantes.

O envio dessas informações a serviços externos de IA pode gerar riscos de exposição ou tratamento inadequado dos dados.

**Possíveis consequências:**
- Divulgação indevida de informações pessoais.
- Acesso não autorizado a dados dos estudantes.
- Utilização de informações fora da finalidade originalmente estabelecida.
- Descumprimento de obrigações relacionadas à proteção de dados.

**Medidas de mitigação:**
- Avaliar previamente os serviços de IA utilizados.
- Evitar o envio de informações pessoais desnecessárias.
- Aplicar técnicas de anonimização ou pseudonimização quando apropriado.
- Restringir o acesso aos dados.
- Verificar as condições de tratamento e armazenamento oferecidas pelo fornecedor.

### 3.2. Tratamento de informações pessoais de maior criticidade

Além dos dados pessoais comuns, mensagens institucionais podem apresentar informações que exigem cuidados adicionais, como registros acadêmicos, informações financeiras, documentos administrativos ou relatos pessoais.

É importante distinguir informações confidenciais ou de maior criticidade da categoria jurídica de dados pessoais sensíveis definida pela Lei Geral de Proteção de Dados (LGPD).

Nem toda informação acadêmica ou financeira é automaticamente classificada como dado pessoal sensível pela LGPD. Entretanto, isso não elimina a necessidade de proteção adequada.

**Possíveis consequências:**
- Exposição de informações que deveriam permanecer restritas.
- Utilização inadequada de dados em processos automatizados.
- Acesso indevido a informações particulares dos estudantes.
- Prejuízos à privacidade e à confiança na instituição.

**Medidas de mitigação:**
- Identificar quais informações são realmente necessárias para cada funcionalidade.
- Restringir o compartilhamento de dados.
- Adotar controles de acesso e armazenamento.
- Avaliar os riscos específicos de cada categoria de informação.
- Observar os princípios e as obrigações aplicáveis da LGPD.

### 3.3. Uso de serviços externos de IA

A utilização de APIs ou plataformas externas pode envolver o envio de mensagens institucionais para infraestrutura administrada por terceiros.

As condições de armazenamento, retenção e utilização dos dados podem variar conforme o fornecedor e o serviço contratado.

**Possíveis consequências:**
- Dependência das políticas de privacidade de terceiros.
- Incerteza sobre o tratamento das informações transmitidas.
- Dificuldade de garantir controle integral sobre os dados.
- Riscos relacionados à transferência e ao armazenamento de informações.

**Medidas de mitigação:**
- Avaliar os termos de serviço e as políticas de privacidade.
- Verificar as condições de retenção e utilização dos dados.
- Priorizar fornecedores que ofereçam garantias adequadas de proteção.
- Não transmitir informações reais de estudantes durante experimentos sem autorização e avaliação apropriadas.

## 4. Riscos éticos e de discriminação

### 4.1. Possibilidade de vieses

Modelos de linguagem podem reproduzir padrões inadequados presentes nos dados utilizados em seu treinamento ou apresentar comportamentos que prejudicam determinados grupos ou tipos de solicitação.

No contexto educacional, isso poderia resultar em interpretações diferentes para mensagens semelhantes.

**Possíveis consequências:**
- Tratamento desigual de solicitações.
- Interpretações inadequadas de mensagens escritas em diferentes estilos.
- Classificações influenciadas por características irrelevantes para a solicitação.
- Prejuízos à equidade no atendimento.

**Medidas de mitigação:**
- Avaliar o comportamento do modelo com mensagens variadas.
- Evitar utilizar características pessoais como critérios de classificação quando não forem necessárias.
- Revisar resultados potencialmente discriminatórios.
- Manter mecanismos de supervisão e contestação.

### 4.2. Falta de transparência

A utilização de IA pode dificultar a compreensão de como determinados resultados foram produzidos, especialmente quando não existem registros das instruções utilizadas ou dos critérios de avaliação.

**Possíveis consequências:**
- Dificuldade de justificar classificações.
- Redução da transparência do atendimento.
- Dificuldade de investigar erros.
- Perda de confiança por parte dos estudantes e funcionários.

**Medidas de mitigação:**
- Registrar as versões dos prompts.
- Documentar os critérios utilizados na avaliação.
- Manter histórico dos resultados relevantes.
- Informar adequadamente quando a IA participa de um processo.
- Permitir revisão humana quando necessário.

### 4.3. Delegação inadequada de decisões

A utilização de modelos de linguagem em processos institucionais exige limites claros sobre quais atividades podem ser automatizadas.

Uma classificação ou organização de mensagens não equivale à autorização para que o modelo tome decisões administrativas ou financeiras.

**Possíveis consequências:**
- Decisões sem avaliação adequada das circunstâncias individuais.
- Ausência de responsabilização clara.
- Prejuízos aos estudantes.
- Dificuldade de contestação de decisões.

**Medidas de mitigação:**
- Diferenciar atividades de apoio de decisões institucionais.
- Manter a decisão final sob responsabilidade humana nos processos de maior impacto.
- Definir responsabilidades dos funcionários envolvidos.
- Não utilizar a classificação produzida pelo modelo como justificativa suficiente para conceder ou negar benefícios.

## 5. Riscos operacionais

### 5.1. Falhas no processo de encaminhamento

O encaminhamento de solicitações depende da correspondência correta entre a categoria identificada e o setor responsável.

É importante distinguir dois problemas:

1. **Erro de classificação:** a mensagem é associada a uma categoria incorreta.
2. **Erro de encaminhamento:** uma categoria corretamente identificada é associada ao setor errado por uma regra inadequada.

O segundo problema pode ocorrer mesmo quando a classificação da mensagem está correta.

No P1 Intermediário, a análise complementar CT10 investigou o encaminhamento por regras determinísticas. Essa análise considerou que a categoria da mensagem já havia sido identificada previamente. Portanto, não avaliou a capacidade de interpretar mensagens livres, mas a correspondência entre categorias e setores.

**Possíveis consequências:**
- Solicitações enviadas ao setor incorreto.
- Atrasos no atendimento.
- Necessidade de reencaminhamento.
- Acúmulo de solicitações em determinados setores.

**Medidas de mitigação:**
- Definir regras explícitas de correspondência entre categorias e setores.
- Validar as regras com exemplos representativos.
- Registrar os encaminhamentos realizados.
- Prever procedimentos para corrigir direcionamentos inadequados.
- Revisar periodicamente as regras conforme mudanças organizacionais.

### 5.2. Indisponibilidade dos serviços

A utilização de serviços externos de IA depende da disponibilidade da plataforma e da infraestrutura utilizada.

Falhas de conexão, interrupções do fornecedor ou problemas de integração podem impedir a execução das atividades automatizadas.

**Possíveis consequências:**
- Interrupção temporária da classificação.
- Acúmulo de mensagens aguardando processamento.
- Atrasos no atendimento.
- Dependência de serviços externos.

**Medidas de mitigação:**
- Estabelecer procedimentos manuais alternativos.
- Monitorar a disponibilidade dos serviços.
- Prever mecanismos de recuperação.
- Evitar que o funcionamento integral do atendimento dependa exclusivamente da IA.

### 5.3. Alterações no comportamento dos modelos

Serviços de IA podem sofrer atualizações que modificam seu comportamento, desempenho ou características de funcionamento.

Uma versão de modelo diferente pode apresentar resultados distintos mesmo quando recebe o mesmo prompt.

**Possíveis consequências:**
- Redução da consistência das classificações.
- Alteração no comportamento observado durante os testes.
- Necessidade de reavaliar os prompts.
- Dificuldade de reproduzir resultados anteriores.

**Medidas de mitigação:**
- Registrar a identificação do modelo utilizado.
- Manter histórico das versões dos prompts.
- Reexecutar testes após alterações relevantes.
- Monitorar o desempenho ao longo do tempo.

### 5.4. Custos e dependência de fornecedores

A utilização contínua de serviços externos pode gerar custos relacionados ao volume de solicitações, ao processamento e às condições comerciais dos fornecedores.

Também existe o risco de dependência tecnológica de uma plataforma específica.

**Possíveis consequências:**
- Aumento dos custos operacionais.
- Alterações inesperadas nas condições comerciais.
- Dificuldade de migração para outros serviços.
- Dependência de infraestrutura externa.

**Medidas de mitigação:**
- Estimar os custos antes de uma eventual implementação.
- Comparar fornecedores e alternativas.
- Avaliar a possibilidade de substituição do serviço.
- Monitorar o volume de utilização.
- Considerar os custos de manutenção e supervisão humana.

## 6. Riscos específicos por funcionalidade

### 6.1. Classificação de mensagens

A classificação é a funcionalidade que apresenta maior potencial de utilização de modelos de linguagem no cenário analisado.

Entretanto, depende da capacidade do modelo de interpretar corretamente o conteúdo das mensagens e identificar os assuntos relevantes.

**Principais riscos:**
- Classificação incorreta.
- Omissão de assuntos secundários.
- Dificuldade com mensagens ambíguas.
- Interpretação inadequada de informações insuficientes.
- Inconsistência entre execuções.

**Medidas recomendadas:**
- Utilizar categorias previamente definidas.
- Estabelecer critérios claros de classificação.
- Permitir identificação de incerteza.
- Indicar avaliação humana em situações que exijam intervenção.
- Avaliar periodicamente a qualidade dos resultados.

Os experimentos do P1 Intermediário investigaram esses aspectos por meio de nove casos de teste e três versões de prompt. A comparação permitiu observar o comportamento das instruções em relação à classificação, à identificação de múltiplos assuntos, ao reconhecimento de incerteza e à indicação de avaliação humana.

Entretanto, os resultados não demonstram, isoladamente, que a classificação seria confiável em um ambiente real. A quantidade de casos e a ausência de execuções repetidas limitam a possibilidade de generalização e impedem uma avaliação adequada da variabilidade dos resultados.

### 6.2. Encaminhamento de solicitações

O encaminhamento pode ser realizado por regras determinísticas, desde que a categoria da solicitação já esteja identificada.

Diferentemente da classificação por modelo de linguagem, essa funcionalidade não precisa interpretar diretamente o texto livre da mensagem quando recebe uma categoria previamente definida.

**Principais riscos:**
- Correspondência incorreta entre categoria e setor.
- Regras incompletas ou desatualizadas.
- Ausência de tratamento para categorias sem setor correspondente.
- Falta de atualização das regras após mudanças organizacionais.

**Medidas recomendadas:**
- Criar uma tabela de correspondência entre categorias e setores.
- Testar individualmente cada regra.
- Prever tratamento para categorias sem correspondência.
- Registrar e revisar os encaminhamentos.
- Manter as regras atualizadas.

A análise complementar CT10 do P1 Intermediário considerou especificamente a aplicação de regras determinísticas após a identificação da categoria. Ela não deve ser interpretada como uma avaliação da capacidade de classificação do texto livre.

### 6.3. Concessão de benefícios financeiros

A concessão de benefícios financeiros envolve decisões que podem afetar diretamente as condições de vida e a permanência dos estudantes na instituição.

Por esse motivo, a decisão final não deve ser delegada a um modelo de linguagem.

A IA poderia, mediante avaliação adequada, auxiliar na organização de documentos ou na identificação inicial de informações necessárias, mas não substituir a análise dos responsáveis pela concessão.

**Principais riscos:**
- Interpretação incorreta de documentos.
- Omissão de informações relevantes.
- Avaliação inadequada das condições do estudante.
- Tratamento desigual de solicitações.
- Decisões sem justificativa suficiente.

**Medidas recomendadas:**
- Manter a decisão final sob responsabilidade humana.
- Definir critérios institucionais transparentes.
- Permitir revisão e contestação.
- Proteger os documentos e dados pessoais envolvidos.
- Não utilizar a saída de um modelo como fundamento exclusivo para conceder ou negar benefícios.

## 7. Matriz preliminar de riscos

A matriz abaixo apresenta uma avaliação qualitativa preliminar dos riscos identificados.

As classificações de probabilidade e impacto representam hipóteses de análise, não medições estatísticas nem resultados de uma avaliação quantitativa realizada em ambiente real.

| Risco | Probabilidade preliminar | Impacto potencial |
|---|---|---|
| Classificação incorreta de mensagens | Média | Médio |
| Omissão de assuntos secundários | Média | Médio |
| Interpretação inadequada de mensagens ambíguas | Média | Médio |
| Inconsistência entre execuções | Variável | Médio |
| Exposição de dados pessoais | Indeterminada | Alto |
| Tratamento inadequado de informações de maior criticidade | Indeterminada | Alto |
| Vieses nas classificações | Indeterminada | Médio ou alto |
| Falha na correspondência entre categoria e setor | Média | Médio |
| Indisponibilidade de serviços externos | Variável | Médio |
| Alterações no comportamento do modelo | Variável | Médio |
| Custos operacionais acima do previsto | Indeterminada | Médio |
| Delegação inadequada de decisões financeiras | Dependente da implementação | Alto |

A classificação apresentada deverá ser revisada caso sejam obtidas evidências adicionais, especialmente por meio de testes mais abrangentes, avaliação de requisitos operacionais e análise das condições reais de utilização.

A ausência de dados suficientes impede atribuir probabilidades estatísticas confiáveis aos riscos identificados.

## 8. Princípios para uma eventual utilização de IA

Com base nos riscos identificados, uma eventual utilização de IA no atendimento educacional deveria observar os seguintes princípios:

1. **Supervisão humana:** resultados produzidos por IA devem poder ser revisados por pessoas responsáveis pelo atendimento.
2. **Transparência:** a participação da IA nos processos deve ser documentada e comunicada de maneira adequada.
3. **Proteção de dados:** informações pessoais devem ser tratadas conforme a legislação aplicável e os princípios de necessidade e finalidade.
4. **Limitação de atuação:** a IA deve executar apenas atividades para as quais tenha sido avaliada e autorizada.
5. **Rastreabilidade:** versões de prompts, modelos e resultados relevantes devem ser registradas.
6. **Avaliação contínua:** o desempenho deve ser acompanhado e reavaliado periodicamente.
7. **Responsabilização:** decisões institucionais devem permanecer sob responsabilidade dos agentes competentes.
8. **Possibilidade de correção:** devem existir procedimentos para identificar, revisar e corrigir resultados inadequados.

Esses princípios são importantes para evitar que a automação seja tratada como substituta da responsabilidade institucional.

## 9. Direcionamento para o P1 Avançado

No P1 Avançado, a análise de riscos deverá ser consolidada com base nos resultados experimentais e nas conclusões obtidas durante as etapas anteriores.

Entre os aspectos que deverão receber atenção estão:

- Avaliação da confiabilidade da classificação de mensagens.
- Identificação dos limites de utilização de modelos de linguagem.
- Análise da viabilidade do encaminhamento determinístico.
- Definição dos casos que exigem avaliação humana.
- Avaliação dos riscos relacionados à privacidade e à proteção de dados.
- Identificação de requisitos mínimos para uma eventual utilização em ambiente real.
- Análise das responsabilidades envolvidas na operação.

Também será necessário considerar as limitações dos experimentos realizados no P1 Intermediário.

A investigação utilizou nove casos de classificação, três versões de prompt e uma execução por combinação, totalizando 27 execuções. Essa quantidade permite uma comparação exploratória entre as versões, mas não permite medir adequadamente a variabilidade dos resultados em execuções repetidas.

Além disso, durante a utilização do prompt V3, foram identificadas correções tipográficas em sua redação. Essa ocorrência deverá ser considerada como uma limitação de consistência experimental, pois não há garantia de que todas as execuções tenham utilizado exatamente a mesma redação.

Os resultados também foram produzidos com mensagens fictícias, não representando necessariamente a diversidade e a complexidade das solicitações reais de uma instituição de ensino.

Essas limitações deverão ser consideradas antes de qualquer recomendação de implementação.

## 10. Conclusão

A análise demonstra que a utilização de Inteligência Artificial no atendimento educacional apresenta oportunidades, mas também envolve riscos técnicos, operacionais, éticos e relacionados à proteção de dados.

A classificação de mensagens apresenta potencial para utilização de modelos de linguagem, desde que existam critérios claros, mecanismos de avaliação e possibilidade de revisão humana.

O encaminhamento de solicitações pode ser realizado por regras determinísticas, desde que a categoria já esteja identificada e exista uma correspondência validada entre categorias e setores.

Já a concessão de benefícios financeiros exige maior cautela. A decisão final deve permanecer sob responsabilidade humana, não sendo apropriado delegá-la exclusivamente a um modelo de linguagem.

Portanto, a adoção de IA não deve ser considerada viável apenas pela capacidade de produzir resultados aparentemente adequados em experimentos. É necessário avaliar a confiabilidade, a segurança, a proteção de dados, os custos, a transparência e os impactos sobre os estudantes.

A recomendação definitiva sobre a utilização de IA no cenário analisado deverá considerar o conjunto das evidências produzidas durante o projeto, as limitações experimentais identificadas e os controles necessários para reduzir os riscos.