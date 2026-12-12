# ☕ Back-End — Java e Tecnologias do Lado Servidor

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Back-End](https://img.shields.io/badge/Desenvolvimento-Back--End-blue)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat&logo=spring&logoColor=white)
![Quarkus](https://img.shields.io/badge/Quarkus-4695EB?style=flat&logo=quarkus&logoColor=white)
![Micronaut](https://img.shields.io/badge/Micronaut-000000?style=flat&logo=micronaut&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=flat&logo=hibernate&logoColor=white)
![Java EE](https://img.shields.io/badge/Java%20Enterprise-5382A1?style=flat&logo=java&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat&logo=nodedotjs&logoColor=white)
![CGI](https://img.shields.io/badge/CGI-RFC%203875-informational)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-success)

---

# 📚 Sobre o Repositório

Este repositório foi criado para centralizar **materiais didáticos, exemplos práticos, códigos-fonte, exercícios e experimentos relacionados ao desenvolvimento Back-End**, com ênfase no ecossistema **Java** e nas tecnologias utilizadas no desenvolvimento de aplicações corporativas.

Para que o estudante compreenda **o que é comum e o que é diferente** entre as abordagens de programação do lado servidor, o repositório também apresenta tecnologias complementares: **CGI**, **PHP** e **Node.js**, além de **Java sem framework**.

Além do **Spring**, o repositório traz os frameworks Java *cloud native* **Quarkus** e **Micronaut**, com material voltado a **iniciantes em frameworks Java** e o mesmo projeto de exemplo nos dois, para facilitar a comparação.

O conteúdo é destinado principalmente a estudantes de graduação e pós-graduação, desenvolvedores iniciantes e profissionais que desejam aprofundar seus conhecimentos em **programação do lado servidor, persistência de dados, componentes corporativos, frameworks Java (Spring, Quarkus e Micronaut) e arquiteturas de aplicações**.

A proposta é estabelecer uma ponte entre os **fundamentos teóricos da programação Back-End** e sua aplicação em projetos reais.

---

# 🎯 Objetivos

Este repositório tem como principais objetivos:

- ☕ Explorar o desenvolvimento Back-End utilizando Java;
- 🏗️ Apresentar arquiteturas e padrões utilizados em aplicações servidor;
- 🧩 Demonstrar componentes e tecnologias do ecossistema Java Enterprise;
- 🗄️ Trabalhar persistência e acesso a dados;
- 🔄 Apresentar o mapeamento objeto-relacional;
- 🍃 Explorar o framework Spring e seus principais módulos;
- ⚡ Apresentar frameworks *cloud native* (Quarkus e Micronaut), com inicialização rápida, baixo consumo de memória e imagens nativas;
- 🧱 Compreender o funcionamento do Back-End **sem framework** (HTTP, JDBC, CGI);
- 🔀 Comparar diferentes tecnologias e modelos de execução (Java, PHP, Node.js, CGI);
- 📦 Demonstrar organização e estruturação de aplicações;
- 🧪 Fornecer exemplos práticos para aulas e estudos;
- 📖 Servir como material de apoio acadêmico;
- 🚀 Estabelecer fundamentos para o desenvolvimento de aplicações corporativas.

---

# 🏛️ Arquitetura do Repositório

O repositório está organizado em módulos independentes, permitindo que cada tecnologia seja estudada de maneira progressiva.

```
back_end/
│
├── cgi/
│   └── cgi-back-end.md
│
├── java/
│   └── java-back-end-sem-framework.md
│
├── php/
│   └── php-back-end.md
│
├── nodejs/
│   └── nodejs-back-end.md
│
├── enterprise_java_beans/
│   └── Exemplos relacionados a componentes corporativos Java
│
├── hibernate/
│   └── Exemplos relacionados à persistência e ORM
│
├── spring/
│   ├── spring-boot.md
│   ├── spring-mvc.md
│   ├── spring-data-jpa.md
│   ├── spring-security.md
│   └── spring-cloud.md
│
├── quarkus/
│   ├── README.md
│   ├── 01-introducao.md … 09-build-nativo-docker.md
│   ├── exercicios.md
│   └── exemplo-crud-produtos/
│
├── micronaut/
│   ├── README.md
│   ├── 01-introducao.md … 09-http-client-build-nativo.md
│   ├── exercicios.md
│   └── exemplo-crud-produtos/
│
└── README.md
```

---

# 🧭 Trilha de Estudos Sugerida

Os módulos podem ser estudados na ordem abaixo, do mais básico ao mais abstrato:

```
1. CGI                 ➜ o protocolo "puro": processo, variáveis de ambiente, stdin/stdout
        ↓
2. Java sem framework  ➜ servidor HTTP, JDBC e camadas feitos "à mão"
        ↓
3. PHP / Node.js       ➜ outras linguagens e modelos de execução (comparação)
        ↓
4. EJB                 ➜ componentes corporativos
        ↓
5. Hibernate           ➜ persistência e mapeamento objeto-relacional
        ↓
6. Spring              ➜ frameworks que automatizam tudo o que foi visto antes
        ↓
7. Quarkus / Micronaut ➜ frameworks cloud native: trabalho em build/compilação, imagens nativas
```

> **Ideia central:** quem entende o que acontece *por baixo* dos frameworks consegue usá-los melhor, depurar problemas com mais facilidade e escolher a ferramenta adequada para cada projeto.

---

# 🌐 CGI — Common Gateway Interface

O diretório `cgi` apresenta o **CGI (RFC 3875)**, o mecanismo original pelo qual um servidor web executa programas externos para gerar conteúdo dinâmico. É a base conceitual de PHP, Servlets, FastCGI e dos frameworks modernos.

| Arquivo | Conteúdo |
| ------- | -------- |
| [`cgi-back-end.md`](cgi/cgi-back-end.md) | Funcionamento, variáveis de ambiente, formulários, cookies, API REST em CGI, segurança, depuração e evolução (FastCGI, Servlets, WSGI) |

Conceitos trabalhados:

- Modelo de **um processo por requisição**;
- Variáveis de ambiente, `stdin` e `stdout`;
- Formato da resposta HTTP gerada pelo programa;
- Configuração do Apache (`mod_cgid`);
- Exemplos em Bash, Python e C;
- Segurança (injeção de comandos, XSS, path traversal);
- Limitações de desempenho e o caminho até FastCGI e Servlets.

📁 Diretório: `cgi/`

---

# 🧱 Java sem Framework

O diretório `java` mostra como construir um back end completo **apenas com o JDK** e duas bibliotecas (driver JDBC e Jackson), sem Spring.

| Arquivo | Conteúdo |
| ------- | -------- |
| [`java-back-end-sem-framework.md`](java/java-back-end-sem-framework.md) | `HttpServer` do JDK, JDBC, camadas (handler → service → repository), injeção manual de dependências, PBKDF2, concorrência, testes e Servlets |

Conceitos trabalhados:

- Servidor HTTP embutido no JDK;
- Acesso a banco com **JDBC** e `PreparedStatement`;
- `record`, `Optional`, `try-with-resources` e virtual threads;
- Arquitetura em camadas sem container de injeção;
- Comparação entre Java puro, Servlets e Spring Boot.

📁 Diretório: `java/`

---

# 🐘 PHP

O diretório `php` apresenta o PHP como alternativa de back end, com ênfase em **PDO, API REST, segurança e frameworks** (Laravel, Symfony).

| Arquivo | Conteúdo |
| ------- | -------- |
| [`php-back-end.md`](php/php-back-end.md) | Ciclo da requisição, PDO, API REST, sessões, segurança, Composer, camadas, frameworks e comparação com Java |

📁 Diretório: `php/`

---

# 🟢 Node.js

O diretório `nodejs` apresenta o **Node.js** e seu modelo **assíncrono e orientado a eventos**, com uma API REST construída com o módulo `http` nativo e, depois, com o Express.

| Arquivo | Conteúdo |
| ------- | -------- |
| [`nodejs-back-end.md`](nodejs/nodejs-back-end.md) | Event loop, `async/await`, `node:http`, PostgreSQL com `pg`, Express, segurança, testes nativos, `cluster`, Docker e comparação com PHP, Java e CGI |

📁 Diretório: `nodejs/`

---

# ☕ Enterprise Java Beans — EJB

O diretório `enterprise_java_beans` concentra exemplos relacionados ao **Enterprise JavaBeans (EJB)** e ao desenvolvimento de componentes para aplicações corporativas.

Os estudos permitem compreender conceitos como:

- Componentes corporativos;
- Arquitetura Java Enterprise;
- Gerenciamento de componentes;
- Injeção de dependências;
- Serviços transacionais;
- Persistência;
- Comunicação entre componentes;
- Separação de responsabilidades;
- Aplicações distribuídas;
- Desenvolvimento de sistemas corporativos.

📁 Diretório:

`enterprise_java_beans/`

---

# 🗄️ Hibernate

O diretório `hibernate` é dedicado ao estudo do **Hibernate**, uma das principais tecnologias utilizadas para persistência de objetos Java em bancos de dados relacionais.

Entre os conceitos trabalhados estão:

- ORM — Object-Relational Mapping;
- Mapeamento objeto-relacional;
- Entidades;
- Relacionamentos;
- Persistência de objetos;
- Consultas;
- Transações;
- Sessões;
- Mapeamento de tabelas;
- Chaves primárias;
- Associações entre entidades;
- Integração entre Java e bancos de dados.

📁 Diretório:

`hibernate/`

---

# 🍃 Spring

O diretório `spring` reúne material didático sobre o **framework Spring**, hoje o padrão de mercado para desenvolvimento Back-End em Java, cobrindo desde a criação de aplicações até arquiteturas de microsserviços.

| Arquivo | Módulo | Finalidade |
| ------- | ------ | ---------- |
| [`spring-boot.md`](spring/spring-boot.md) | **Spring Boot** | Configuração automática, servidor embutido e criação simplificada de aplicações |
| [`spring-mvc.md`](spring/spring-mvc.md) | **Spring MVC** | Construção de APIs REST e aplicações web (padrão MVC) |
| [`spring-data-jpa.md`](spring/spring-data-jpa.md) | **Spring Data JPA** | Persistência e acesso a dados com JPA/Hibernate |
| [`spring-security.md`](spring/spring-security.md) | **Spring Security** | Autenticação, autorização e proteção de endpoints (JWT, roles) |
| [`spring-cloud.md`](spring/spring-cloud.md) | **Spring Cloud** | Arquiteturas de microsserviços (Config, Eureka, Gateway, Feign) |

Cada arquivo segue a mesma estrutura: conceito, principais componentes, exemplo de código e quando usar o módulo.

📁 Diretório:

`spring/`

---

# ⚡ Quarkus

O diretório `quarkus` apresenta o **Quarkus**, framework Java *cloud native* que move boa parte do processamento para o **momento do build**, o que resulta em inicialização rápida, baixo consumo de memória e suporte central a **executáveis nativos** (GraalVM/Mandrel). O material é voltado a **iniciantes em frameworks Java**.

| Arquivo | Conteúdo |
| ------- | -------- |
| [`01-introducao.md`](quarkus/01-introducao.md) | O que é um framework, inversão de controle, o que é o Quarkus e comparação com Spring Boot |
| [`02-primeiro-projeto.md`](quarkus/02-primeiro-projeto.md) | code.quarkus.io, CLI, estrutura do projeto, extensões e *Dev Mode* (live reload, Dev UI) |
| [`03-rest-endpoints.md`](quarkus/03-rest-endpoints.md) | Quarkus REST (Jakarta REST/JAX-RS), JSON, status HTTP e Swagger UI |
| [`04-cdi-injecao-dependencia.md`](quarkus/04-cdi-injecao-dependencia.md) | CDI (ArC), escopos, `@Inject`, qualificadores e camadas |
| [`05-panache-persistencia.md`](quarkus/05-panache-persistencia.md) | Hibernate ORM + Panache: Active Record × Repository, consultas e `import.sql` |
| [`06-configuracao-perfis.md`](quarkus/06-configuracao-perfis.md) | `application.properties`, perfis, `@ConfigProperty`, `@ConfigMapping` e *Dev Services* |
| [`07-validacao-erros.md`](quarkus/07-validacao-erros.md) | Bean Validation, DTOs, exceções de negócio e `@ServerExceptionMapper` |
| [`08-testes.md`](quarkus/08-testes.md) | `@QuarkusTest`, REST Assured, `@InjectMock` e Continuous Testing |
| [`09-build-nativo-docker.md`](quarkus/09-build-nativo-docker.md) | Pacote JVM, executável nativo, Docker e Docker Compose |
| [`exercicios.md`](quarkus/exercicios.md) | 20 exercícios em 6 níveis e critérios de avaliação |
| [`exemplo-crud-produtos/`](quarkus/exemplo-crud-produtos/) | Projeto completo: API REST de produtos com camadas, validação, erros e testes |

📁 Diretório:

`quarkus/`

---

# 🚀 Micronaut

O diretório `micronaut` apresenta o **Micronaut**, framework Java *cloud native* que resolve injeção de dependência, rotas, serialização e consultas **em tempo de compilação** (processadores de anotação), sem reflexão. O resultado é inicialização rápida, erros detectados cedo e ótima compatibilidade com imagens nativas. O material é voltado a **iniciantes em frameworks Java** e usa o mesmo projeto de exemplo da pasta `quarkus/`.

| Arquivo | Conteúdo |
| ------- | -------- |
| [`01-introducao.md`](micronaut/01-introducao.md) | O que é um framework, processamento em compilação e comparação Micronaut × Quarkus × Spring Boot |
| [`02-primeiro-projeto.md`](micronaut/02-primeiro-projeto.md) | Micronaut Launch, CLI `mn`, estrutura do projeto e processadores de anotação |
| [`03-controllers-rest.md`](micronaut/03-controllers-rest.md) | `@Controller`, rotas, `HttpResponse`, `@Serdeable` e OpenAPI |
| [`04-injecao-dependencia.md`](micronaut/04-injecao-dependencia.md) | Beans, escopos, `@Named`, `@Primary`, `@Requires` e `@Factory` |
| [`05-micronaut-data.md`](micronaut/05-micronaut-data.md) | Micronaut Data JDBC, entidades como *records* e consultas derivadas do nome do método |
| [`06-configuracao-ambientes.md`](micronaut/06-configuracao-ambientes.md) | `application.properties`, ambientes, `@Value`, `@ConfigurationProperties` e Test Resources |
| [`07-validacao-erros.md`](micronaut/07-validacao-erros.md) | Bean Validation, DTOs, exceções de negócio e `ExceptionHandler` |
| [`08-testes.md`](micronaut/08-testes.md) | `@MicronautTest`, `HttpClient`, `@MockBean` e testes unitários puros |
| [`09-http-client-build-nativo.md`](micronaut/09-http-client-build-nativo.md) | Cliente HTTP declarativo (ViaCEP), JAR, imagem nativa e Docker |
| [`exercicios.md`](micronaut/exercicios.md) | 21 exercícios em 6 níveis e critérios de avaliação |
| [`exemplo-crud-produtos/`](micronaut/exemplo-crud-produtos/) | Projeto completo: a mesma API de produtos do Quarkus, para comparação |

📁 Diretório:

`micronaut/`

---

# 🆚 Spring × Quarkus × Micronaut

| Aspecto | Spring Boot | Quarkus | Micronaut |
| ------- | ----------- | ------- | --------- |
| **Onde faz o trabalho pesado** | Execução (reflexão), com AOT opcional | Build (*build steps*) | Compilação (processadores de anotação) |
| **Injeção de dependência** | `@Autowired` / construtor | CDI: `@Inject`, `@ApplicationScoped` | JSR-330: `@Inject`, `@Singleton` |
| **REST** | `@RestController`, `@GetMapping` | `@Path`, `@GET` | `@Controller`, `@Get` |
| **Persistência** | Spring Data JPA | Hibernate ORM + Panache | Micronaut Data (JDBC/JPA) |
| **Containers em desenvolvimento** | Testcontainers / Docker Compose | Dev Services | Test Resources |
| **Recarregamento** | DevTools | *Dev Mode* (live reload) | Reinício automático pelo plugin |
| **Imagem nativa** | Spring AOT + GraalVM | Suporte central | Suporte central |
| **Uso típico** | Sistemas corporativos em geral | Microsserviços em Kubernetes, serverless | Microsserviços, serverless, funções |

---

# ⚖️ Comparação entre as Abordagens

| Aspecto | CGI | PHP | Node.js | Java sem framework | Java + Spring |
| ------- | --- | --- | ------- | ------------------ | ------------- |
| **Linguagem** | Qualquer uma | PHP | JavaScript / TypeScript | Java | Java |
| **Modelo de execução** | Processo por requisição | Processos persistentes (pool) | Processo persistente, event loop | Processo persistente (JVM) | Processo persistente (JVM) |
| **Concorrência** | Um processo por requisição | Um processo por requisição | Assíncrona, thread única de JS | Várias threads | Várias threads |
| **Estado em memória entre requisições** | Não | Não | Sim | Sim | Sim |
| **Servidor HTTP** | Apache (externo) | Apache / Nginx + PHP-FPM | `node:http` (embutido) | `HttpServer` (JDK) | Tomcat embutido |
| **Acesso a banco** | Biblioteca da linguagem | PDO | `pg` / ORMs | JDBC | Spring Data JPA |
| **Gerenciador de dependências** | — | Composer | npm | Maven / Gradle | Maven / Gradle |
| **Produtividade** | Baixa | Alta | Alta | Média/Baixa | Alta |
| **Controle sobre o que acontece** | Total | Total | Total | Total | Parcial |
| **Uso típico** | Legado, embarcados, estudo | Sites, CMS, APIs | APIs, tempo real, microsserviços | Estudo, serviços pequenos | Sistemas corporativos |

---

# 🔗 Relação entre Java, Back-End e Banco de Dados

Um dos objetivos deste projeto é demonstrar como os diferentes componentes de uma aplicação Back-End podem trabalhar em conjunto.

Uma arquitetura simplificada pode ser representada da seguinte forma:

```
┌──────────────────────────────┐
│          Cliente             │
│ Browser / Aplicação / API    │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│          Back-End            │
│ Java / Spring / Quarkus /    │
│ Micronaut / PHP / Node       │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│     Componentes / Regras     │
│  EJB / Spring MVC / Serviços │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│        Persistência          │
│ JDBC / PDO / Hibernate / JPA │
│ Panache / Micronaut Data     │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Banco de Dados         │
│ PostgreSQL / MySQL / Oracle  │
└──────────────────────────────┘
```

Essa representação permite compreender uma das ideias fundamentais do desenvolvimento Back-End:

> **A aplicação não é apenas código. Ela é composta por diferentes camadas e tecnologias que trabalham conjuntamente para processar regras de negócio, persistir informações e disponibilizar serviços.**

---

# 🧱 Conceitos Fundamentais

O estudo dos exemplos deste repositório está relacionado a conceitos fundamentais do desenvolvimento de software.

### Programação Orientada a Objetos

- Classes;
- Objetos;
- Encapsulamento;
- Herança;
- Polimorfismo;
- Abstração;
- Interfaces.

### Desenvolvimento Back-End

- Protocolo HTTP (métodos, cabeçalhos, códigos de status);
- Regras de negócio;
- Camadas da aplicação;
- Serviços;
- Persistência;
- Transações;
- APIs REST;
- Segurança;
- Integração com bancos de dados.

### Persistência

- CRUD;
- JDBC e consultas parametrizadas;
- ORM;
- Entidades;
- Relacionamentos;
- Consultas;
- Transações;
- Mapeamento objeto-relacional.

### Modelos de Execução e Concorrência

- Processo por requisição (CGI);
- Processos persistentes (FastCGI, PHP-FPM);
- Threads (Java);
- Event loop e E/S não bloqueante (Node.js).

### Segurança

- SQL Injection;
- XSS;
- Armazenamento seguro de senhas;
- Validação de entrada;
- Gerenciamento de segredos e variáveis de ambiente.

### Arquitetura

- Separação de responsabilidades;
- Baixo acoplamento;
- Alta coesão;
- Componentização;
- Reutilização;
- Manutenibilidade;
- Escalabilidade.

---

# 🛠️ Tecnologias e Conceitos

| Tecnologia / Conceito | Finalidade |
| --------------------- | ---------- |
| ☕ Java | Linguagem principal |
| 🏢 Java Enterprise | Desenvolvimento de aplicações corporativas |
| 🧱 Java sem framework | HTTP, JDBC e camadas sem frameworks |
| 🧩 EJB | Componentes e serviços corporativos |
| 🗄️ Hibernate | Persistência e ORM |
| 🔄 JPA | Persistência de objetos Java |
| 🍃 Spring Boot | Criação simplificada de aplicações Java |
| 🌐 Spring MVC | APIs REST e aplicações web |
| 🗃️ Spring Data JPA | Persistência e acesso a dados |
| 🔐 Spring Security | Autenticação e autorização |
| ☁️ Spring Cloud | Arquiteturas de microsserviços |
| ⚡ Quarkus | Framework *cloud native* com processamento em build e imagens nativas |
| 🚀 Micronaut | Framework *cloud native* com injeção e consultas geradas na compilação |
| 📦 GraalVM / Docker | Executáveis nativos e containers |
| 🌐 CGI | Fundamentos da web dinâmica |
| 🐘 PHP | Back end com PDO, APIs e frameworks |
| 🟢 Node.js | Back end assíncrono com JavaScript |
| 🗃️ Banco de Dados | Armazenamento persistente |
| 🏗️ Padrões Arquiteturais | Organização das aplicações |
| 🌐 APIs | Comunicação entre sistemas |

> Algumas tecnologias podem ser incorporadas ao repositório progressivamente conforme a evolução dos estudos e das disciplinas.

---

# 🎓 Aplicação Acadêmica

Este repositório pode ser utilizado como material de apoio em disciplinas relacionadas a:

- Programação Web;
- Desenvolvimento Back-End;
- Programação Orientada a Objetos;
- Engenharia de Software;
- Desenvolvimento de Sistemas;
- Banco de Dados;
- Arquitetura de Software;
- Desenvolvimento de Aplicações Corporativas;
- Java Enterprise;
- Linguagens de Programação (comparação de paradigmas e modelos de execução);
- Segurança de Aplicações Web.

---

# 👨‍🏫 Autor

## Professor George Mendes Marra

Professor e pesquisador na área de **Computação e Tecnologia da Informação**, com atuação acadêmica em desenvolvimento de software, programação, sistemas, segurança, inteligência artificial e tecnologias relacionadas à Computação.

Este repositório faz parte de um conjunto de materiais utilizados para **ensino, experimentação, pesquisa e compartilhamento de conhecimento**.

---

# 👥 Público-Alvo

Este projeto é destinado a:

- 🎓 Estudantes de graduação;
- 🎓 Estudantes de pós-graduação;
- 👨‍💻 Desenvolvedores iniciantes;
- 👨‍💻 Desenvolvedores Java;
- 🧑‍🏫 Professores;
- 🔬 Pesquisadores;
- 💼 Profissionais de Tecnologia da Informação;
- ☕ Entusiastas do ecossistema Java.

---

# 📈 Evolução do Projeto

O repositório está em **desenvolvimento contínuo**.

Novos exemplos e tecnologias poderão ser adicionados conforme a evolução das disciplinas, projetos acadêmicos e estudos relacionados ao desenvolvimento Back-End.

Legenda: ✅ disponível • 🚧 em preparação • 🔜 planejado

```
Back-End
 │
 ├── Fundamentos
 │   ├── CGI ✅
 │   ├── PHP ✅
 │   ├── Node.js ✅
 │   └── Java sem framework ✅
 │
 ├── Java
 │   ├── Programação Orientada a Objetos
 │   ├── Java Web
 │   ├── Servlets / JSP 🔜
 │   ├── EJB ✅
 │   ├── JPA / Hibernate ✅
 │   │
 │   ├── Spring ✅
 │   │   ├── Spring Boot ✅
 │   │   ├── Spring MVC ✅
 │   │   ├── Spring Data JPA ✅
 │   │   ├── Spring Security ✅
 │   │   └── Spring Cloud ✅
 │   │
 │   ├── Quarkus ✅
 │   │   ├── REST, CDI e Panache ✅
 │   │   ├── Configuração, validação e testes ✅
 │   │   └── Build nativo e Docker ✅
 │   │
 │   └── Micronaut ✅
 │       ├── Controllers, injeção e Micronaut Data ✅
 │       ├── Configuração, validação e testes ✅
 │       └── Cliente HTTP, build nativo e Docker ✅
 │
 ├── APIs REST 🔜
 │
 ├── Banco de Dados e SQL 🔜
 │
 ├── Testes automatizados 🚧 (iniciado em Quarkus e Micronaut)
 │
 ├── Microsserviços 🚧 (Spring Cloud, Quarkus e Micronaut)
 │
 ├── Deploy (Docker, CI/CD) 🚧 (Docker e imagens nativas em Quarkus e Micronaut)
 │
 └── Arquitetura de Sistemas 🔜
```

---

# 📖 Abordagem de Ensino

Os exemplos procuram seguir uma abordagem progressiva:

```
CONCEITO
   ↓
FUNDAMENTAÇÃO TEÓRICA
   ↓
EXEMPLO DE CÓDIGO
   ↓
EXECUÇÃO
   ↓
EXPERIMENTAÇÃO
   ↓
ANÁLISE
   ↓
APLICAÇÃO EM PROJETO
```

A intenção é que o estudante não apenas compreenda **como escrever o código**, mas também **por que a tecnologia existe, qual problema ela resolve e como ela se relaciona com os demais componentes de uma aplicação Back-End**.

---

# 🤝 Contribuições

Sugestões, correções e contribuições relacionadas ao conteúdo técnico e acadêmico são bem-vindas.

Para contribuir:

1. Faça um **Fork** do projeto;
2. Crie uma nova branch;
3. Realize suas alterações;
4. Documente o código quando necessário;
5. Faça o commit;
6. Envie um **Pull Request**.

As contribuições devem preservar o caráter **educacional, técnico e acadêmico** do projeto.

---

# ⭐ Apoie o Projeto

Se este repositório for útil para seus estudos, aulas ou projetos, considere deixar uma ⭐ no GitHub.

O compartilhamento de materiais acadêmicos e exemplos práticos contribui para a formação de novos profissionais na área de Computação.

---

## ☕ Java • 🏗️ Back-End • 🍃 Spring • ⚡ Quarkus • 🚀 Micronaut • 🗄️ Hibernate • 🧩 Java Enterprise • 🐘 PHP • 🟢 Node.js • 🌐 CGI

**Professor George Mendes Marra**

**Computação • Desenvolvimento de Software • Educação**
