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

**Experimento inicial:** a primeira versão do prompt foi executada em três casos válidos. Os três apresentaram classificações adequadas em relação aos resultados de referência registrados nos casos de teste.

Esse resultado é restrito à amostra experimental e não representa uma estimativa geral de precisão ou confiabilidade.

### P1 Intermediário — Experimentação e avaliação

- Desenvolvimento de diferentes versões de prompts.
- Alterações controladas nas instruções.
- Definição de critérios explícitos de avaliação.
- Ampliação do conjunto de casos de teste.
- Comparação dos resultados obtidos.
- Investigação de situações ambíguas, incompletas e fora do escopo.

### P1 Avançado — Riscos e recomendação final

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
│   └── prompt_v1.md
│
├── testes/
│   ├── casos_teste_basico.md
│   └── resultados_basico.md
│
└── evidencias/
    └── .gitkeep
```

Os documentos são organizados de maneira incremental para preservar a evolução da análise e permitir a consulta aos experimentos realizados.

## Experimentos

Os experimentos utilizam mensagens fictícias, elaboradas para representar solicitações comuns de uma instituição de ensino digital.

A primeira versão do prompt estabelece:

- Contexto institucional;
- Tarefa de classificação;
- Categorias disponíveis;
- Instruções para identificação de assuntos;
- Formato esperado de saída.

Os resultados são registrados integralmente, permitindo comparar as respostas obtidas com os resultados esperados.

### Resultado inicial — Prompt V1

| Caso | Assunto | Resultado |
|---|---|---|
| 01 | Matrícula | Adequado |
| 02 | Pagamentos | Adequado |
| 03 | Múltiplos assuntos | Adequado |

**Resultado observado:** 3 de 3 casos válidos apresentaram classificações adequadas.

O modelo específico utilizado nessa primeira execução não foi identificado, constituindo uma limitação de rastreabilidade experimental registrada na documentação.

## Critérios de avaliação

As próximas etapas considerarão critérios como:

- Correção da classificação;
- Identificação de assuntos secundários;
- Aderência às instruções;
- Clareza e completude da justificativa;
- Ausência de informações inventadas;
- Reconhecimento de incerteza;
- Adequação do encaminhamento;
- Necessidade de revisão humana.

A avaliação não será baseada apenas na aparência ou fluidez das respostas, mas na correspondência entre os resultados produzidos e os critérios definidos previamente.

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

As ferramentas e os modelos efetivamente utilizados serão documentados conforme a evolução dos experimentos.

## Evolução e versionamento

O projeto será registrado por meio de três marcos:

| Marco | Tag prevista | Situação |
|---|---|---|
| Básico | `p1-basico` | Em documentação |
| Intermediário | `p1-intermediario` | Pendente |
| Avançado | `p1-avancado` | Pendente |

Cada marco representa uma evolução da investigação, preservando os registros e resultados das etapas anteriores.

## Reprodutibilidade

Para consultar os experimentos, recomenda-se seguir esta ordem:

1. Consultar o documento `prompts/prompt_v1.md`.
2. Consultar os casos em `testes/casos_teste_basico.md`.
3. Verificar as respostas registradas em `testes/resultados_basico.md`.
4. Consultar as análises complementares disponíveis em `docs/`.

As versões dos prompts, os casos de teste e as configurações dos modelos deverão ser registrados para facilitar a reprodução dos experimentos.

## Considerações finais

A investigação parte do princípio de que a utilização de Inteligência Artificial deve ser justificada pela necessidade real da atividade e não apenas pela disponibilidade da tecnologia.

Modelos de linguagem podem oferecer vantagens em tarefas que exigem interpretação contextual, mas também apresentam limitações que precisam ser consideradas.

Em outras situações, soluções determinísticas podem oferecer maior previsibilidade e simplicidade. Já decisões com impacto relevante sobre estudantes exigem responsabilidade institucional e supervisão humana.

A conclusão do projeto será construída a partir das evidências experimentais e da análise dos riscos, buscando responder de maneira fundamentada à pergunta:

**Esse problema deveria realmente ser resolvido com Inteligência Artificial?**

---
