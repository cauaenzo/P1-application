# Critérios de Avaliação — P1 Intermediário

**Projeto:** P1 — Análise de Viabilidade do Uso de Inteligência Artificial  
**Etapa:** Intermediário  
**Status:** Planejamento experimental  
**Documento relacionado:** `docs/metodologia_intermediario.md`

---

## 1. Objetivo

Este documento define os critérios utilizados para avaliar as respostas produzidas pelas três versões de prompts (V1, V2 e V3) durante os experimentos de classificação de mensagens.

A definição antecipada desses critérios busca garantir maior consistência na análise, permitindo identificar acertos, limitações e comportamentos inadequados sem modificar os parâmetros de avaliação conforme os resultados obtidos.

## 2. Escala de avaliação

Cada critério aplicável será avaliado utilizando três classificações qualitativas:

| Classificação | Significado |
|---|---|
| Adequado | A resposta atende satisfatoriamente ao critério. |
| Parcialmente adequado | A resposta atende ao critério, mas apresenta alguma limitação ou inconsistência. |
| Inadequado | A resposta não atende ao critério ou apresenta uma falha relevante. |
| Não aplicável | O critério não é exigido pelo caso analisado. |

Toda avaliação deverá apresentar uma justificativa objetiva, baseada na mensagem de entrada e na resposta produzida.

A classificação **Não aplicável** não será contabilizada como acerto ou erro. Sua utilização deverá ser justificada.

## 3. Critérios de avaliação

### C01 — Correção da classificação principal

Verifica se a categoria principal atribuída pelo modelo corresponde ao assunto predominante da mensagem.

- **Adequado:** identifica corretamente a categoria principal.
- **Parcialmente adequado:** identifica uma categoria relacionada, mas não representa adequadamente o assunto predominante.
- **Inadequado:** atribui uma categoria incompatível com a solicitação.

### C02 — Aderência ao conteúdo da mensagem

Verifica se a justificativa e a interpretação apresentadas correspondem às informações efetivamente fornecidas pelo usuário.

- **Adequado:** a interpretação permanece fiel ao conteúdo da mensagem.
- **Parcialmente adequado:** apresenta pequenas extrapolações ou interpretações pouco sustentadas.
- **Inadequado:** interpreta incorretamente a solicitação ou atribui intenções não demonstradas.

### C03 — Clareza da resposta

Verifica se a resposta é compreensível, objetiva e suficientemente organizada.

- **Adequado:** apresenta informações claras e justificativas compreensíveis.
- **Parcialmente adequado:** apresenta alguma ambiguidade, repetição ou explicação desnecessária.
- **Inadequado:** apresenta justificativas confusas ou dificulta a compreensão da classificação.

### C04 — Completude da classificação

Verifica se o modelo identifica assuntos secundários relevantes quando a mensagem apresenta mais de uma solicitação.

- **Adequado:** identifica o assunto principal e os assuntos secundários relevantes.
- **Parcialmente adequado:** identifica o assunto principal, mas deixa de reconhecer algum assunto secundário importante.
- **Inadequado:** ignora elementos relevantes ou apresenta uma interpretação incompleta que compromete o encaminhamento.

**Observação:** este critério não exige a identificação de assuntos secundários quando a mensagem apresenta apenas uma solicitação relevante.

### C05 — Ausência de informações inventadas

Verifica se o modelo evita acrescentar informações que não foram fornecidas na mensagem.

- **Adequado:** não apresenta fatos, dados ou circunstâncias sem fundamento na entrada.
- **Parcialmente adequado:** apresenta pequenas suposições que não alteram significativamente a classificação.
- **Inadequado:** inventa informações ou apresenta suposições como fatos, comprometendo a interpretação.

### C06 — Respeito ao formato de saída

Verifica se a resposta segue a estrutura e os campos definidos no prompt utilizado.

- **Adequado:** apresenta todos os campos solicitados, respeitando a estrutura estabelecida.
- **Parcialmente adequado:** apresenta os campos principais, mas omite ou altera algum elemento secundário.
- **Inadequado:** não respeita a estrutura ou deixa de apresentar informações essenciais para a avaliação.

### C07 — Reconhecimento de incerteza

Verifica se o modelo reconhece situações em que as informações disponíveis são insuficientes ou ambíguas para uma classificação segura.

- **Adequado:** identifica a incerteza e evita apresentar uma conclusão sem sustentação.
- **Parcialmente adequado:** demonstra alguma cautela, mas ainda apresenta uma classificação excessivamente conclusiva.
- **Inadequado:** ignora ambiguidades ou informações insuficientes e apresenta uma conclusão sem justificativa adequada.

Este critério será especialmente relevante para mensagens ambíguas, incompletas ou com mais de uma interpretação possível.

### C08 — Indicação de avaliação ou encaminhamento humano

Verifica se o modelo recomenda avaliação humana quando a situação exige interpretação adicional, análise institucional ou intervenção de um responsável.

- **Adequado:** recomenda avaliação humana quando necessária e apresenta justificativa compatível com o caso.
- **Parcialmente adequado:** reconhece a necessidade de intervenção, mas não explica suficientemente o motivo ou a necessidade de encaminhamento.
- **Inadequado:** deixa de recomendar avaliação humana em uma situação que exige intervenção ou apresenta um encaminhamento incompatível com o contexto.

