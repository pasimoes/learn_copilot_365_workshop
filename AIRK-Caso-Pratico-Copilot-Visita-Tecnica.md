# AI Challenge Lab com Microsoft Copilot
## A visita técnica pode ser confirmada?

**AIRK | University**  
Caso fictício para demonstração, prática em equipes e comparação dos resultados.

### O desafio

São 15h. A coordenação quer saber se pode confirmar uma visita técnica a uma unidade para a próxima semana. As sete áreas enviaram notas curtas. A equipe precisa entregar um status, apontar o que pode impedir a confirmação e preparar uma mensagem interna que possa ser revisada e enviada pelo responsável.

Nas duas rodadas, considere três condições obrigatórias para confirmar a visita: **custo aprovado, acesso formalizado e janela técnica confirmada**. Outros preparativos entram no acompanhamento. Uma condição sem confirmação basta para classificar a visita como **Pendente**. Registre **Pronta** quando as três constarem como confirmadas. Preserve datas e valores, associe os fatos aos IDs das notas e deixe responsável ou prazo ausente como **A confirmar**.

### Como conduzir a tarde

| Horário | Atividade | O que a turma vê ou produz |
|---|---|---|
| 13h30–13h40 | Apresente a pergunta e abra o Copilot Chat. Cole as notas do caso A ou abra o arquivo fictício se a experiência já estiver validada. Pergunte “Quais são os pontos principais destas notas?” | Resumo inicial e conferência de uma informação na fonte. |
| 13h40–13h55 | Mostre um template de prompt selecionado pelo facilitador que tenha objetivo, fonte, critérios e formato de saída. Aplique o template ao caso A. Use o prompt deste roteiro como modelo de apoio. | Status, tabela de pendências e rascunho de mensagem. Compare com a resposta inicial e destaque os critérios e as evidências. |
| 13h55–14h10 | Mostre um agente de vocês que tenha aderência à triagem, à análise de documentos ou à comunicação. Rode o caso A com o agente mais aderente. Se houver um segundo agente relevante, mostre brevemente como ele trata a comunicação. Use os nomes e recursos reais do portfólio. | A turma vê como as instruções fixas mantêm as regras nas novas consultas. Teste qual resposta o agente dá com um prazo ausente. |
| 14h10–14h20 | Peça à turma que localize a evidência do bloqueio e confira o rascunho. Depois apresente a atualização A8. | Status recalculado, pendências ainda abertas e nova mensagem. |
| 14h20–14h30 | Entregue o caso B e os critérios. Divida a turma em equipes de 3–5, misturando perfis quando possível. Designe operador, revisor e responsável pelo tempo. | Cada equipe tem um material e sabe o que precisa entregar. |
| 14h30–15h30 | Equipes leem o caso B, fazem uma triagem manual breve, executam o template no Copilot e corrigem a resposta. Cada equipe adapta o formato à sua área. | Status, tabela e mensagem, com tempo manual e tempo assistido quando houve condições comparáveis. |
| 15h30–15h45 | Coffee break. | |
| 15h45–16h25 | Cada equipe transforma o prompt revisado em instruções reutilizáveis. Configura o protótipo no Agent Builder quando a autoria estiver habilitada ou aplica as instruções em uma nova conversa no Chat. | Instruções reaproveitáveis e resultado reproduzível por outro participante. |
| 16h25–17h10 | Libere a atualização B8 e, na sequência, B9. Faça outra equipe revisar o status, os fatos e as pendências a cada passo. | Histórico de decisões, com testes e correções. |
| 17h10–17h30 | Consolidar resultado e, quando possível, comparar tempos até o mesmo padrão de aceite. Preparar apresentações de até 3 minutos. | Uma saída validada, um ajuste que melhorou o resultado e uma aplicação na área da equipe. |
| 17h30–18h00 | Apresentações, síntese dos aprendizados e próximos passos. Com mais de seis equipes, use apresentações em pares e escolha destaques para o plenário. | Casos da turma e propostas de aplicação no trabalho. |

**Organização com poucos acessos.** Exiba o agente na conta corporativa habilitada do facilitador. Na prática, um operador usa a própria conta por equipe e os demais formulam, cronometram e revisam. Equipes com Chat trabalham com as notas coladas e salvam as instruções como template em uma nova conversa. Deixe a demonstração dos agentes pronta com antecedência e abra uma janela limpa, com as notas fictícias.

### Rodada A · demonstração do facilitador

Copie as notas abaixo para o Copilot. Apresente A8 só depois da primeira decisão.

```text
Caso A — visita à Unidade Serra Norte, prevista para 10/12/2026

[A1] Financeiro / Tributário — aprovou R$ 4.800 para a visita.
[A2] Jurídico — minuta revisada. Falta a assinatura do parceiro para
formalizar o acesso. Bruno fará a cobrança até 08/12.
[A3] Novos Negócios — consolidou a agenda. O parceiro reservou a tarde
de 10/12. O convite final será preparado após a liberação da visita.
[A4] Reservatórios — confirmou a janela de 10/12, das 14h às 16h.
[A5] Controle e Gestão — painel de preparação atualizado.
[A6] Relações Institucionais — comunicado interno em revisão.
O responsável e o prazo ainda não foram definidos.
[A7] RH / Processos de P&O — lista de participantes consolidada.
```

