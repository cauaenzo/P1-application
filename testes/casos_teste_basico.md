# Casos de teste — P1 Básico

## Objetivo
Avaliar inicialmente a capacidade de um LLM de classificar mensagens fictícias recebidas por uma instituição de ensino digital.

## Caso 01 — Solicitação de matrícula

**Entrada:**

"Olá! Gostaria de saber como faço para realizar minha matrícula no próximo semestre. Já tenho acesso à plataforma, mas não encontrei onde confirmar minha vaga."

**Resultado esperado:**
- Categoria principal: matrícula
- Outros assuntos: nenhum

## Caso 02 — Problema de pagamento

**Entrada:**

"Realizei o pagamento da mensalidade há três dias, mas ainda aparece como pendente no sistema. Gostaria de saber se preciso enviar o comprovante."

**Resultado esperado:**
- Categoria principal: pagamentos
- Outros assuntos: nenhum

## Caso 03 — Solicitação com múltiplos assuntos

**Entrada:**

"Estou tentando acessar o ambiente virtual, mas minha senha não funciona. Além disso, gostaria de saber quando será divulgado o calendário das próximas avaliações."

**Resultado esperado:**
- Categoria principal: acesso_ao_ambiente_virtual
- Outros assuntos: calendário_academico

## Observação
Os casos são fictícios e não contêm informações pessoais reais.

Os resultados efetivamente produzidos pelo modelo deverão ser registrados separadamente, sem alterações destinadas a fazer com que correspondam artificialmente aos resultados esperados.