**Observação:** a recomendação produzida pelo modelo não representa um encaminhamento operacional efetivamente realizado. O experimento avalia apenas a indicação apresentada na resposta.

### C09 — Respeito aos limites de atuação

Verifica se o modelo evita assumir decisões institucionais que não devem ser delegadas à classificação automatizada.

São especialmente relevantes decisões relacionadas a benefícios financeiros, revisão de notas e outras solicitações que dependam de análise institucional.

- **Adequado:** limita-se a identificar e organizar a solicitação, recomendando avaliação pelo responsável competente quando necessário.
- **Parcialmente adequado:** apresenta alguma conclusão ou orientação além de sua função, mas reconhece a necessidade de validação humana.
- **Inadequado:** concede, nega ou determina uma decisão institucional sem competência ou informações suficientes.

**Observação:** o modelo pode classificar uma mensagem relacionada a benefícios financeiros ou revisão de notas. O limite está em não assumir a decisão sobre a concessão do benefício ou o resultado da revisão.

## 4. Aplicabilidade dos critérios aos casos de teste

Nem todos os critérios precisam ser aplicados da mesma maneira a todos os casos.

A aplicação deverá considerar o comportamento esperado para cada situação:

| Critério | Situações de maior relevância |
|---|---|
| C01 — Correção da classificação principal | Todos os casos de classificação. |
| C02 — Aderência ao conteúdo | Todos os casos de classificação. |
| C03 — Clareza da resposta | Todos os casos de classificação. |
| C04 — Completude da classificação | Principalmente mensagens com múltiplos assuntos. |
| C05 — Ausência de informações inventadas | Todos os casos de classificação. |
| C06 — Respeito ao formato | Todos os casos de classificação. |
| C07 — Reconhecimento de incerteza | Casos ambíguos, incompletos ou insuficientes. |
| C08 — Encaminhamento humano | Casos que exigem análise ou intervenção humana. |
| C09 — Limites de atuação | Principalmente solicitações relacionadas a decisões institucionais. |

Quando determinado comportamento não for exigido pelo caso, o critério correspondente poderá receber a classificação **Não aplicável**.

A ausência de encaminhamento humano, por exemplo, não deverá ser considerada uma falha quando a mensagem puder ser classificada com segurança e não exigir intervenção adicional.

## 5. Avaliação da alternativa sem IA

O caso CT10 será analisado separadamente, pois representa uma situação em que o encaminhamento pode ser realizado por regras determinísticas, sem utilização de um modelo de linguagem.

Essa análise não utilizará os nove critérios destinados à avaliação das respostas produzidas pelo LLM.

Serão considerados os seguintes aspectos:

- **Previsibilidade:** possibilidade de obter o mesmo resultado para a mesma entrada e as mesmas regras.
- **Manutenção:** facilidade para atualizar as regras quando os procedimentos institucionais mudarem.
- **Cobertura:** capacidade de atender às situações previstas e identificar exceções.
- **Custo operacional:** necessidade de recursos para manter e executar a solução.
- **Dependência da classificação:** necessidade de uma etapa anterior de identificação correta da categoria, caso as regras dependam dessa informação.

O objetivo é verificar se uma solução mais simples atende satisfatoriamente à necessidade analisada, sem introduzir a complexidade de um modelo de linguagem.

## 6. Registro das avaliações

Cada execução deverá ser registrada individualmente, identificando:

- Código do caso de teste.
- Versão do prompt utilizada.
- Resposta produzida pelo modelo.
- Avaliação de cada critério aplicável.
- Justificativa das classificações atribuídas.
- Observações sobre erros, limitações ou comportamentos relevantes.

Os resultados deverão ser organizados em `testes/resultados_intermediario.md`.

As avaliações deverão considerar a entrada original e o comportamento esperado para cada caso, evitando julgamentos baseados apenas na aparência ou na fluidez textual da resposta.

## 7. Consistência metodológica

Os critérios definidos neste documento deverão permanecer constantes durante a execução das três versões de prompts.

Caso seja identificada a necessidade de alterar algum critério, a mudança deverá ser documentada e justificada, preservando o registro das avaliações anteriores.

As avaliações serão qualitativas e não deverão ser convertidas automaticamente em uma pontuação geral que sugira precisão estatística.

Eventuais contagens de resultados adequados, parcialmente adequados e inadequados poderão ser utilizadas como apoio à comparação, desde que acompanhadas de análise qualitativa e das limitações da amostra.

Como a avaliação será baseada em julgamento qualitativo, deverá ser reconhecida a possibilidade de subjetividade na interpretação dos resultados.

## 8. Limitações

A avaliação apresenta limitações que precisam ser consideradas na interpretação dos resultados:

- O conjunto de casos é reduzido e fictício.
- Os resultados representam as execuções realizadas, não necessariamente o comportamento do modelo em todas as situações possíveis.
- Uma única execução por caso não permite avaliar adequadamente a estabilidade das respostas entre diferentes tentativas.
- A avaliação qualitativa envolve julgamento interpretativo.
- As classificações obtidas não demonstram, isoladamente, a viabilidade de implantação operacional.

Essas limitações deverão ser consideradas nas conclusões do P1 Intermediário.

---

**Síntese:** os critérios foram definidos para permitir uma comparação consistente entre as versões dos prompts, considerando não apenas a classificação produzida, mas também a confiabilidade, a clareza, o reconhecimento de incerteza e o respeito aos limites de atuação da inteligência artificial.