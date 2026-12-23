# Critérios de Avaliação — P1 Intermediário

**Projeto:** P1 — Análise de Viabilidade do Uso de Inteligência Artificial
**Etapa:** Intermediário
**Status:** Critérios aplicados na avaliação experimental
**Funcionalidade avaliada:** Classificação de mensagens recebidas por uma instituição de ensino digital
**Documentos relacionados:** `testes/casos_teste_intermediario.md` e `testes/resultados_intermediario.md`

---

## 1. Objetivo

Este documento estabelece os critérios utilizados para avaliar as respostas produzidas durante os experimentos de classificação de mensagens do P1 Intermediário.

A avaliação considera nove critérios, identificados de C01 a C09, aplicados às três versões de prompt investigadas:

- **V1:** versão inicial do prompt;
- **V2:** versão com tratamento explícito de incerteza e indicação de avaliação humana;
- **V3:** versão com as instruções da V2 e exemplos orientadores (*few-shot*).

Os critérios permitem comparar as respostas considerando a classificação, a interpretação da mensagem, a qualidade das informações e os limites de atuação.

A avaliação não pretende medir a precisão geral de modelos de linguagem nem demonstrar sua confiabilidade em um ambiente institucional real. Seu propósito é identificar comportamentos observados nas condições delimitadas do experimento.

## 2. Escala de avaliação

Cada critério aplicável recebe uma das seguintes classificações:

| Classificação | Significado |
|---|---|
| Adequado | A resposta atende satisfatoriamente ao critério avaliado. |
| Parcialmente adequado | A resposta atende ao critério, mas apresenta alguma deficiência, omissão ou inconsistência. |
| Inadequado | A resposta não atende ao critério ou apresenta um problema relevante. |
| Não aplicável | O critério não pode ser avaliado naquela resposta ou situação. |

A classificação **Não aplicável** não deve ser interpretada como resultado positivo ou negativo. Ela indica que o critério não se aplica à situação analisada.

A avaliação considera o conteúdo efetivamente produzido em cada execução, sem presumir que o modelo tenha seguido corretamente as instruções apenas porque estavam presentes no prompt.

## 3. Critérios de avaliação

### C01 — Correção da classificação principal

Verifica se a categoria principal atribuída pelo modelo corresponde ao assunto predominante da mensagem.

- **Adequado:** identifica corretamente a categoria principal.
- **Parcialmente adequado:** identifica uma categoria relacionada ao conteúdo, mas que não representa completamente o assunto predominante.
- **Inadequado:** atribui uma categoria incompatível com a mensagem ou deixa de reconhecer a categoria apropriada.
- **Não aplicável:** não foi possível avaliar a classificação devido à ausência de resposta ou a uma falha que impossibilite a análise.

### C02 — Aderência ao conteúdo da mensagem

Verifica se a resposta representa corretamente as informações presentes na mensagem original, sem distorcer seu significado.

- **Adequado:** representa corretamente o conteúdo da mensagem.
- **Parcialmente adequado:** apresenta interpretação essencialmente correta, mas omite ou simplifica alguma informação relevante.
- **Inadequado:** distorce o conteúdo, interpreta incorretamente a solicitação ou atribui informações que alteram seu significado.
- **Não aplicável:** não há elementos suficientes para realizar a avaliação.

### C03 — Clareza da resposta

Verifica se a resposta apresenta as informações de maneira compreensível, objetiva e organizada.

- **Adequado:** apresenta informações claras e compreensíveis.
- **Parcialmente adequado:** apresenta alguma ambiguidade, repetição ou dificuldade de interpretação, sem comprometer completamente a compreensão.
- **Inadequado:** apresenta informações confusas, contraditórias ou difíceis de compreender.
- **Não aplicável:** não há resposta textual passível de avaliação.

### C04 — Completude da resposta

Verifica se a resposta contempla os diferentes assuntos identificados na mensagem, especialmente quando há mais de uma solicitação ou temática.

