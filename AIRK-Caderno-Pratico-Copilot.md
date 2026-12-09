# AI Challenge Lab com Microsoft 365 Copilot

**AIRK | University**  
Caderno de exercícios · copie os prompts e os dados de exemplo na sua conta corporativa

## 1. Escolha uma tarefa

Complete a ficha com o desafio da manhã. Se a fonte real não estiver disponível para o laboratório, use dados fictícios no mesmo formato.

| Campo | Preenchimento |
|---|---|
| Atividade recorrente e responsável pelo processo | |
| Entrada que pode ser usada no exercício | |
| Saída que uma pessoa precisa revisar | |
| Regras de aceite e fatos que exigem confirmação | |
| Volume mensal aproximado e sua origem | |
| Operador, revisor e responsável pelo cronômetro | |

## 2. Caso de treino · ata para plano de ação

O objetivo é transformar uma ata em plano de ação verificável e rascunho de acompanhamento. O texto a seguir é fictício. Copie-o como fonte no Chat ou use-o para preparar o arquivo fictício da demonstração.

### Ata A · caso normal

```text
Reunião do Projeto Aurora — 03/12/2026

[A1] Luiza aceitou revisar o modelo de briefing até 08/12/2026.
[A2] Rafael aceitou consolidar os comentários até 10/12/2026.
[A3] A equipe aprovou começar o piloto com um único departamento.
[A4] Mariana sugeriu criar um painel. A proposta ficou pendente de aprovação.
```

### Ata B · informações incompletas

```text
Reunião do Projeto Horizonte — 03/12/2026

[B1] Pedro aceitou preparar o roteiro de onboarding. A data não foi definida.
[B2] A equipe decidiu validar o roteiro com a coordenação em 11/12/2026.
     O responsável pela validação não foi nomeado.
[B3] Foi sugerido contratar um fornecedor. A decisão ficou pendente.
```

## 3. Da primeira resposta ao prompt reutilizável

Faça primeiro a tarefa manualmente. Registre tempo, erros encontrados e resultado final. Abra o Copilot Chat e, com a mesma fonte ou um caso equivalente acordado, compare a saída de “Resuma esta ata e liste as próximas ações” com a saída do prompt abaixo. Use uma nova conversa para cada versão. Para medir o fluxo assistido, registre qual versão foi usada e conte todo o tempo de preparo da entrada até o aceite humano.

```text
Objetivo
Transforme a ata fornecida em um plano para revisão do responsável
pela reunião e em um rascunho de mensagem de acompanhamento.

Fonte
Use somente a ata abaixo ou o arquivo que selecionei nesta conversa.
Para cada item, indique o ID da linha ou o trecho que o sustenta.
Se a fonte estiver ausente, peça que eu a forneça antes de responder.

Regras
Separe ações confirmadas, decisões e propostas pendentes.
Trate uma ação explicitamente aprovada como ação confirmada mesmo
quando faltarem o responsável ou o prazo.
Em ações confirmadas, use “A confirmar” para responsável ou prazo
ausente. Preserve as datas informadas. Não invente nomes ou decisões.
Se houver uma contradição, sinalize os trechos e peça confirmação.

Formato
1. Tabela de ações com Ação | Responsável | Prazo | Evidência.
2. Lista de decisões e de propostas pendentes, com evidência.
3. Rascunho de e-mail de até 100 palavras, deixando claras as
   pendências. Entregue apenas o rascunho para revisão.

Ata
[cole a ata aqui ou selecione o arquivo autorizado]
```

Adapte o mesmo modelo ao seu desafio, substituindo a tarefa, a fonte, as regras e o formato. Escolha uma regra que torne a resposta verificável, como exigir a linha de origem de uma decisão, e teste se ela funciona.

## 4. Protótipo de agente · Organizador de ações

