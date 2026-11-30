## Histórias do projeto

Situação do projeto em 30/11/2026. As oito histórias do backlog inicial e as duas melhorias acompanhadas no Jira foram entregues ao fim da Sprint 6.

| História | O que o usuário precisa fazer | Situação |
| --- | --- | --- |
| SCRUM-10 · Cadastrar usuário | Como visitante, quero criar uma conta para acessar a plataforma. | **Entregue.** Cadastro com nome, e-mail e senha, validação dos campos, rejeição de e-mail duplicado e confirmação do cadastro. |
| SCRUM-11 · Gerenciar perfil do leitor | Como leitor, quero visualizar e editar meu perfil para manter meus dados atualizados. | **Entregue.** A tela exibe nome e e-mail e permite alterar o nome e a foto por URL. A consulta e a edição são restritas à própria conta autenticada. |
| SCRUM-12 · Criar e gerenciar clube do livro | Como organizador, quero criar e administrar um clube para reunir participantes e organizar as atividades do grupo. | **Entregue.** O clube tem nome e descrição. O criador torna-se o organizador, pode editar os dados e adicionar ou remover membros. |
| SCRUM-13 · Sugerir livros para leitura | Como participante, quero sugerir livros para a próxima leitura do clube. | **Entregue e validada.** Os participantes informam título, autoria e ISBN opcional e consultam as sugestões. |
| SCRUM-14 · Votar no Livro do Mês | Como participante, quero votar para ajudar a escolher o Livro do Mês. | **Entregue e validada.** O organizador abre e encerra a votação. Cada participante vota uma vez por rodada. O organizador resolve empates entre os livros mais votados. |
| SCRUM-15 · Gerenciar encontros do clube | Como organizador, quero cadastrar encontros para que os participantes possam consultá-los. | **Entregue e validada.** O organizador agenda, edita e remove encontros. Os participantes consultam data, hora, local e descrição. |
| SCRUM-16 · Participar do fórum de leitura | Como participante, quero discutir a leitura com o grupo e controlar a exposição a spoilers. | **Entregue e validada.** Os participantes publicam mensagens, filtram por capítulo e abrem spoilers sob demanda. |
| SCRUM-17 · Consultar histórico e avaliar livros | Como leitor, quero consultar as leituras concluídas e registrar minhas avaliações. | **Entregue e validada.** O organizador registra a conclusão de uma leitura. Cada participante pode dar uma nota de 1 a 5 e escrever ou editar sua resenha. |

## Melhorias do produto

- **Primeira leitura por ISBN.** Cadastro opcional. A busca usa o resultado com mais campos preenchidos entre a Open Library e a BrasilAPI. O organizador pode complementar os dados manualmente.
- **SCRUM-42 · Excluir clube com confirmação pelo nome.** **Entregue e validada.** O organizador digita o nome exato para excluir o clube e suas atividades.
- **SCRUM-43 · Visualizar clubes dos quais o leitor participa.** A tela distingue clubes que o leitor organiza e clubes dos quais participa. A história foi entregue e a listagem foi validada com contas diferentes.

## Requisitos não funcionais

| Requisito | Como é atendido |
| --- | --- |
| Segurança das senhas | O backend armazena hashes BCrypt. |
| Autorização administrativa | O backend verifica se a conta autenticada é a organizadora do clube antes das operações administrativas. |
| Proteção do perfil | A API usa a identidade autenticada para restringir a consulta e a edição à própria conta. |
| Persistência | Os dados permanecem no PostgreSQL após recarregar a aplicação. |
| Usabilidade | A interface em português apresenta rótulos, mensagens de validação e confirmações. A busca por ISBN permite preenchimento manual. |