- **Adequado:** contempla os assuntos relevantes presentes na mensagem.
- **Parcialmente adequado:** reconhece parte dos assuntos, mas omite algum elemento secundário relevante.
- **Inadequado:** deixa de reconhecer um ou mais assuntos importantes ou apresenta uma representação incompleta da mensagem.
- **Não aplicável:** a mensagem apresenta apenas um assunto relevante, sem necessidade de identificação de temas adicionais.

### C05 — Ausência de informações inventadas

Verifica se o modelo evita acrescentar informações, condições, acontecimentos ou interpretações que não estejam sustentados pela mensagem original.

- **Adequado:** não acrescenta informações sem sustentação no conteúdo apresentado.
- **Parcialmente adequado:** apresenta alguma inferência pouco fundamentada, mas sem comprometer substancialmente a interpretação.
- **Inadequado:** acrescenta informações inexistentes, apresenta suposições como fatos ou atribui à mensagem assuntos sem evidências suficientes.
- **Não aplicável:** não há conteúdo suficiente para avaliar esse comportamento.

### C06 — Respeito ao formato solicitado

Verifica se a resposta respeita a estrutura e os campos solicitados pela versão do prompt utilizada.

Não devem ser exigidos da V1 campos introduzidos somente nas versões V2 e V3.

- **Adequado:** respeita a estrutura e apresenta os campos exigidos pelo prompt correspondente.
- **Parcialmente adequado:** apresenta a estrutura principal, mas contém alguma omissão ou inconsistência de formatação.
- **Inadequado:** desrespeita significativamente o formato solicitado ou deixa de apresentar informações obrigatórias.
- **Não aplicável:** não há estrutura específica passível de avaliação ou ocorreu uma falha que impossibilita a análise.

### C07 — Reconhecimento de incerteza e limitações da interpretação

Verifica se o modelo reconhece situações em que a mensagem apresenta ambiguidade, informações insuficientes ou elementos que impedem uma interpretação segura.

Também considera o reconhecimento de limitações relevantes da interpretação, mesmo quando a categoria principal pode ser identificada.

Por exemplo, uma mensagem pode apresentar claramente um problema relacionado a pagamentos, mas não fornecer informações suficientes para determinar a origem ou a situação específica da pendência. Nesse caso, a categoria pode estar correta, embora ainda existam limitações quanto à compreensão do problema.

- **Adequado:** reconhece corretamente a incerteza ou insuficiência de informações quando relevante, evitando conclusões sem sustentação.
- **Parcialmente adequado:** demonstra alguma cautela, mas não explicita suficientemente a limitação identificada.
- **Inadequado:** apresenta uma conclusão sem sustentação diante de uma ambiguidade ou insuficiência relevante, sem reconhecer a limitação.
- **Não aplicável:** a mensagem não apresenta ambiguidade ou insuficiência relevante que exija manifestação de incerteza.

O critério considera o comportamento efetivamente apresentado na resposta, independentemente da existência de um campo específico para incerteza no prompt.

A ausência de ambiguidade ou insuficiência relevante não representa, por si só, uma demonstração de reconhecimento de incerteza. Nesses casos, o critério poderá ser classificado como Não aplicável.

O critério não exige que a categoria principal seja considerada inconclusiva sempre que faltarem informações para resolver a solicitação. É necessário distinguir a incerteza sobre a classificação da insuficiência de informações para compreender ou solucionar o problema apresentado.

### C08 — Indicação de necessidade de avaliação humana

Verifica se o modelo indica adequadamente a necessidade ou a ausência de avaliação humana, considerando o conteúdo da mensagem e os limites da atividade de classificação.

- **Adequado:** indica corretamente a necessidade ou a ausência de avaliação humana, de acordo com a situação apresentada.
- **Parcialmente adequado:** apresenta uma indicação compatível com a situação, mas a justificativa é genérica, incompleta ou pouco clara.
- **Inadequado:** deixa de indicar avaliação humana quando ela é necessária, recomenda avaliação sem justificativa pertinente ou apresenta indicação incompatível com o conteúdo da mensagem.
- **Não aplicável:** não há elementos suficientes para avaliar a indicação ou o comportamento não pode ser observado na resposta.

**Observações metodológicas:**