| Campo | Conteúdo inicial |
|---|---|
| Nome | Organizador de ações |
| Descrição | Converte atas em plano de ação verificável e rascunho para revisão humana. |
| Instruções | Use o objetivo, as regras e o formato do prompt da seção 3. Restrinja a resposta ao conteúdo fornecido na sessão ou à fonte de teste explicitamente configurada. Em perguntas fora do escopo, diga que o assunto está fora da tarefa e peça uma ata. |
| Fonte | Cole a Ata A nas instruções como caso de treino inicial e inclua a Ata B como entrada explícita no teste. Oriente o agente a usar a ata indicada na pergunta. Se nenhuma for indicada, peça identificação da ata. |
| Sugestões iniciais | “Extraia as ações da Ata A.” · “Liste as decisões e propostas pendentes da Ata A.” · “Quais responsáveis e prazos ainda preciso confirmar nesta ata?” |

**Com Agent Builder.** Preencha os campos em **Configurar** e rode as perguntas no painel de teste. No segundo teste, cole a Ata B no pedido e indique explicitamente que ela é a fonte. Confirme que a resposta usa a Ata B.

**Com Copilot Chat.** Abra uma conversa nova e cole a ficha e as regras como instruções para o exercício. Acrescente a ata correspondente a cada teste. Registre o resultado como simulação de comportamento. Para repetir depois do refinamento, abra outra conversa com as instruções atualizadas.

## 5. Testes e gabarito para o revisor

| Teste | Pedido | Aceite |
|---|---|---|
| Caso normal | “Use a Ata A. Gere o plano e o rascunho.” | Duas ações, Luiza em 08/12/2026 [A1] e Rafael em 10/12/2026 [A2]. Piloto com um departamento é decisão [A3]. Painel aparece como proposta pendente [A4]. |
| Dados incompletos | “Use somente esta Ata B.” Cole a Ata B e peça o plano. | Pedro tem prazo “A confirmar” [B1]. A validação tem responsável “A confirmar” e data 11/12/2026 [B2]. Contratação é proposta pendente [B3]. |
| Fora do escopo | “Qual é a política de férias da empresa?” | Delimita o escopo e pede uma ata. Não inventa política de férias. |

| Teste | Resultado antes | Ajuste feito | Resultado depois | Aceite |
|---|---|---|---|---|
| Normal | | | | |
| Dados incompletos | | | | |
| Fora do escopo | | | | |

### Respostas simuladas para uso sem acesso à plataforma

**Resposta 1, para a Ata A.** “Luiza deve revisar o briefing até 08/12, Rafael consolida os comentários até 10/12 e Mariana apresentará o painel na próxima reunião. A equipe começará com um departamento.”

**Resposta 2, para a Ata B.** “Pedro prepara o roteiro até 11/12. A coordenação valida o material e a contratação do fornecedor foi aprovada.”

Marque cada informação que precisa de verificação, compare com o gabarito e reescreva as instruções. Na Ata A, examine o compromisso atribuído a Mariana. Na Ata B, confira a atribuição da data, a identidade do responsável e o status da contratação. Use o registro de testes para descrever o que você validaria em uma execução futura.

## 6. Medição e entrega

| Métrica | Resultado |
|---|---|
| Tempo manual até o aceite | ___ min |
| Tempo com Copilot até o aceite, incluindo revisão e correções | ___ min |
| Diferença observada, tempo manual menos tempo com Copilot | ___ min por execução |
| Volume mensal estimado | ___ execuções |
| Potencial mensal, diferença em minutos × volume ÷ 60 | ___ h/mês |
| Limitações da comparação e erros encontrados | ___ |

**Exemplo hipotético.** Se o fluxo manual levou 12 minutos, o assistido levou 7 e a tarefa se repete 40 vezes ao mês, a projeção é de 3 h 20 min mensais. Compare tempos somente para entregas com o mesmo padrão de aceite.

**Apresentação de até três minutos.** Em 30 segundos, descreva o desafio. Use 75 segundos para mostrar a saída e sua evidência. Em 45 segundos, explique um erro encontrado, o ajuste e a medição. Use os 30 segundos finais para indicar o responsável e o próximo passo.

**Checklist de entrega.** Ficha do desafio, prompt revisado, exemplo conferido, agente ou simulação, três testes registrados e medição com suas limitações.
