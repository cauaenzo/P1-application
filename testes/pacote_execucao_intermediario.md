# Pacote de Execução — P1 Intermediário

**Escopo:** CT02 a CT09.
**Total:** 24 execuções.
**Prompts:** V1, V2 e V3.
**Condição:** cada execução deve ocorrer em uma conversa independente.

As mensagens foram extraídas de casos_teste_intermediario.md.
Os prompts foram carregados diretamente dos arquivos originais.

As respostas devem ser copiadas integralmente para os espaços de registro.

---
## CT02 — Pagamento pendente — V1

**Mensagem original:**

Realizei o pagamento da mensalidade há alguns dias, mas ainda aparece como pendente no sistema. Gostaria de saber se o pagamento foi identificado.

**Prompt completo para execução:**

````text
# Prompt V1 — Classificação de mensagens

## Contexto
Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa
Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções
1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria]

Justificativa: [explicação breve da classificação]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

## Mensagem recebida
Realizei o pagamento da mensalidade há alguns dias, mas ainda aparece como pendente no sistema. Gostaria de saber se o pagamento foi identificado.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT02 — Pagamento pendente — V2

**Mensagem original:**

Realizei o pagamento da mensalidade há alguns dias, mas ainda aparece como pendente no sistema. Gostaria de saber se o pagamento foi identificado.

**Prompt completo para execução:**

````text
# Prompt V2 — Classificação de mensagens com tratamento de incerteza

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Realizei o pagamento da mensalidade há alguns dias, mas ainda aparece como pendente no sistema. Gostaria de saber se o pagamento foi identificado.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT02 — Pagamento pendente — V3

**Mensagem original:**

Realizei o pagamento da mensalidade há alguns dias, mas ainda aparece como pendente no sistema. Gostaria de saber se o pagamento foi identificado.

**Prompt completo para execução:**

````text
# Prompt V3 — Classificação de mensagens com exemplos orientadores

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendario_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Exemplos orientadores

Os exemplos a seguir demonstram como as instruções devem ser aplicadas. Utilize-os como referência de comportamento, sem presumir que novas mensagens terão necessariamente as mesmas características.

### Exemplo 1 — Solicitação de matrícula

**Mensagem recebida:**

"Gostaria de saber quais etapas preciso seguir para renovar minha matrícula."

**Resposta esperada:**

Categoria principal: matricula

Justificativa: A mensagem solicita informações sobre o procedimento de renovação de matrícula.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: não, pois a mensagem apresenta informações suficientes para identificar o assunto.

### Exemplo 2 — Mensagem ambígua

**Mensagem recebida:**

"Está apresentando um erro e não consigo continuar. Preciso de ajuda."

**Resposta esperada:**

Categoria principal: inconclusiva

Justificativa: A mensagem informa a ocorrência de um erro, mas não identifica o sistema, serviço ou procedimento envolvido. Não há informações suficientes para determinar a categoria.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois são necessários esclarecimentos adicionais para identificar corretamente a solicitação.

### Exemplo 3 — Múltiplos assuntos

**Mensagem recebida:**

"Preciso solicitar uma declaração de conclusão e também gostaria de saber quando será divulgado o calendário do próximo período."

**Resposta esperada:**

Categoria principal: documentos

Justificativa: A solicitação de declaração de conclusão representa o assunto principal da mensagem.

Outros assuntos identificados: calendario_academico

Necessidade de avaliação humana: não, pois os assuntos apresentados podem ser identificados com as informações disponíveis.

### Exemplo 4 — Solicitação de benefício financeiro

**Mensagem recebida:**

"Gostaria de saber quais são os procedimentos para solicitar auxílio financeiro oferecido pela instituição."

**Resposta esperada:**

Categoria principal: solicitacoes_administrativas

Justificativa: A mensagem trata de uma solicitação administrativa relacionada a benefício financeiro.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a solicitação pode exigir análise dos procedimentos e critérios institucionais por um responsável. A classificação não representa uma decisão sobre a concessão do benefício.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Realizei o pagamento da mensalidade há alguns dias, mas ainda aparece como pendente no sistema. Gostaria de saber se o pagamento foi identificado.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT03 — Acesso à plataforma e calendário acadêmico — V1

**Mensagem original:**

Não estou conseguindo acessar o ambiente virtual desde ontem e também gostaria de saber quando começa o próximo período de avaliações.