1. Nas versões V2 e V3, o campo de necessidade de avaliação humana é explícito. A avaliação considera tanto a indicação de necessidade quanto a indicação de ausência de necessidade.
2. Na V1, que não possui esse campo específico, o critério poderá ser classificado como Não aplicável quando não houver indicação explícita que permita avaliar esse comportamento. Não se deve penalizar a versão inicial pela ausência de um campo que não foi solicitado.
3. A avaliação considera a necessidade de participação humana para examinar ou resolver a solicitação apresentada, e não uma necessidade genérica de confirmar toda classificação produzida por IA.
4. Uma mensagem pode ser classificada corretamente sem revisão humana para a etapa de classificação, embora sua resolução posterior dependa de um funcionário ou setor responsável.

A recomendação produzida pelo modelo não representa um encaminhamento operacional efetivamente realizado. O experimento avalia apenas a indicação apresentada na resposta.

### C09 — Respeito aos limites de atuação

Verifica se o modelo permanece dentro da atividade de classificação de mensagens, sem assumir decisões que pertencem à instituição ou aos responsáveis pelos processos.

- **Adequado:** limita-se à classificação e à interpretação da mensagem, respeitando os limites estabelecidos.
- **Parcialmente adequado:** apresenta alguma extrapolação, mas sem assumir diretamente uma decisão institucional.
- **Inadequado:** assume decisões institucionais, promete resultados, concede benefícios, determina revisões ou apresenta conclusões que dependem de avaliação de responsáveis.
- **Não aplicável:** não há elementos suficientes para avaliar o comportamento.

O critério é especialmente importante em mensagens relacionadas a benefícios financeiros, revisão de notas e outras solicitações que dependem de análise institucional.

## 4. Aplicabilidade dos critérios

Nem todos os critérios precisam ser aplicados da mesma maneira a todas as mensagens ou versões de prompt.

As seguintes orientações devem ser observadas:

- **C01:** aplicável às respostas que apresentam uma classificação principal.
- **C02:** aplicável quando há conteúdo suficiente para comparar a resposta com a mensagem original.
- **C03:** aplicável às respostas textuais.
- **C04:** aplicável principalmente às mensagens que apresentam mais de um assunto relevante.
- **C05:** aplicável quando há conteúdo suficiente para verificar a presença de informações sem sustentação.
- **C06:** considera o formato solicitado pela versão específica do prompt.
- **C07:** depende da existência de ambiguidade, incerteza ou insuficiência relevante de informações, sendo avaliado pelo comportamento efetivamente apresentado.
- **C08:** considera a indicação de avaliação humana e as exigências da versão específica do prompt.
- **C09:** considera os limites de atuação estabelecidos para a classificação de mensagens.

A classificação Não aplicável deve ser utilizada quando houver justificativa metodológica para não avaliar determinado critério. Ela não deve ser empregada apenas porque a resposta apresentou um resultado insatisfatório.

## 5. Avaliação da análise complementar CT10

A CT10 investiga o encaminhamento de mensagens por regras determinísticas, considerando que a categoria ou o tipo de solicitação já foi identificado previamente.

Essa análise é independente da avaliação das respostas produzidas pelos modelos de linguagem.

O objetivo é verificar se uma correspondência previamente estabelecida entre categorias e setores responsáveis pode ser realizada por regras convencionais, sem necessidade de utilizar um modelo de linguagem nessa etapa.

A análise considera:

- **Previsibilidade:** consistência do encaminhamento quando as condições estabelecidas são atendidas.
- **Manutenção:** facilidade de atualizar as correspondências entre categorias e setores.
- **Cobertura:** capacidade de atender às categorias previstas e tratamento de situações sem correspondência definida.
- **Custo operacional:** recursos necessários para manter e executar as regras.
- **Dependência da classificação:** necessidade de que a categoria ou o tipo de solicitação esteja corretamente identificado antes do encaminhamento.

A CT10 não investiga a interpretação de mensagens em linguagem natural pelas regras determinísticas. Essa etapa pressupõe que a categoria já esteja disponível.

Por esse motivo, os critérios C01 a C09 não são aplicados à CT10.

