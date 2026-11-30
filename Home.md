## Sobre o projeto

O **Clube do Livro** é uma aplicação web para criar e administrar grupos de leitura. O leitor pode criar uma conta, manter o perfil atualizado e participar de clubes. O organizador cadastra e edita clubes e gerencia seus membros.

## Motivação

Organizar um grupo de leitura envolve manter os dados do clube atualizados, saber quem participa e definir qual livro será lido. O Clube do Livro reúne essas informações em um só lugar. Na criação do clube, o organizador pode buscar o ISBN para preencher os dados da primeira leitura.

## Funcionalidades

- Cadastro, login e edição do perfil do leitor.
- Criação e edição de clubes, com gerenciamento de membros pelo organizador.
- Listagem dos clubes organizados e dos clubes em que o leitor participa.
- Primeira leitura opcional, com busca pela Open Library e pela BrasilAPI. O resultado mais completo preenche os campos disponíveis, que podem ser revisados manualmente.
- Sugestões, votação do Livro do Mês, encontros, fórum com controle de spoilers, histórico e avaliações.
- Exclusão de clube com confirmação pelo nome.

## Telas do sistema

### Administração de um clube

<img width="1170" height="818" alt="Tela de edição de clube com o formulário e a seção de membros" src="https://github.com/user-attachments/assets/18c3ca8a-9fae-443f-ad81-cf0c2690be50" />

### Primeira leitura por ISBN

<img width="758" height="811" alt="Consulta por ISBN de O Hobbit com capa e dados do livro" src="https://github.com/user-attachments/assets/39477eef-a787-4df6-a5df-7cc101d8b75c" />

## Documentação

- [Requisitos](https://github.com/ranzatti-ufu/clube-do-livro/wiki/Requisitos)
- [Gestão do Projeto](https://github.com/ranzatti-ufu/clube-do-livro/wiki/Gest%C3%A3o-do-Projeto)
- [Análise e Projeto do Software](https://github.com/ranzatti-ufu/clube-do-livro/wiki/An%C3%A1lise-e-Projeto-do-Software)
- [Conclusão](https://github.com/ranzatti-ufu/clube-do-livro/wiki/Conclus%C3%A3o)

## Contexto acadêmico

Projeto desenvolvido por Ricardo Naves Ranzatti no Grupo 9 da disciplina de Processo de Desenvolvimento de Software do Bacharelado em Sistemas de Informação da Universidade Federal de Uberlândia, no semestre 2026/2, sob orientação da professora Fabíola S. F. Pereira.

A aplicação usa React e TypeScript no frontend, Java e Spring Boot no backend e PostgreSQL para persistência. O trabalho foi organizado em sprints acompanhadas no Jira.
