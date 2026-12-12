# 📝 Exercícios — Micronaut para Iniciantes

Exercícios em ordem crescente de dificuldade. Faça cada nível antes de passar ao próximo.

---

## Nível 1 — Primeiros passos (módulos 01 e 02)

1. Crie um projeto pelo Micronaut Launch e execute com `./mvnw mn:run`.
2. Crie `GET /saudacao/{nome}` que retorne `"Olá, {nome}!"`.
3. Crie `GET /calculadora/somar?a=2&b=3` que retorne a soma.
4. Anote o tempo de inicialização e compare com um projeto Quarkus ou Spring Boot equivalente.

## Nível 2 — API REST em memória (módulo 03)

5. Crie a API `/alunos` com `id`, `nome`, `matricula` e `curso`, com as 5 operações (listar, buscar, criar, atualizar, remover).
6. Retorne os status corretos: 200, 201, 204 e 404.
7. Adicione filtro `GET /alunos?curso=ADS`.
8. Remova o `@Serdeable` do record `Aluno` e explique o erro obtido.

## Nível 3 — Camadas e injeção (módulo 04)

9. Separe a API em `AlunoController` → `AlunoService` → `AlunoRepository` (ainda em memória), com injeção por construtor.
10. Crie a interface `GeradorMatricula` com duas implementações (sequencial e aleatória). Use `@Primary` em uma e `@Named` na outra.
11. Crie uma implementação que só exista no ambiente `dev` usando `@Requires(env = "dev")`.

## Nível 4 — Banco de dados (módulos 05 e 06)

12. Converta `Aluno` em `@MappedEntity` e crie um `@JdbcRepository` com H2.
13. Popule 5 alunos ao iniciar usando `@EventListener` com `StartupEvent`.
14. Crie `findByCursoOrderByNome` e `countByCurso` no repositório.
15. Crie `@ConfigurationProperties("escola")` com `maxAlunosPorCurso` e impeça cadastros acima do limite.
16. Configure PostgreSQL no ambiente `prod` e use Test Resources em desenvolvimento.

## Nível 5 — Qualidade (módulos 07 e 08)

17. Use um DTO `AlunoRequest` com `@NotBlank`, `@Size` e `@Email`.
18. Crie `RegraNegocioException` e um `ExceptionHandler` retornando 422.
19. Escreva pelo menos 5 testes com `@MicronautTest` cobrindo sucesso e erro.

## Nível 6 — Projeto final (módulo 09)

20. **Sistema de Biblioteca**: livros, autores e empréstimos.
    - Um livro só pode ser emprestado se houver exemplar disponível.
    - Um empréstimo tem data de devolução prevista (7 dias).
    - `GET /emprestimos/atrasados` lista empréstimos vencidos.
    - Ao cadastrar um autor, consulte o CEP dele com um cliente HTTP declarativo (ViaCEP).
21. Empacote em Docker e suba com `docker compose` junto do PostgreSQL.

---

## ✅ Critérios de avaliação sugeridos

| Critério | Peso |
|----------|------|
| Funcionamento dos endpoints | 30% |
| Organização em camadas e injeção de dependência | 20% |
| Validação e tratamento de erros | 15% |
| Testes automatizados | 20% |
| Configuração/ambientes e empacotamento | 10% |
| Clareza do código e README | 5% |
