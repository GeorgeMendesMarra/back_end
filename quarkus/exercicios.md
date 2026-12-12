# 📝 Exercícios — Quarkus para Iniciantes

Exercícios em ordem crescente de dificuldade. Faça cada nível antes de passar ao próximo.

---

## Nível 1 — Primeiros passos (módulos 01 e 02)

1. Crie um projeto com a extensão `rest-jackson` e rode em Dev Mode.
2. Crie `GET /saudacao/{nome}` que retorne `"Olá, {nome}!"`.
3. Crie `GET /calculadora/somar?a=2&b=3` que retorne a soma.
4. Altere o código com a aplicação rodando e observe o *live reload*.

## Nível 2 — API REST em memória (módulo 03)

5. Crie a API `/alunos` com `id`, `nome`, `matricula` e `curso`, com as 5 operações (listar, buscar, criar, atualizar, remover).
6. Retorne os status corretos: 200, 201, 204 e 404.
7. Adicione filtro `GET /alunos?curso=ADS`.
8. Instale `smallrye-openapi` e documente a API no Swagger UI.

## Nível 3 — Camadas e injeção (módulo 04)

9. Separe a API de alunos em `AlunoResource` → `AlunoService` → `AlunoRepository` (ainda em memória).
10. Crie a interface `GeradorMatricula` com duas implementações (sequencial e aleatória) e escolha uma via `@Named`.

## Nível 4 — Banco de dados (módulos 05 e 06)

11. Converta `Aluno` em entidade Panache e persista em H2.
12. Crie `import.sql` com 5 alunos de exemplo.
13. Adicione a entidade `Curso` e o relacionamento `@ManyToOne` em `Aluno`.
14. Configure PostgreSQL em produção e use Dev Services em desenvolvimento.
15. Crie a configuração `escola.max-alunos-por-curso` e impeça cadastros acima do limite.

## Nível 5 — Qualidade (módulos 07 e 08)

16. Use um DTO `AlunoRequest` com `@NotBlank`, `@Size` e `@Email`.
17. Crie `RegraNegocioException` e um `@ServerExceptionMapper` retornando 422.
18. Escreva pelo menos 5 testes com `@QuarkusTest` cobrindo sucesso e erro.

## Nível 6 — Projeto final (módulo 09)

19. **Sistema de Biblioteca**: livros, autores e empréstimos.
    - Um livro só pode ser emprestado se houver exemplar disponível.
    - Um empréstimo tem data de devolução prevista (7 dias).
    - `GET /emprestimos/atrasados` lista empréstimos vencidos.
20. Empacote em Docker e suba com `docker compose` junto do PostgreSQL.

---

## ✅ Critérios de avaliação sugeridos

| Critério | Peso |
|----------|------|
| Funcionamento dos endpoints | 30% |
| Organização em camadas e uso de CDI | 20% |
| Validação e tratamento de erros | 15% |
| Testes automatizados | 20% |
| Configuração/perfis e empacotamento | 10% |
| Clareza do código e README | 5% |
