## Metodologia e papéis

O projeto usou Scrum, com adaptações para o trabalho individual e para o calendário da disciplina. O Jira registrou o backlog, os objetivos das sprints, as subtarefas, as estimativas em pontos e o andamento no quadro. O GitHub concentrou o código e o histórico de commits. Os vídeos de review mostraram o quadro e as funcionalidades em execução.

Ricardo Naves Ranzatti, único integrante do Grupo 9, atuou como **Product Owner (PO)**, priorizando histórias e definindo o escopo das sprints. Também implementou e testou o sistema e organizou as entregas. Fabíola S. F. Pereira atuou como cliente no contexto da disciplina e orientou o alinhamento dos requisitos.

## Cronograma e resultados

O calendário da disciplina reservou **26/10/2026** para o workshop de requisitos e o kick-off. O ciclo acadêmico teve quatro sprints, de 28/10 a 29/11. A primeira organizou o projeto. As três seguintes planejaram uma história de produto cada, com oito subtarefas por história, totalizando 24 subtarefas.

| Sprint | Período de 2026 | Cerimônias no calendário | Resultado |
| --- | --- | --- | --- |
| 1 | 28/10 a 02/11 | Kick-off em 26/10 e registro do quadro em 02/11 | **SCRUM-5.** Escolha das tecnologias, criação do repositório e organização de oito histórias no backlog. |
| 2 | 04/11 a 11/11 | Planning em 03/11 e Review em 12/11 | **SCRUM-10.** Cadastro integrado ao PostgreSQL. Oito subtarefas e 23 pontos estimados. |
| 3 | 14/11 a 22/11 | Planning em 13/11 e Review em 23/11 | **SCRUM-11.** Consulta e edição de perfil. Oito subtarefas e 29 pontos estimados. A proteção do perfil no servidor ainda estava incompleta no encerramento. |
| 4 | 25/11 a 29/11 | Planning em 24/11 e Review em 30/11 | **SCRUM-12.** Criação e edição de clubes, gestão de membros e controle de acesso do organizador. Oito subtarefas e 31 pontos estimados. A primeira leitura por ISBN foi acrescentada ao fluxo. |

O burndown da Sprint 1 usa a **quantidade de tickets**. O trabalho restante passou de um ticket para zero no início do período e permaneceu em zero até o fim.

<img width="2545" height="830" alt="Burndown da Sprint 1 no Jira, de um ticket restante para zero" src="https://github.com/user-attachments/assets/ae3ac9b9-a654-4ede-99a3-cdfef9b90f7f" />

## Transbordos e evolução do backlog

Os registros das quatro primeiras sprints não mostram transferência de tickets em aberto para a sprint seguinte. O quadro da Sprint 4 registrou a SCRUM-12 como concluída. A proteção do perfil da SCRUM-11 ficou pendente no fechamento e foi corrigida depois. A página [Requisitos](Requisitos) descreve a situação atual do código.

O backlog inicial tinha oito histórias, da SCRUM-10 à SCRUM-17. Três entraram nas sprints de implementação. Cadastro e gestão de clubes foram entregues, e o perfil ficou parcialmente atendido naquele fechamento. As cinco histórias restantes e duas melhorias foram planejadas nas Sprints 5 e 6.

<img width="1312" height="548" alt="Backlog inicial do Jira com as oito histórias de produto" src="https://github.com/user-attachments/assets/0c194ec6-452d-4a97-91f1-64cb1f127dba" />

| Planejamento ao fim da Sprint 4 | Histórias e melhorias |
| --- | --- |
| Sprint 5 | SCRUM-43 · Visualizar os clubes dos quais participo. SCRUM-13 · Sugerir livros para leitura. SCRUM-14 · Votar no Livro do Mês. |
| Sprint 6 | SCRUM-15 · Gerenciar encontros. SCRUM-16 · Participar do fórum. SCRUM-17 · Consultar histórico e avaliar livros. SCRUM-42 · Excluir clube com confirmação pelo nome. |

<img width="1819" height="832" alt="Backlog registrado ao fim da Sprint 4 com os itens planejados para as Sprints 5 e 6" src="https://github.com/user-attachments/assets/6ae683a8-0d5f-4430-ae07-16de7a62e51b" />

Os sete itens foram implementados em código local após o fechamento da Sprint 4.

## Fechamento da Sprint 5

A Sprint 5 foi concluída com três histórias validadas manualmente.

- **SCRUM-43 — Clubes Participantes.** A listagem foi conferida com contas diferentes.
- **SCRUM-13 — Sugestões.** Um membro enviou uma sugestão de livro e conferiu que ela permaneceu na lista após salvar.
- **SCRUM-14 — Livro do Mês.** O fluxo foi validado da abertura da votação ao encerramento e à exibição do resultado. A [Home](https://github.com/ranzatti-ufu/clube-do-livro/wiki#livro-do-m%C3%AAs) mostra a rodada aberta durante o teste.

## Fechamento da Sprint 6

A Sprint 6 foi concluída com os quatro itens previstos.

- **SCRUM-15 — Encontros.** O organizador agenda, edita e remove encontros. Os membros consultam a programação do clube.
- **SCRUM-16 — Fórum.** Os membros publicam mensagens por capítulo e podem revelar spoilers quando desejarem. A [Home mostra o controle de spoilers](https://github.com/ranzatti-ufu/clube-do-livro/wiki#f%C3%B3rum).
- **SCRUM-17 — Histórico e avaliações.** O organizador registra a conclusão de uma leitura, e os membros podem publicar nota e resenha.
- **SCRUM-42 — Exclusão do clube.** **Entregue e validada.** O organizador confirma a exclusão digitando o nome do clube. O clube excluído deixa de aparecer na lista.

## Balanço final do backlog

O projeto encerrou seis sprints. As Sprints 1 a 4 seguiram o calendário acadêmico. As Sprints 5 e 6 concluíram as atividades restantes antes da entrega final. Ao fim da Sprint 6, as oito histórias do backlog inicial e os dois itens acrescentados ao Jira, SCRUM-42 e SCRUM-43, estavam concluídos. A busca de ISBN para a primeira leitura também foi entregue como melhoria do produto.