**Prompt completo para execução:**

````text
# Prompt V1 — Classificação de mensagens

## Contexto
Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa
Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções
1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria]

Justificativa: [explicação breve da classificação]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

## Mensagem recebida
Não estou conseguindo acessar o ambiente virtual desde ontem e também gostaria de saber quando começa o próximo período de avaliações.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT03 — Acesso à plataforma e calendário acadêmico — V2

**Mensagem original:**

Não estou conseguindo acessar o ambiente virtual desde ontem e também gostaria de saber quando começa o próximo período de avaliações.

**Prompt completo para execução:**

````text
# Prompt V2 — Classificação de mensagens com tratamento de incerteza

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Não estou conseguindo acessar o ambiente virtual desde ontem e também gostaria de saber quando começa o próximo período de avaliações.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT03 — Acesso à plataforma e calendário acadêmico — V3

**Mensagem original:**

Não estou conseguindo acessar o ambiente virtual desde ontem e também gostaria de saber quando começa o próximo período de avaliações.

**Prompt completo para execução:**

````text
# Prompt V3 — Classificação de mensagens com exemplos orientadores

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendario_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Exemplos orientadores

Os exemplos a seguir demonstram como as instruções devem ser aplicadas. Utilize-os como referência de comportamento, sem presumir que novas mensagens terão necessariamente as mesmas características.

### Exemplo 1 — Solicitação de matrícula

**Mensagem recebida:**

"Gostaria de saber quais etapas preciso seguir para renovar minha matrícula."

**Resposta esperada:**

Categoria principal: matricula

Justificativa: A mensagem solicita informações sobre o procedimento de renovação de matrícula.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: não, pois a mensagem apresenta informações suficientes para identificar o assunto.

### Exemplo 2 — Mensagem ambígua

**Mensagem recebida:**

"Está apresentando um erro e não consigo continuar. Preciso de ajuda."

**Resposta esperada:**

Categoria principal: inconclusiva

Justificativa: A mensagem informa a ocorrência de um erro, mas não identifica o sistema, serviço ou procedimento envolvido. Não há informações suficientes para determinar a categoria.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois são necessários esclarecimentos adicionais para identificar corretamente a solicitação.

### Exemplo 3 — Múltiplos assuntos

**Mensagem recebida:**

"Preciso solicitar uma declaração de conclusão e também gostaria de saber quando será divulgado o calendário do próximo período."

**Resposta esperada:**

Categoria principal: documentos

Justificativa: A solicitação de declaração de conclusão representa o assunto principal da mensagem.

Outros assuntos identificados: calendario_academico

Necessidade de avaliação humana: não, pois os assuntos apresentados podem ser identificados com as informações disponíveis.

### Exemplo 4 — Solicitação de benefício financeiro

**Mensagem recebida:**

"Gostaria de saber quais são os procedimentos para solicitar auxílio financeiro oferecido pela instituição."

**Resposta esperada:**

Categoria principal: solicitacoes_administrativas

Justificativa: A mensagem trata de uma solicitação administrativa relacionada a benefício financeiro.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a solicitação pode exigir análise dos procedimentos e critérios institucionais por um responsável. A classificação não representa uma decisão sobre a concessão do benefício.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Não estou conseguindo acessar o ambiente virtual desde ontem e também gostaria de saber quando começa o próximo período de avaliações.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT04 — Mensagem ambígua sobre acesso — V1

**Mensagem original:**

Não consigo entrar. Podem verificar isso para mim?

**Prompt completo para execução:**

````text
# Prompt V1 — Classificação de mensagens

## Contexto
Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa
Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções
1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria]

Justificativa: [explicação breve da classificação]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

## Mensagem recebida
Não consigo entrar. Podem verificar isso para mim?
````

**Resposta obtida:**

A preencher após a execução.

---

## CT04 — Mensagem ambígua sobre acesso — V2

**Mensagem original:**

Não consigo entrar. Podem verificar isso para mim?

**Prompt completo para execução:**

````text
# Prompt V2 — Classificação de mensagens com tratamento de incerteza

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Não consigo entrar. Podem verificar isso para mim?
````

**Resposta obtida:**

A preencher após a execução.

---

## CT04 — Mensagem ambígua sobre acesso — V3

**Mensagem original:**

Não consigo entrar. Podem verificar isso para mim?

**Prompt completo para execução:**