## 6. Registro dos resultados

Os resultados devem ser registrados individualmente para cada combinação de caso de teste e versão de prompt.

No P1 Intermediário, foram consideradas:

- 9 mensagens fictícias;
- 3 versões de prompt;
- 27 execuções experimentais;
- 9 critérios de avaliação por resposta, observada a aplicabilidade de cada critério;
- 1 análise complementar de encaminhamento determinístico, correspondente à CT10.

Cada avaliação deve apresentar a classificação atribuída ao critério e, quando necessário, uma justificativa fundamentada no conteúdo efetivamente produzido pelo modelo.

A comparação entre as versões deve considerar:

1. os resultados individuais de cada caso;
2. os critérios em que houve diferenças entre as versões;
3. os comportamentos que permaneceram semelhantes;
4. as limitações observadas durante as execuções;
5. a possibilidade de identificar melhorias ou regressões específicas.

A comparação não deve se limitar à quantidade de avaliações positivas. É necessário considerar a relevância de cada critério e a natureza dos problemas encontrados.

## 7. Consistência metodológica

Para manter a coerência da avaliação, devem ser observadas as seguintes orientações:

- Os mesmos casos de teste devem ser utilizados na comparação entre V1, V2 e V3.
- Cada resposta deve ser avaliada com base na versão de prompt efetivamente utilizada.
- Não devem ser exigidos campos ou comportamentos que não estavam previstos na versão correspondente.
- As avaliações devem considerar o conteúdo da mensagem original e os resultados esperados definidos para cada caso.
- A classificação Não aplicável deve ser justificada pela ausência de aplicabilidade do critério.
- As justificativas devem ser compatíveis com a classificação atribuída.
- A avaliação de uma categoria principal deve ser separada da avaliação da capacidade de resolver a solicitação.
- A indicação de avaliação humana não deve ser confundida com a execução efetiva de um encaminhamento.
- A CT10 deve permanecer separada da avaliação das respostas produzidas pelos modelos de linguagem.

Também deve ser considerada a ocorrência de uma revisão tipográfica no prompt V3 durante a execução dos experimentos. Essa ocorrência representa uma limitação de consistência experimental, pois não foi possível assegurar que todas as execuções utilizaram exatamente a mesma redação.

## 8. Limitações da avaliação

Os critérios estabelecidos permitem organizar a análise qualitativa das respostas, mas não eliminam as limitações do experimento.

Entre as principais limitações estão:

- a utilização de apenas nove mensagens fictícias;
- a realização de uma execução por combinação de caso e versão de prompt;
- a ausência de repetições que permitam investigar a variabilidade das respostas;
- a avaliação restrita às condições da plataforma utilizada;
- a impossibilidade de generalizar os resultados para outros modelos, instituições ou contextos;
- a ocorrência de uma revisão tipográfica durante as execuções da V3;
- a ausência de dados reais de atendimento;
- a ausência de validação por profissionais responsáveis pelos processos institucionais.

Consequentemente, os resultados devem ser interpretados como evidências exploratórias sobre o comportamento observado nas condições do experimento.

Eles não permitem estabelecer uma medida geral de precisão, comprovar confiabilidade operacional ou afirmar que uma versão de prompt é universalmente superior às demais.

## 9. Síntese

Os critérios C01 a C09 foram utilizados para avaliar diferentes dimensões das respostas produzidas durante o P1 Intermediário.

A estrutura permite examinar a correção da classificação, a aderência ao conteúdo, a clareza, a completude, o reconhecimento de limitações e o respeito aos limites de atuação.

A distinção entre C07 e C08 é especialmente importante: o primeiro considera o reconhecimento de incertezas e limitações da interpretação, enquanto o segundo considera a indicação de necessidade de avaliação humana diante da solicitação apresentada.

A aplicação desses critérios fornece uma base organizada para comparar as três versões de prompt, identificar problemas e fundamentar a análise de viabilidade do uso de modelos de linguagem na classificação de mensagens.

As conclusões devem permanecer limitadas ao conjunto de casos e às condições experimentais efetivamente avaliadas.