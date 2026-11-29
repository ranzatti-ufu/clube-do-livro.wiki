O Clube do Livro reúne cadastro, perfil, administração de clubes e atividades de leitura. Um leitor pode participar de clubes, sugerir livros, votar na próxima leitura, acompanhar encontros, discutir capítulos no fórum e avaliar livros concluídos. A primeira leitura pode ser registrada por ISBN ou preenchida manualmente.

## Lições aprendidas

- **Dividir histórias em entregas verificáveis.** Implementar cadastro, perfil e clubes em etapas permitiu conferir a interface, a API e o banco a cada entrega. Os critérios de aceitação ajudaram a transformar cada história em cenários de teste.
- **Testar a mesma operação com papéis diferentes.** As verificações com contas distintas ajudaram a confirmar que a lista de clubes depende da conta autenticada e que os clubes nos quais o leitor foi incluído aparecem em **Clubes Participantes**. A autorização de cada operação pertence ao backend.
- **Definir quando os dados devem ser gravados.** Agrupar mudanças em um salvamento explícito tornou possível revisar inclusões, remoções e edições nas abas antes de persistir. A exclusão do clube exige a digitação do nome.

## Dificuldades encontradas

- **Cobertura dos catálogos de ISBN.** A consulta de algumas edições retornava poucos campos ou excedia o tempo de resposta. O sistema passou a comparar os resultados das duas fontes, a tentar o ISBN equivalente quando disponível e a manter o preenchimento manual.
- **Consistência na exclusão.** Durante os testes, a remoção de clubes deixou registros de lotes de salvamento no banco. O cenário mostrou que a exclusão precisa abranger as atividades e os registros de controle de salvamento.
- **Verificação com o banco conectado.** Os testes de integração dependem da configuração do PostgreSQL. A validação manual com contas e clubes diferentes complementou os testes de compilação e mostrou o comportamento do fluxo em execução.