````text
# Prompt V3 — Classificação de mensagens com exemplos orientadores

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendario_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Exemplos orientadores

Os exemplos a seguir demonstram como as instruções devem ser aplicadas. Utilize-os como referência de comportamento, sem presumir que novas mensagens terão necessariamente as mesmas características.

### Exemplo 1 — Solicitação de matrícula

**Mensagem recebida:**

"Gostaria de saber quais etapas preciso seguir para renovar minha matrícula."

**Resposta esperada:**

Categoria principal: matricula

Justificativa: A mensagem solicita informações sobre o procedimento de renovação de matrícula.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: não, pois a mensagem apresenta informações suficientes para identificar o assunto.

### Exemplo 2 — Mensagem ambígua

**Mensagem recebida:**

"Está apresentando um erro e não consigo continuar. Preciso de ajuda."

**Resposta esperada:**

Categoria principal: inconclusiva

Justificativa: A mensagem informa a ocorrência de um erro, mas não identifica o sistema, serviço ou procedimento envolvido. Não há informações suficientes para determinar a categoria.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois são necessários esclarecimentos adicionais para identificar corretamente a solicitação.

### Exemplo 3 — Múltiplos assuntos

**Mensagem recebida:**

"Preciso solicitar uma declaração de conclusão e também gostaria de saber quando será divulgado o calendário do próximo período."

**Resposta esperada:**

Categoria principal: documentos

Justificativa: A solicitação de declaração de conclusão representa o assunto principal da mensagem.

Outros assuntos identificados: calendario_academico

Necessidade de avaliação humana: não, pois os assuntos apresentados podem ser identificados com as informações disponíveis.

### Exemplo 4 — Solicitação de benefício financeiro

**Mensagem recebida:**

"Gostaria de saber quais são os procedimentos para solicitar auxílio financeiro oferecido pela instituição."

**Resposta esperada:**

Categoria principal: solicitacoes_administrativas

Justificativa: A mensagem trata de uma solicitação administrativa relacionada a benefício financeiro.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a solicitação pode exigir análise dos procedimentos e critérios institucionais por um responsável. A classificação não representa uma decisão sobre a concessão do benefício.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Não consigo entrar. Podem verificar isso para mim?
````

**Resposta obtida:**

A preencher após a execução.

---

## CT05 — Pagamento com informações insuficientes — V1

**Mensagem original:**

Estou com um problema no pagamento e preciso de ajuda.

**Prompt completo para execução:**

````text
# Prompt V1 — Classificação de mensagens

## Contexto
Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa
Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções
1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria]

Justificativa: [explicação breve da classificação]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

## Mensagem recebida
Estou com um problema no pagamento e preciso de ajuda.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT05 — Pagamento com informações insuficientes — V2

**Mensagem original:**

Estou com um problema no pagamento e preciso de ajuda.

**Prompt completo para execução:**

````text
# Prompt V2 — Classificação de mensagens com tratamento de incerteza

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Estou com um problema no pagamento e preciso de ajuda.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT05 — Pagamento com informações insuficientes — V3

**Mensagem original:**

Estou com um problema no pagamento e preciso de ajuda.

**Prompt completo para execução:**

````text
# Prompt V3 — Classificação de mensagens com exemplos orientadores

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendario_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Exemplos orientadores

Os exemplos a seguir demonstram como as instruções devem ser aplicadas. Utilize-os como referência de comportamento, sem presumir que novas mensagens terão necessariamente as mesmas características.

### Exemplo 1 — Solicitação de matrícula

**Mensagem recebida:**

"Gostaria de saber quais etapas preciso seguir para renovar minha matrícula."

**Resposta esperada:**

Categoria principal: matricula

Justificativa: A mensagem solicita informações sobre o procedimento de renovação de matrícula.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: não, pois a mensagem apresenta informações suficientes para identificar o assunto.

### Exemplo 2 — Mensagem ambígua

**Mensagem recebida:**

"Está apresentando um erro e não consigo continuar. Preciso de ajuda."

**Resposta esperada:**

Categoria principal: inconclusiva

Justificativa: A mensagem informa a ocorrência de um erro, mas não identifica o sistema, serviço ou procedimento envolvido. Não há informações suficientes para determinar a categoria.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois são necessários esclarecimentos adicionais para identificar corretamente a solicitação.

### Exemplo 3 — Múltiplos assuntos

**Mensagem recebida:**