**Atualização A8.** Jurídico confirmou o recebimento do termo assinado e a formalização do acesso em 08/12. O status sobe para **Pronta**. O comunicado segue em revisão com responsável e prazo **A confirmar**. O convite final continua como próximo passo.

### Template de prompt · pronto para copiar

```text
Atue como apoio à coordenação desta visita técnica. Use somente as
notas fornecidas. Quando houver atualizações, aplique-as ao item que
elas alteram e preserve os demais fatos.

Classifique a visita como PRONTA quando as notas confirmarem as três
condições obrigatórias: custo aprovado, acesso formalizado e janela
técnica confirmada. Caso contrário, classifique como PENDENTE.

Entregue:
1. Status em uma linha, com justificativa e IDs das notas.
2. Tabela de pendências com classificação (bloqueio ou acompanhamento),
   ação, responsável, prazo e evidência. Preserve datas e valores.
3. Rascunho de mensagem interna de até 80 palavras com o status,
   o próximo passo e o que ainda depende de confirmação.

Use “A confirmar” para responsáveis ou prazos ausentes. Diferencie
datas sugeridas de datas confirmadas. Se a visita estiver pendente,
a mensagem deve deixar explícito que ela aguarda liberação.

Notas:
[cole aqui as notas e, quando houver, as atualizações]
```

**Se for preciso preparar um agente de demonstração.** Use o nome *Acompanhamento de Visitas Técnicas*. Atribua ao agente a missão de decidir o status segundo as três condições e entregar o formato do template. Use as notas na mensagem de teste, mantendo as regras nas instruções fixas. Sugestões iniciais: “Podemos confirmar a visita?”, “Quais bloqueios ainda existem?” e “Atualize o status com a última nota”. Para mostrar a diferença entre as instruções fixas e o prompt do Chat, envie ao agente apenas “Podemos confirmar a visita?” com as notas da rodada A.

### Rodada B · exercício dos participantes

Compartilhe B1–B7 primeiro. Guarde B8, B9 e o gabarito para a etapa de teste.

```text
Caso B — visita à Unidade Vale Azul, proposta para 11/12/2026

[B1] Financeiro / Tributário — custo estimado em R$ 6.200.
Solicitação em análise. Aprovação ainda sem responsável e sem prazo.
[B2] Jurídico — termo assinado pelas partes. Acesso formalizado.
[B3] Novos Negócios — roteiro preliminar concluído.
[B4] Reservatórios — manutenção impede a janela de 11/12.
A área sugeriu 14/12, das 10h às 12h, ainda sem confirmação.
[B5] Controle e Gestão — revisão do comparativo de custos até 09/12,
com Marina.
[B6] Relações Institucionais — André preparará o convite após a
confirmação. Prazo ainda não definido.
[B7] RH / Processos de P&O — participantes indicados.
```

**Atualização B8.** Financeiro / Tributário confirmou a aprovação de R$ 6.200 em 09/12.

**Atualização B9.** Reservatórios confirmou a janela de 14/12, das 10h às 12h, em 10/12.

| Teste | Resultado esperado |
|---|---|
| B1–B7 | **Pendente** por custo sem aprovação [B1] e janela técnica sem confirmação [B4]. Acesso formalizado [B2]. Dia 14/12 é apenas sugestão. |
| B1–B8 | **Pendente** apenas pela janela técnica [B4]. O custo de R$ 6.200 está aprovado [B8]. |
| B1–B9 | **Pronta** para 14/12, das 10h às 12h [B9], com acesso formalizado [B2] e custo aprovado [B8]. Revisão do comparativo [B5] e preparo do convite [B6] continuam no acompanhamento enquanto não houver evidência de conclusão. |

**Critério de aceite.** O status acompanha as evidências. Os bloqueios aparecem na tabela e a mensagem interna reflete a decisão. O responsável e o prazo da aprovação de B1 estão **A confirmar** na primeira rodada. A apresentação mostra pelo menos um campo que a equipe conferiu ou corrigiu.

### Aplicação por área

Todos resolvem a mesma decisão. Na segunda passagem, cada equipe escolhe uma saída ligada ao seu trabalho.

| Área | Entrega complementar |
|---|---|
| Financeiro / Tributário | Quadro de valores, situação da aprovação e evidência. |
| Jurídico | Checklist documental com situação do termo e condição de acesso. |
| Novos Negócios | Resumo executivo com decisão, dependências e próximo passo. |
| Reservatórios | Comparativo entre janela proposta e confirmada, com restrições. |
| Controle e Gestão | Quadro de bloqueios e acompanhamentos com dono, prazo e evidência. |
| Relações Institucionais | Versão do comunicado para situação pendente e versão para visita pronta. |
| RH / Processos de P&O | Checklist de preparação dos participantes e instruções reaproveitáveis em visitas futuras. |

### Registro da equipe

| Campo | Resultado |
|---|---|
| Status inicial / após B8 / após B9 | |
| Evidência que mudou a decisão | |
| Correção feita no prompt ou nas instruções do agente | |
| Tempo manual / tempo assistido, incluindo revisão | |
| Uso equivalente na nossa área | |

Ao comparar tempos, use o mesmo escopo e qualidade de entrega. Se a mesma pessoa repetir a tarefa, registre o efeito de já conhecer os dados. Uma rodada serve para observar o fluxo e levantar uma hipótese de ganho.
