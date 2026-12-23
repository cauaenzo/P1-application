# P1 — Análise de Viabilidade da Inteligência Artificial no Atendimento Educacional

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Projeto](https://img.shields.io/badge/projeto-independente-blue)
![Área](https://img.shields.io/badge/área-Inteligência%20Artificial-purple)

## Sobre o projeto

Este repositório contém o desenvolvimento do projeto P1, cujo objetivo é investigar a viabilidade da utilização de Inteligência Artificial em processos de atendimento de uma instituição de ensino digital.

O cenário considerado envolve uma instituição que recebe milhares de mensagens mensalmente, relacionadas a questões acadêmicas, administrativas e financeiras, como matrículas, documentos, pagamentos, calendário acadêmico, revisão de notas e problemas de acesso ao ambiente virtual.

Diante desse volume de solicitações, a instituição considera utilizar Inteligência Artificial para apoiar atividades como classificação de mensagens, priorização, encaminhamento aos setores responsáveis e elaboração de respostas.

Entretanto, a utilização de modelos de linguagem não é necessariamente a melhor alternativa para todas essas atividades.

O projeto investiga essa questão por meio de análise funcional, experimentação com modelos de linguagem, comparação com soluções convencionais e avaliação de riscos.

**Pergunta central: esse problema deveria realmente ser resolvido com Inteligência Artificial?**

## Objetivos

### Objetivo geral

Avaliar criticamente a viabilidade da utilização de Inteligência Artificial em diferentes etapas do atendimento de uma instituição de ensino digital, considerando seus benefícios, limitações, riscos e alternativas não baseadas em IA.

### Objetivos específicos

- Decompor o processo institucional de atendimento em funcionalidades menores.
- Identificar atividades potencialmente adequadas à utilização de modelos de linguagem.
- Comparar modelos de linguagem com soluções determinísticas e convencionais.
- Elaborar e iterar prompts estruturados.
- Avaliar os resultados por meio de critérios explícitos e casos de teste.
- Investigar limitações relacionadas a imprecisão, inconsistência e alucinações.
- Identificar riscos éticos, operacionais e relacionados à proteção de dados pessoais.
- Estabelecer recomendações fundamentadas sobre quando utilizar ou não Inteligência Artificial.

## Funcionalidades analisadas

O projeto seleciona três funcionalidades com características distintas.

| Funcionalidade | Abordagem investigada | Justificativa |
|---|---|---|
| Classificação de mensagens | Modelos de linguagem (LLMs) | Envolve interpretação de linguagem natural e identificação de intenções |
| Encaminhamento ao setor responsável | Regras determinísticas | Pode ser resolvido por correspondências entre categorias e setores |
| Concessão de benefícios financeiros | Avaliação humana | Envolve decisões com impacto financeiro e aplicação de critérios institucionais |

A classificação de mensagens constitui o principal objeto de experimentação com modelos de linguagem.

As demais funcionalidades permitem comparar a utilização de IA com alternativas convencionais e discutir os limites da automação.

## Metodologia

O desenvolvimento está organizado em três marcos incrementais.

### P1 Básico — Análise inicial e prototipação

- Decomposição do problema institucional.
- Seleção e análise de três funcionalidades.
- Identificação de alternativas não baseadas em IA.
- Elaboração de um primeiro prompt estruturado.
- Execução de três casos fictícios.
- Registro e análise dos resultados iniciais.

**Resultado experimental:** os três casos executados apresentaram classificações consideradas adequadas em relação aos resultados de referência registrados nos casos de teste.

Esse resultado é restrito à amostra experimental e não representa uma estimativa geral de precisão ou confiabilidade.

O modelo específico utilizado nessa etapa não foi identificado, constituindo uma limitação de rastreabilidade experimental.

### P1 Intermediário — Experimentação e avaliação

A etapa intermediária aprofundou a investigação da classificação de mensagens por meio da comparação entre diferentes versões de prompts.

Foram desenvolvidas três versões:

- **V1:** versão inicial do prompt, utilizada como referência de comparação.
- **V2:** versão com instruções explícitas para tratamento de incerteza e indicação de necessidade de avaliação humana.
- **V3:** versão que incorporou exemplos orientadores às instruções da V2.

O planejamento experimental contemplou:

- Ampliação do conjunto para nove casos fictícios.
- Execução dos nove casos em cada uma das três versões.
- Total de 27 execuções experimentais.
- Definição de nove critérios explícitos de avaliação.
- Registro integral das respostas produzidas.
- Comparação qualitativa entre as versões.
- Investigação de mensagens com múltiplos assuntos, informações insuficientes e solicitações fora do escopo.
- Análise de uma alternativa determinística para o encaminhamento de solicitações, sem utilização de LLM.

**Resultado experimental:** as 27 execuções de classificação e a análise complementar da alternativa determinística foram registradas em documentação própria.

Os resultados são apresentados em `testes/resultados_intermediario.md`, acompanhados dos casos de teste, critérios de avaliação e registros de execução.

A investigação possui caráter exploratório. A utilização de uma única execução por combinação de caso e versão não permite avaliar a variabilidade das respostas em execuções repetidas.

### P1 Avançado — Riscos e recomendação final

A etapa avançada está prevista para aprofundar a avaliação da viabilidade de utilização de IA no cenário investigado.

As atividades previstas incluem:

- Avaliação de riscos éticos e operacionais.
- Análise de aspectos relacionados à LGPD.
- Definição de medidas de mitigação.
- Avaliação da necessidade de supervisão humana.
- Recomendação sobre cada funcionalidade.
- Análise da viabilidade de um eventual piloto de baixo risco.

## Estrutura do repositório

```text
P1-application/
│
├── README.md
├── MEMORANDO_TECNICO.md
│
├── docs/
│   ├── analise_inicial.md
│   ├── funcionalidades.md
│   └── riscos.md
│
├── prompts/
│   ├── prompt_v1.md
│   ├── prompt_v2.md
│   └── prompt_v3.md
│
├── testes/
│   ├── criterios_avaliacao.md
│   ├── casos_teste_basico.md
│   ├── resultados_basico.md
│   ├── casos_teste_intermediario.md
│   ├── resultados_intermediario.md
│   └── pacote_execucao_intermediario.md
│
└── evidencias/
    └── .gitkeep
```

Os documentos são organizados de maneira incremental para preservar a evolução da análise e permitir a consulta aos experimentos realizados.

## Experimentos

Os experimentos utilizam mensagens fictícias, elaboradas para representar solicitações comuns de uma instituição de ensino digital.

A investigação experimental concentra-se na classificação de mensagens, utilizando diferentes versões de prompts e critérios previamente definidos.

### P1 Básico — Resultado inicial

A primeira versão do prompt foi executada em três casos válidos.

| Caso | Assunto | Resultado |
|---|---|---|
| 01 | Matrícula | Adequado |
| 02 | Pagamentos | Adequado |
| 03 | Múltiplos assuntos | Adequado |

**Resultado observado:** 3 de 3 casos válidos apresentaram classificações adequadas.

Esse resultado não deve ser interpretado como uma estimativa de precisão para situações reais.

### P1 Intermediário — Comparação entre prompts

O experimento intermediário ampliou a investigação para nove casos de teste, executados nas três versões do prompt.

| Elemento | Registro |
|---|---|
| Funcionalidade investigada | Classificação de mensagens |
| Casos de teste | 9 |
| Versões de prompt | V1, V2 e V3 |
| Execuções de classificação | 27 |
| Análise complementar | 1 alternativa determinística |
| Modelo identificado | GPT-4 |
| Plataforma | ChatGPT |
| Tipo de dados | Mensagens fictícias |

A avaliação considerou nove critérios:

- C01 — Correção da classificação principal.
- C02 — Aderência ao conteúdo da mensagem.
- C03 — Clareza da resposta.
- C04 — Completude da classificação.
- C05 — Ausência de informações inventadas.
- C06 — Respeito ao formato de saída.
- C07 — Reconhecimento de incerteza.
- C08 — Indicação adequada de avaliação humana.
- C09 — Respeito aos limites de atuação.

As avaliações foram registradas individualmente para cada combinação de caso e versão, utilizando as categorias adequado, parcialmente adequado, inadequado e não aplicável.

**Limitação experimental:** a quantidade de execuções não permite estabelecer, isoladamente, a confiabilidade do modelo em um ambiente real. Além disso, uma execução por combinação não permite medir a estabilidade das respostas.

Os registros completos estão disponíveis em:

- `testes/criterios_avaliacao.md`
- `testes/casos_teste_intermediario.md`
- `testes/resultados_intermediario.md`
- `testes/pacote_execucao_intermediario.md`

## Critérios de avaliação

A avaliação dos experimentos considera critérios previamente definidos, buscando evitar julgamentos baseados apenas na aparência ou fluidez das respostas.

No experimento intermediário, foram utilizados nove critérios, contemplando:

- Correção da classificação;
- Aderência ao conteúdo;
- Clareza;
- Completude;
- Ausência de informações inventadas;
- Respeito ao formato solicitado;
- Reconhecimento de incerteza;
- Indicação de avaliação humana;
- Respeito aos limites de atuação.

A categoria não aplicável é utilizada quando determinado critério não pode ser avaliado adequadamente em um caso específico.

A avaliação não constitui uma medição estatística de desempenho, mas uma análise qualitativa fundamentada nos casos de teste e nas condições experimentais documentadas.

## Ética e proteção de dados

O projeto considera os riscos associados à utilização de IA em um contexto educacional, especialmente:

- Exposição de dados pessoais;
- Tratamento inadequado de informações;
- Alucinações e respostas incorretas;
- Vieses e inconsistências;
- Falta de transparência;
- Dependência excessiva da automação;
- Decisões com impacto acadêmico ou financeiro.

Os experimentos são realizados com dados fictícios, sem utilização de informações reais de estudantes.

A análise considera a Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018), além da necessidade de supervisão humana e de medidas de segurança adequadas.

## Limites do projeto

Este trabalho possui caráter analítico e experimental.

Não contempla:

- Desenvolvimento de uma plataforma de atendimento;
- Integração com sistemas institucionais;
- Implantação de modelos em produção;
- Automatização real do atendimento;
- Envio de respostas a estudantes;
- Treinamento de modelos próprios;
- Delegação de decisões acadêmicas ou financeiras a modelos de linguagem.

O objetivo é produzir uma análise fundamentada sobre a viabilidade da tecnologia, não desenvolver um produto operacional.

## Tecnologias e ferramentas

As ferramentas utilizadas durante a investigação incluem:

- **ChatGPT:** experimentação com modelos de linguagem e avaliação de prompts.
- **Git:** controle de versão e registro da evolução do projeto.
- **GitHub:** armazenamento e documentação dos artefatos.
- **Markdown:** elaboração dos documentos técnicos e registros experimentais.

Os experimentos intermediários utilizaram o modelo identificado como GPT-4 na plataforma ChatGPT. A identificação registrada corresponde à informação disponível durante a execução, não permitindo inferir configurações internas ou variantes não exibidas.

## Evolução e versionamento

O projeto está organizado em três marcos incrementais.

| Marco | Tag prevista | Situação |
|---|---|---|
| Básico | `p1-basico` | Experimentos realizados e documentação elaborada |
| Intermediário | `p1-intermediario` | Experimentos realizados e documentação em finalização |
| Avançado | `p1-avancado` | Planejamento das análises futuras |

Cada marco representa uma evolução da investigação, preservando os registros e resultados das etapas anteriores.

## Reprodutibilidade

Para consultar os experimentos, recomenda-se seguir esta ordem.

### P1 Básico

1. Consultar `prompts/prompt_v1.md`.
2. Consultar `testes/casos_teste_basico.md`.
3. Verificar as respostas registradas em `testes/resultados_basico.md`.
4. Consultar as análises complementares disponíveis em `docs/`.

### P1 Intermediário

1. Consultar as versões `prompts/prompt_v1.md`, `prompts/prompt_v2.md` e `prompts/prompt_v3.md`.
2. Consultar os critérios em `testes/criterios_avaliacao.md`.
3. Consultar os casos em `testes/casos_teste_intermediario.md`.
4. Verificar o pacote de execução em `testes/pacote_execucao_intermediario.md`.
5. Consultar as respostas e avaliações em `testes/resultados_intermediario.md`.

As versões dos prompts, os casos de teste e as configurações identificáveis dos modelos são documentados para facilitar a consulta e a reprodução dos experimentos.

## Considerações finais

A investigação parte do princípio de que a utilização de Inteligência Artificial deve ser justificada pela necessidade real da atividade e não apenas pela disponibilidade da tecnologia.

Modelos de linguagem podem oferecer vantagens em tarefas que exigem interpretação contextual, mas também apresentam limitações que precisam ser consideradas.

Em outras situações, soluções determinísticas podem oferecer maior previsibilidade e simplicidade. Já decisões com impacto relevante sobre estudantes exigem responsabilidade institucional e supervisão humana.

A conclusão do projeto será construída a partir das evidências experimentais e da análise dos riscos, buscando responder de maneira fundamentada à pergunta:

**Esse problema deveria realmente ser resolvido com Inteligência Artificial?**