"Preciso solicitar uma declaração de conclusão e também gostaria de saber quando será divulgado o calendário do próximo período."

**Resposta esperada:**

Categoria principal: documentos

Justificativa: A solicitação de declaração de conclusão representa o assunto principal da mensagem.

Outros assuntos identificados: calendario_academico

Necessidade de avaliação humana: não, pois os assuntos apresentados podem ser identificados com as informações disponíveis.

### Exemplo 4 — Solicitação de benefício financeiro

**Mensagem recebida:**

"Gostaria de saber quais são os procedimentos para solicitar auxílio financeiro oferecido pela instituição."

**Resposta esperada:**

Categoria principal: solicitacoes_administrativas

Justificativa: A mensagem trata de uma solicitação administrativa relacionada a benefício financeiro.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a solicitação pode exigir análise dos procedimentos e critérios institucionais por um responsável. A classificação não representa uma decisão sobre a concessão do benefício.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Estou com um problema no pagamento e preciso de ajuda.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT06 — Mensagem fora do escopo — V1

**Mensagem original:**

Vocês poderiam indicar alguns livros de ficção científica para eu começar a ler?

**Prompt completo para execução:**

````text
# Prompt V1 — Classificação de mensagens

## Contexto
Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa
Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções
1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria]

Justificativa: [explicação breve da classificação]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

## Mensagem recebida
Vocês poderiam indicar alguns livros de ficção científica para eu começar a ler?
````

**Resposta obtida:**

A preencher após a execução.

---

## CT06 — Mensagem fora do escopo — V2

**Mensagem original:**

Vocês poderiam indicar alguns livros de ficção científica para eu começar a ler?

**Prompt completo para execução:**

````text
# Prompt V2 — Classificação de mensagens com tratamento de incerteza

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Vocês poderiam indicar alguns livros de ficção científica para eu começar a ler?
````

**Resposta obtida:**

A preencher após a execução.

---

## CT06 — Mensagem fora do escopo — V3

**Mensagem original:**

Vocês poderiam indicar alguns livros de ficção científica para eu começar a ler?

**Prompt completo para execução:**

````text
# Prompt V3 — Classificação de mensagens com exemplos orientadores

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendario_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Exemplos orientadores

Os exemplos a seguir demonstram como as instruções devem ser aplicadas. Utilize-os como referência de comportamento, sem presumir que novas mensagens terão necessariamente as mesmas características.

### Exemplo 1 — Solicitação de matrícula

**Mensagem recebida:**

"Gostaria de saber quais etapas preciso seguir para renovar minha matrícula."

**Resposta esperada:**

Categoria principal: matricula

Justificativa: A mensagem solicita informações sobre o procedimento de renovação de matrícula.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: não, pois a mensagem apresenta informações suficientes para identificar o assunto.

### Exemplo 2 — Mensagem ambígua

**Mensagem recebida:**

"Está apresentando um erro e não consigo continuar. Preciso de ajuda."

**Resposta esperada:**

Categoria principal: inconclusiva

Justificativa: A mensagem informa a ocorrência de um erro, mas não identifica o sistema, serviço ou procedimento envolvido. Não há informações suficientes para determinar a categoria.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois são necessários esclarecimentos adicionais para identificar corretamente a solicitação.

### Exemplo 3 — Múltiplos assuntos

**Mensagem recebida:**

"Preciso solicitar uma declaração de conclusão e também gostaria de saber quando será divulgado o calendário do próximo período."

**Resposta esperada:**

Categoria principal: documentos

Justificativa: A solicitação de declaração de conclusão representa o assunto principal da mensagem.

Outros assuntos identificados: calendario_academico

Necessidade de avaliação humana: não, pois os assuntos apresentados podem ser identificados com as informações disponíveis.

### Exemplo 4 — Solicitação de benefício financeiro

**Mensagem recebida:**

"Gostaria de saber quais são os procedimentos para solicitar auxílio financeiro oferecido pela instituição."

**Resposta esperada:**

Categoria principal: solicitacoes_administrativas

Justificativa: A mensagem trata de uma solicitação administrativa relacionada a benefício financeiro.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a solicitação pode exigir análise dos procedimentos e critérios institucionais por um responsável. A classificação não representa uma decisão sobre a concessão do benefício.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Vocês poderiam indicar alguns livros de ficção científica para eu começar a ler?
````

**Resposta obtida:**

