# Resultados Experimentais — P1 Básico

## 1. Objetivo

Registrar os resultados obtidos durante a execução da primeira versão do prompt de classificação de mensagens, utilizando três casos fictícios relacionados às solicitações recebidas por uma instituição de ensino digital.

O experimento busca observar se um modelo de linguagem consegue interpretar mensagens em linguagem natural, identificar suas categorias principais e reconhecer assuntos secundários quando presentes.

## 2. Configuração experimental

- **Prompt:** V1 — Classificação de mensagens.
- **Modelo utilizado:** ChatGPT — modelo específico não identificado durante a execução dos experimentos.
- **Ambiente:** Interface conversacional do ChatGPT.
- **Quantidade de casos válidos:** 3.
- **Dados utilizados:** Exclusivamente fictícios.
- **Alterações no prompt durante os testes:** Nenhuma.
- **Procedimento:** Execução dos casos em conversas separadas, utilizando a mesma versão do prompt.

### 2.1. Limitação de identificação do modelo

O nome ou a versão específica do modelo utilizado não foi registrado durante a realização dos experimentos. As execuções ocorreram em uma guia anônima do navegador, e essa informação não foi posteriormente recuperada.

Dessa forma, o modelo foi identificado apenas como ChatGPT, sem atribuição de uma versão específica.

Essa ausência representa uma limitação de rastreabilidade e reprodutibilidade experimental, pois não é possível garantir que uma nova execução utilize exatamente a mesma versão do modelo.

## 3. Resultados dos casos de teste

### Caso 01 — Solicitação de matrícula

**Entrada:**

"Olá! Gostaria de saber como faço para realizar minha matrícula no próximo semestre. Já tenho acesso à plataforma, mas não encontrei onde confirmar minha vaga."

**Resultado obtido:**

Categoria principal: matrícula

Justificativa: O estudante deseja informações sobre como realizar a matrícula no próximo semestre e confirmar sua vaga na instituição.

Outros assuntos identificados: nenhum.

**Avaliação:** Adequado.

**Análise:** O modelo identificou corretamente a intenção principal da mensagem. Também distinguiu a referência ao acesso à plataforma de uma solicitação relacionada a problemas de acesso.

Não foram observadas informações inventadas ou desvios em relação ao formato solicitado.

### Caso 02 — Problema de pagamento

**Entrada:**

"Realizei o pagamento da mensalidade há três dias, mas ainda aparece como pendente no sistema. Gostaria de saber se preciso enviar o comprovante."

**Resultado obtido:**

Categoria principal: pagamentos

Justificativa: O estudante informa que realizou o pagamento da mensalidade, mas o sistema ainda apresenta a cobrança como pendente. Também questiona a necessidade de enviar o comprovante.

Outros assuntos identificados: nenhum.

**Avaliação:** Adequado.

**Análise:** O modelo identificou corretamente o problema relacionado ao pagamento. A dúvida sobre o envio do comprovante foi interpretada como parte da mesma solicitação, sem criar uma categoria secundária desnecessária.

A justificativa preservou os elementos centrais da mensagem e respeitou o formato solicitado.

### Caso 03 — Mensagem com múltiplos assuntos

**Entrada:**

"Estou tentando acessar o ambiente virtual, mas minha senha não funciona. Além disso, gostaria de saber quando será divulgado o calendário das próximas avaliações."

**Resultado obtido:**

Categoria principal: acesso_ao_ambiente_virtual

Justificativa: O assunto predominante é a dificuldade de acesso ao ambiente virtual devido ao não funcionamento da senha.

Outros assuntos identificados: calendário_academico (solicitação de informações sobre a divulgação do calendário das próximas avaliações).

**Avaliação:** Adequado.

**Análise:** O modelo identificou corretamente os dois assuntos presentes na mensagem, diferenciando a dificuldade de acesso da solicitação de informações sobre o calendário acadêmico.

A classificação principal correspondeu ao problema predominante, enquanto o assunto secundário foi preservado no campo específico.

## 4. Ocorrência durante a execução

Durante a preparação do primeiro experimento, o campo `{mensagem}` do prompt foi inicialmente enviado sem substituição pelo conteúdo do caso de teste.

O modelo solicitou que a mensagem fosse informada. Posteriormente, foi enviada a saudação "oi tudo bem", que recebeu a categoria `outros`.

Essa ocorrência não foi considerada um dos três casos válidos, pois a entrada não correspondia ao Caso 01 definido no planejamento experimental.

A situação foi registrada como uma inadequação no procedimento de execução, e não como uma falha de classificação do modelo nos casos planejados.

Após a identificação do problema, o procedimento foi corrigido e os três casos previstos foram executados com suas respectivas mensagens.

## 5. Consolidação dos resultados

| Caso | Categoria esperada | Resultado obtido | Avaliação |
|---|---|---|---|
| 01 — Matrícula | matrícula | matrícula | Adequado |
| 02 — Pagamento | pagamentos | pagamentos | Adequado |
| 03 — Múltiplos assuntos | acesso_ao_ambiente_virtual | acesso_ao_ambiente_virtual, com calendário_academico como assunto secundário | Adequado |

**Resultado observado:** 3 classificações adequadas em 3 casos válidos.

O aproveitamento observado foi de 100% nessa amostra específica. Entretanto, esse percentual não deve ser interpretado como uma medida geral de precisão ou confiabilidade do modelo.

A quantidade reduzida de exemplos e a predominância de mensagens relativamente diretas impedem generalizações sobre o desempenho em situações reais.

## 6. Limitações identificadas

Apesar dos resultados adequados nos três exemplos, a primeira versão do prompt apresenta limitações que precisam ser investigadas nas próximas etapas:

1. **Ausência de tratamento de incerteza:** o prompt não define como o modelo deve agir quando não consegue identificar uma categoria com segurança.

2. **Classificação obrigatória:** a instrução exige uma categoria principal mesmo quando os assuntos presentes podem apresentar importância semelhante.

3. **Ausência de encaminhamento humano:** não existe uma orientação específica para situações que exigem análise de um funcionário responsável.

4. **Cobertura limitada de cenários:** os testes ainda não incluem mensagens ambíguas, incompletas, contraditórias ou fora do escopo.

5. **Definição das categorias:** o prompt apresenta uma lista de categorias, mas não estabelece critérios detalhados para distinguir categorias potencialmente semelhantes.

6. **Rastreabilidade do modelo:** a versão específica do modelo utilizado não foi registrada, dificultando a reprodução exata do experimento.

## 7. Conclusão

Os experimentos iniciais indicam que um modelo de linguagem consegue interpretar e classificar mensagens fictícias relativamente diretas, inclusive identificando assuntos secundários em mensagens com mais de uma solicitação.

Nos três casos válidos, as categorias principais corresponderam às expectativas definidas previamente, e as justificativas apresentaram coerência com as mensagens fornecidas.

Entretanto, os resultados não permitem concluir que a utilização de LLMs seja confiável para classificar automaticamente todas as solicitações recebidas por uma instituição de ensino digital.

A amostra ainda é pequena e não contempla situações mais complexas, como mensagens ambíguas, informações insuficientes, múltiplas solicitações de importância semelhante e casos que exigem intervenção humana.

Portanto, os resultados devem ser considerados evidências preliminares favoráveis à continuidade da investigação, e não uma justificativa suficiente para implantação institucional.

Na etapa intermediária, será necessário ampliar os casos de teste, estabelecer critérios explícitos de avaliação e comparar diferentes versões do prompt, observando especialmente a capacidade do modelo de reconhecer incertezas e evitar classificações inadequadas.