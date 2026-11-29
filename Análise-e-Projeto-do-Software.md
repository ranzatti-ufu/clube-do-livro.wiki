## Projeto arquitetural

O Clube do Livro tem uma interface web em React e TypeScript, uma API REST em Java com Spring Boot e um banco PostgreSQL gerenciado pelo Supabase. O navegador envia requisições HTTP e recebe respostas JSON. A API valida as operações, aplica as regras de acesso e usa Spring Data JPA e Hibernate para a persistência. As consultas de ISBN passam pelo backend.

```mermaid
flowchart LR
    Leitor["Leitor ou organizador"] --> UI["Navegador<br/>React e TypeScript"]
    UI -->|"HTTP e JSON"| API["API REST<br/>Java e Spring Boot"]
    API -->|"JPA e JDBC"| DB[("PostgreSQL<br/>Supabase")]
    API -->|"Consulta ISBN"| OL["Open Library"]
    API -->|"Consulta ISBN"| BR["BrasilAPI"]
```

O Spring Security autentica a conta com HTTP Basic. O cadastro armazena o hash da senha com BCrypt. O backend verifica a identidade na consulta e na edição do perfil e distingue o organizador dos membros do clube. As requisições autenticadas que alteram dados passam pela proteção CSRF.

## Projeto de componentes

```mermaid
flowchart TB
    subgraph Frontend["Frontend"]
        Acesso["TelaAcesso e Perfil"]
        Interface["Clubes e AtividadesClube"]
    end
    subgraph Backend["Backend"]
        UsuarioController["UsuarioController"]
        ClubeController["ClubeController"]
        AtividadesController["AtividadesClubeController"]
        UsuarioService["UsuarioService"]
        ClubeService["ClubeService"]
        AtividadesService["AtividadesClubeService"]
        AlteracoesService["AlteracoesClubeService"]
        Catalogo["CatalogoLivrosService"]
        Repositorios["Repositórios Spring Data JPA"]
    end
    Acesso --> UsuarioController
    Interface --> ClubeController
    Interface --> AtividadesController
    UsuarioController --> UsuarioService
    ClubeController --> ClubeService
    ClubeController --> Catalogo
    AtividadesController --> AtividadesService
    AtividadesController --> AlteracoesService
    AlteracoesService --> ClubeService
    AlteracoesService --> AtividadesService
    UsuarioService --> Repositorios
    ClubeService --> Repositorios
    AtividadesService --> Repositorios
    AlteracoesService --> Repositorios
```

| Componente | Responsabilidade |
| --- | --- |
| Usuários e perfil | Cadastrar leitores, consultar a conta autenticada e atualizar o perfil da própria conta. |
| Clubes e membros | Criar e editar clubes, associar o organizador, gerenciar membros e listar os clubes organizados e frequentados pelo leitor. |
| Atividades do clube | Registrar sugestões, rodadas de votação e votos, encontros, mensagens do fórum, leituras concluídas e avaliações. |
| Salvamento das alterações | Reunir as alterações pendentes, validar permissões e aplicar o lote em uma transação. O identificador do lote impede a reaplicação do mesmo salvamento. |
| Catálogo de livros | Consultar Open Library e BrasilAPI em paralelo. A Open Library também recebe o ISBN equivalente quando disponível e tem preferência em caso de empate na quantidade de campos preenchidos. |

No modelo de dados, o clube tem um organizador e pode ter vários membros. A entidade `ClubeMembro` vincula o clube ao usuário participante. `PrimeiraLeitura` reúne os dados opcionais do livro inicial. Cada voto pertence a uma rodada de votação e cada avaliação está ligada a uma leitura concluída.

As alterações pendentes permanecem no frontend até **Salvar alterações**. Para **Excluir clube**, o organizador digita o nome exato e confirma. A API remove o clube e seus registros associados.