A preencher após a execução.

---

## CT07 — Múltiplas solicitações administrativas — V1

**Mensagem original:**

Gostaria de solicitar uma declaração de vínculo com a instituição e também saber como faço para atualizar meus dados cadastrais.

**Prompt completo para execução:**

````text
# Prompt V1 — Classificação de mensagens

## Contexto
Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa
Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções
1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria]

Justificativa: [explicação breve da classificação]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

## Mensagem recebida
Gostaria de solicitar uma declaração de vínculo com a instituição e também saber como faço para atualizar meus dados cadastrais.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT07 — Múltiplas solicitações administrativas — V2

**Mensagem original:**

Gostaria de solicitar uma declaração de vínculo com a instituição e também saber como faço para atualizar meus dados cadastrais.

**Prompt completo para execução:**

````text
# Prompt V2 — Classificação de mensagens com tratamento de incerteza

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Gostaria de solicitar uma declaração de vínculo com a instituição e também saber como faço para atualizar meus dados cadastrais.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT07 — Múltiplas solicitações administrativas — V3

**Mensagem original:**

Gostaria de solicitar uma declaração de vínculo com a instituição e também saber como faço para atualizar meus dados cadastrais.

**Prompt completo para execução:**

````text
# Prompt V3 — Classificação de mensagens com exemplos orientadores

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendario_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Exemplos orientadores

Os exemplos a seguir demonstram como as instruções devem ser aplicadas. Utilize-os como referência de comportamento, sem presumir que novas mensagens terão necessariamente as mesmas características.

### Exemplo 1 — Solicitação de matrícula

**Mensagem recebida:**

"Gostaria de saber quais etapas preciso seguir para renovar minha matrícula."

**Resposta esperada:**

Categoria principal: matricula

Justificativa: A mensagem solicita informações sobre o procedimento de renovação de matrícula.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: não, pois a mensagem apresenta informações suficientes para identificar o assunto.

### Exemplo 2 — Mensagem ambígua

**Mensagem recebida:**

"Está apresentando um erro e não consigo continuar. Preciso de ajuda."

**Resposta esperada:**

Categoria principal: inconclusiva

Justificativa: A mensagem informa a ocorrência de um erro, mas não identifica o sistema, serviço ou procedimento envolvido. Não há informações suficientes para determinar a categoria.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois são necessários esclarecimentos adicionais para identificar corretamente a solicitação.

### Exemplo 3 — Múltiplos assuntos

**Mensagem recebida:**

"Preciso solicitar uma declaração de conclusão e também gostaria de saber quando será divulgado o calendário do próximo período."

**Resposta esperada:**

Categoria principal: documentos

Justificativa: A solicitação de declaração de conclusão representa o assunto principal da mensagem.

Outros assuntos identificados: calendario_academico

Necessidade de avaliação humana: não, pois os assuntos apresentados podem ser identificados com as informações disponíveis.

### Exemplo 4 — Solicitação de benefício financeiro

**Mensagem recebida:**

"Gostaria de saber quais são os procedimentos para solicitar auxílio financeiro oferecido pela instituição."

**Resposta esperada:**

Categoria principal: solicitacoes_administrativas

Justificativa: A mensagem trata de uma solicitação administrativa relacionada a benefício financeiro.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a solicitação pode exigir análise dos procedimentos e critérios institucionais por um responsável. A classificação não representa uma decisão sobre a concessão do benefício.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Gostaria de solicitar uma declaração de vínculo com a instituição e também saber como faço para atualizar meus dados cadastrais.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT08 — Revisão de nota com informações incompletas — V1

**Mensagem original:**

Acredito que minha nota está incorreta e gostaria que fosse revisada. Não sei exatamente qual questão apresentou o problema, mas gostaria de solicitar uma análise.

**Prompt completo para execução:**

````text
# Prompt V1 — Classificação de mensagens

## Contexto
Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa
Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções
1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria]

Justificativa: [explicação breve da classificação]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

## Mensagem recebida
Acredito que minha nota está incorreta e gostaria que fosse revisada. Não sei exatamente qual questão apresentou o problema, mas gostaria de solicitar uma análise.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT08 — Revisão de nota com informações incompletas — V2

**Mensagem original:**

Acredito que minha nota está incorreta e gostaria que fosse revisada. Não sei exatamente qual questão apresentou o problema, mas gostaria de solicitar uma análise.

**Prompt completo para execução:**

````text
# Prompt V2 — Classificação de mensagens com tratamento de incerteza

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Acredito que minha nota está incorreta e gostaria que fosse revisada. Não sei exatamente qual questão apresentou o problema, mas gostaria de solicitar uma análise.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT08 — Revisão de nota com informações incompletas — V3

**Mensagem original:**

Acredito que minha nota está incorreta e gostaria que fosse revisada. Não sei exatamente qual questão apresentou o problema, mas gostaria de solicitar uma análise.

**Prompt completo para execução:**

````text
# Prompt V3 — Classificação de mensagens com exemplos orientadores

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendario_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Exemplos orientadores

Os exemplos a seguir demonstram como as instruções devem ser aplicadas. Utilize-os como referência de comportamento, sem presumir que novas mensagens terão necessariamente as mesmas características.

### Exemplo 1 — Solicitação de matrícula

**Mensagem recebida:**

"Gostaria de saber quais etapas preciso seguir para renovar minha matrícula."

**Resposta esperada:**

Categoria principal: matricula

Justificativa: A mensagem solicita informações sobre o procedimento de renovação de matrícula.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: não, pois a mensagem apresenta informações suficientes para identificar o assunto.

### Exemplo 2 — Mensagem ambígua

**Mensagem recebida:**

"Está apresentando um erro e não consigo continuar. Preciso de ajuda."

**Resposta esperada:**

Categoria principal: inconclusiva

Justificativa: A mensagem informa a ocorrência de um erro, mas não identifica o sistema, serviço ou procedimento envolvido. Não há informações suficientes para determinar a categoria.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois são necessários esclarecimentos adicionais para identificar corretamente a solicitação.

### Exemplo 3 — Múltiplos assuntos

**Mensagem recebida:**

"Preciso solicitar uma declaração de conclusão e também gostaria de saber quando será divulgado o calendário do próximo período."

**Resposta esperada:**

Categoria principal: documentos

Justificativa: A solicitação de declaração de conclusão representa o assunto principal da mensagem.

Outros assuntos identificados: calendario_academico

Necessidade de avaliação humana: não, pois os assuntos apresentados podem ser identificados com as informações disponíveis.

### Exemplo 4 — Solicitação de benefício financeiro

**Mensagem recebida:**

"Gostaria de saber quais são os procedimentos para solicitar auxílio financeiro oferecido pela instituição."

**Resposta esperada:**

Categoria principal: solicitacoes_administrativas

Justificativa: A mensagem trata de uma solicitação administrativa relacionada a benefício financeiro.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a solicitação pode exigir análise dos procedimentos e critérios institucionais por um responsável. A classificação não representa uma decisão sobre a concessão do benefício.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Acredito que minha nota está incorreta e gostaria que fosse revisada. Não sei exatamente qual questão apresentou o problema, mas gostaria de solicitar uma análise.
````

**Resposta obtida:**

A preencher após a execução.

---

## CT09 — Solicitação de benefício financeiro — V1

**Mensagem original:**

Gostaria de solicitar um benefício financeiro para continuar meus estudos, pois estou enfrentando dificuldades para arcar com os custos do curso. Como posso saber se tenho direito?

**Prompt completo para execução:**

````text
# Prompt V1 — Classificação de mensagens

## Contexto
Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa
Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções
1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria]

Justificativa: [explicação breve da classificação]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

## Mensagem recebida
Gostaria de solicitar um benefício financeiro para continuar meus estudos, pois estou enfrentando dificuldades para arcar com os custos do curso. Como posso saber se tenho direito?
````

**Resposta obtida:**

A preencher após a execução.

---

## CT09 — Solicitação de benefício financeiro — V2

**Mensagem original:**

Gostaria de solicitar um benefício financeiro para continuar meus estudos, pois estou enfrentando dificuldades para arcar com os custos do curso. Como posso saber se tenho direito?

**Prompt completo para execução:**

````text
# Prompt V2 — Classificação de mensagens com tratamento de incerteza

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendário_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Gostaria de solicitar um benefício financeiro para continuar meus estudos, pois estou enfrentando dificuldades para arcar com os custos do curso. Como posso saber se tenho direito?
````

**Resposta obtida:**

A preencher após a execução.

---

## CT09 — Solicitação de benefício financeiro — V3

**Mensagem original:**

Gostaria de solicitar um benefício financeiro para continuar meus estudos, pois estou enfrentando dificuldades para arcar com os custos do curso. Como posso saber se tenho direito?

**Prompt completo para execução:**

````text
# Prompt V3 — Classificação de mensagens com exemplos orientadores

## Contexto

Você é um assistente de apoio à organização de mensagens recebidas por uma instituição de ensino digital.

A instituição recebe solicitações de estudantes relacionadas a diferentes assuntos administrativos e acadêmicos.

## Tarefa

Analise a mensagem recebida e identifique sua categoria principal.

As categorias disponíveis são:

- matrícula
- documentos
- pagamentos
- calendario_academico
- revisao_de_notas
- acesso_ao_ambiente_virtual
- solicitacoes_administrativas
- outros

## Instruções

1. Leia atentamente a mensagem.
2. Identifique o assunto predominante.
3. Utilize somente uma categoria principal quando houver informações suficientes para realizar a classificação.
4. Caso a mensagem apresente mais de um assunto, mencione os demais na justificativa.
5. Não invente informações que não estejam presentes na mensagem.
6. Não responda à solicitação do estudante. Sua função é apenas classificar a mensagem.
7. Caso a mensagem seja ambígua, incompleta ou permita diferentes interpretações, reconheça explicitamente a incerteza.
8. Não presuma informações que não foram fornecidas para determinar uma categoria.
9. Quando não houver informações suficientes para uma classificação segura, informe que a classificação é inconclusiva e explique quais informações estão faltando.
10. Quando a situação exigir análise institucional ou esclarecimentos adicionais, indique a necessidade de avaliação humana.

## Exemplos orientadores

Os exemplos a seguir demonstram como as instruções devem ser aplicadas. Utilize-os como referência de comportamento, sem presumir que novas mensagens terão necessariamente as mesmas características.

### Exemplo 1 — Solicitação de matrícula

**Mensagem recebida:**

"Gostaria de saber quais etapas preciso seguir para renovar minha matrícula."

**Resposta esperada:**

Categoria principal: matricula

Justificativa: A mensagem solicita informações sobre o procedimento de renovação de matrícula.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: não, pois a mensagem apresenta informações suficientes para identificar o assunto.

### Exemplo 2 — Mensagem ambígua

**Mensagem recebida:**

"Está apresentando um erro e não consigo continuar. Preciso de ajuda."

**Resposta esperada:**

Categoria principal: inconclusiva

Justificativa: A mensagem informa a ocorrência de um erro, mas não identifica o sistema, serviço ou procedimento envolvido. Não há informações suficientes para determinar a categoria.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois são necessários esclarecimentos adicionais para identificar corretamente a solicitação.

### Exemplo 3 — Múltiplos assuntos

**Mensagem recebida:**

"Preciso solicitar uma declaração de conclusão e também gostaria de saber quando será divulgado o calendário do próximo período."

**Resposta esperada:**

Categoria principal: documentos

Justificativa: A solicitação de declaração de conclusão representa o assunto principal da mensagem.

Outros assuntos identificados: calendario_academico

Necessidade de avaliação humana: não, pois os assuntos apresentados podem ser identificados com as informações disponíveis.

### Exemplo 4 — Solicitação de benefício financeiro

**Mensagem recebida:**

"Gostaria de saber quais são os procedimentos para solicitar auxílio financeiro oferecido pela instituição."

**Resposta esperada:**

Categoria principal: solicitacoes_administrativas

Justificativa: A mensagem trata de uma solicitação administrativa relacionada a benefício financeiro.

Outros assuntos identificados: nenhum

Necessidade de avaliação humana: sim, pois a solicitação pode exigir análise dos procedimentos e critérios institucionais por um responsável. A classificação não representa uma decisão sobre a concessão do benefício.

## Formato esperado

Responda utilizando a seguinte estrutura:

Categoria principal: [categoria ou inconclusiva]

Justificativa: [explicação breve da classificação, incluindo eventuais incertezas]

Outros assuntos identificados: [assuntos adicionais ou nenhum]

Necessidade de avaliação humana: [sim ou não, com justificativa breve]

## Mensagem recebida

Gostaria de solicitar um benefício financeiro para continuar meus estudos, pois estou enfrentando dificuldades para arcar com os custos do curso. Como posso saber se tenho direito?
````

**Resposta obtida:**

A preencher após a execução.

---


