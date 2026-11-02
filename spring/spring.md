# Spring — Ecossistema para Desenvolvimento Java

> **Resumo em uma frase:** Spring é um conjunto de projetos Java que ajuda a construir aplicações organizadas, testáveis e prontas para crescer — de uma API simples a sistemas distribuídos.

---

## Sumário

1. [Introdução](#1-introdução)
2. [O que é o Spring?](#2-o-que-é-o-spring)
3. [Spring não é apenas Spring Framework](#3-spring-não-é-apenas-spring-framework)
4. [Conceitos fundamentais: IoC e Injeção de Dependências](#4-conceitos-fundamentais-ioc-e-injeção-de-dependências)
5. [Ferramentas necessárias](#5-ferramentas-necessárias)
6. [Como começar: sua primeira aplicação Spring Boot](#6-como-começar-sua-primeira-aplicação-spring-boot)
7. [Spring Boot](#7-spring-boot)
8. [Spring MVC e API REST](#8-spring-mvc-e-api-rest)
9. [OpenAPI e Swagger](#9-openapi-e-swagger)
10. [Spring Data JPA](#10-spring-data-jpa)
11. [Spring Security, autenticação, autorização e JWT](#11-spring-security-autenticação-autorização-e-jwt)
12. [Spring Cloud e microsserviços](#12-spring-cloud-e-microsserviços)
13. [A arquitetura completa](#13-a-arquitetura-completa)
14. [Módulos deste repositório](#14-módulos-deste-repositório)
15. [Ordem recomendada de estudo](#15-ordem-recomendada-de-estudo)
16. [Resumo para quem está começando](#16-resumo-para-quem-está-começando)
17. [Erros comuns de iniciantes](#17-erros-comuns-de-iniciantes)
18. [Referências](#referências)

---

## 1. Introdução

O **Spring** é um dos principais ecossistemas para o desenvolvimento de aplicações Java. Ele oferece projetos, ferramentas e recursos para construir desde aplicações Web e APIs REST até sistemas distribuídos, seguros e orientados a dados.

Para quem está começando, o ponto mais importante é:

> **Spring não é uma única tecnologia.** É um **ecossistema** formado por vários projetos, cada um resolvendo um tipo de problema.

Este material é **progressivo**: primeiro entendemos como as partes se relacionam; depois aprofundamos cada uma delas nos módulos do repositório.

### Pré-requisitos

Para aproveitar bem este material, é recomendável conhecer:

- Java básico (classes, objetos, herança, interfaces);
- noções de **orientação a objetos** (encapsulamento e polimorfismo);
- noções de HTTP (requisição, resposta, métodos e códigos de status);
- uso básico de terminal e de Git.

---

## 2. O que é o Spring?

O Spring é baseado em ideias como:

- **Inversão de Controle (IoC)**;
- **Injeção de Dependências (DI)**;
- desenvolvimento modular;
- separação de responsabilidades;
- configuração de aplicações;
- desenvolvimento Web;
- acesso a dados;
- segurança;
- integração entre sistemas;
- aplicações distribuídas.

O objetivo central é **reduzir a complexidade** de desenvolver e manter aplicações Java. Em vez de concentrar tudo em um único lugar, a aplicação é dividida em componentes com responsabilidades específicas:

```
Receber requisições
       ↓
Processar regras de negócio
       ↓
Acessar dados
       ↓
Aplicar regras de segurança
       ↓
Retornar respostas
```

Essa organização facilita a manutenção, os testes e a evolução do sistema.

---

## 3. Spring não é apenas Spring Framework

É comum o iniciante se confundir com a quantidade de nomes:

- Spring Framework;
- Spring Boot;
- Spring MVC;
- Spring Data / Spring Data JPA;
- Spring Security;
- Spring Cloud;
- Spring Batch;
- Spring Integration;
- Spring AI;
- Spring Modulith.

Esses nomes **não são versões diferentes do mesmo software**. São projetos de um mesmo ecossistema, e podem trabalhar juntos na mesma aplicação.

```
                         SPRING
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
  Spring Framework     Spring Boot       Spring Data
  (base: IoC/DI, MVC)  (facilita tudo)        │
        │                  │                  ▼
        ▼                  │              Data JPA
    Spring MVC             │
        │                  ├──────────────► Security
        ▼                  │
     Web / API             └──────────────► Cloud
```

| Projeto | Para que serve |
|---|---|
| **Spring Framework** | Núcleo: contêiner IoC/DI, Web MVC, transações, testes |
| **Spring Boot** | Cria e executa aplicações Spring com o mínimo de configuração |
| **Spring MVC** | Recebe requisições HTTP e constrói APIs/aplicações Web |
| **Spring Data (JPA)** | Acesso a bancos de dados |
| **Spring Security** | Autenticação e autorização |
| **Spring Cloud** | Sistemas distribuídos e microsserviços |

---

## 4. Conceitos fundamentais: IoC e Injeção de Dependências

Antes de ver código Spring, vale entender a ideia que está por trás de quase tudo.

**Sem Spring**, a classe cria suas próprias dependências:

```java
public class PedidoService {
    private final PedidoRepository repository = new PedidoRepository(); // acoplamento forte
}
```

**Com Spring**, a classe apenas *declara* o que precisa, e o Spring *entrega* (injeta) o objeto pronto:

```java
@Service
public class PedidoService {

    private final PedidoRepository repository;

    public PedidoService(PedidoRepository repository) { // o Spring injeta aqui
        this.repository = repository;
    }
}
```

- **Inversão de Controle (IoC):** quem controla a criação e o ciclo de vida dos objetos deixa de ser o seu código e passa a ser o **contêiner do Spring**.
- **Injeção de Dependências (DI):** é a técnica pela qual o contêiner entrega as dependências a cada objeto.
- **Bean:** qualquer objeto gerenciado pelo contêiner do Spring.

Anotações de estereótipo mais comuns: `@Component`, `@Service`, `@Repository`, `@Controller` e `@RestController`.

> **Dica:** prefira a **injeção por construtor** (como no exemplo). Ela deixa as dependências explícitas e facilita os testes.

---

## 5. Ferramentas necessárias

Para criar uma aplicação Spring simples, você precisa de poucas ferramentas. A tabela mostra o **conjunto recomendado para iniciantes**:

| Necessidade | Recomendação | Alternativas |
|---|---|---|
| **JDK** (Java) | **JDK 25 (LTS)** ou **JDK 21 (LTS)** — distribuições como Eclipse Temurin ou OpenJDK | Amazon Corretto, Oracle JDK |
| **Gerador de projeto** | **Spring Initializr** — <https://start.spring.io> | Assistente de projetos da própria IDE |
| **Build** | **Maven** (via *Maven Wrapper* `mvnw`, já incluso no projeto) | Gradle |
| **IDE** | **IntelliJ IDEA** | **VS Code** (Extension Pack for Java + Spring Boot Extension Pack), **Spring Tools** para Eclipse |
| **Testar a API** | **Postman**, **Insomnia** ou **Bruno**; ou `curl` no terminal | Swagger UI (seção 9) |
| **Banco de dados (início)** | **H2** (em memória, sem instalar nada) | — |
| **Banco de dados (depois)** | **PostgreSQL** (de preferência via Docker) | MySQL/MariaDB |
| **Cliente de banco** | **DBeaver** | DataGrip, pgAdmin |
| **Controle de versão** | **Git** + GitHub | — |
| **Contêineres (opcional)** | **Docker** / Docker Compose | Podman |

### Qual IDE escolher?

- **IntelliJ IDEA** é a escolha mais popular no mercado Java. O suporte específico a Spring (navegação entre beans, endpoints, assistentes) é mais completo na edição **Ultimate**, que possui licença educacional para estudantes e professores. As funcionalidades por edição mudam com o tempo; confira o site da JetBrains.
- **VS Code** é uma opção gratuita e leve, boa para máquinas mais simples.
- **Spring Tools** (para Eclipse ou VS Code) é gratuito e criado pela própria equipe do Spring.

> **Regra prática:** use a IDE que você já domina. O que importa no começo é **JDK + Maven + Spring Initializr**; a IDE é questão de conforto.

### Sobre a versão do Java

O Spring Boot 4 exige **no mínimo o Java 17**, mas recomenda-se usar uma versão **LTS** recente (**21** ou **25**). Verifique no Spring Initializr qual versão do Boot é a padrão no momento e escolha uma versão de Java compatível com ela.

Para verificar a instalação:

```bash
java -version
```

---

## 6. Como começar: sua primeira aplicação Spring Boot

Esta seção cria uma API mínima que responde "Olá, Spring!" no navegador.

### Passo 1 — Gerar o projeto no Spring Initializr

Acesse <https://start.spring.io> e configure:

| Campo | Valor sugerido |
|---|---|
| Project | **Maven** |
| Language | **Java** |
| Spring Boot | a versão **estável** padrão (evite versões `SNAPSHOT` e `M` / `RC`) |
| Group | `br.edu.exemplo` (ou o seu domínio invertido) |
| Artifact / Name | `demo` |
| Packaging | **Jar** |
| Java | **25** ou **21** |
| Dependencies | **Spring Web** (e, opcionalmente, **Spring Boot DevTools**) |

Clique em **Generate**, baixe o `.zip` e extraia em uma pasta de trabalho.

### Passo 2 — Conhecer a estrutura do projeto

```
demo/
├── mvnw / mvnw.cmd              ← Maven Wrapper (não precisa instalar o Maven)
├── pom.xml                      ← dependências e configuração do build
└── src/
    ├── main/
    │   ├── java/br/edu/exemplo/demo/
    │   │   └── DemoApplication.java   ← classe principal
    │   └── resources/
    │       └── application.properties ← configurações da aplicação
    └── test/
        └── java/br/edu/exemplo/demo/
            └── DemoApplicationTests.java
```

A classe principal já vem pronta:

```java
@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

`@SpringBootApplication` ativa a **configuração automática**, a **varredura de componentes** (a partir do pacote dessa classe) e a configuração da aplicação.

### Passo 3 — Abrir o projeto na IDE

Abra a pasta do projeto (ou o `pom.xml`) na IDE e aguarde o download das dependências pelo Maven.

### Passo 4 — Criar o primeiro Controller

Crie a classe `OlaController` **no mesmo pacote da classe principal (ou em um subpacote)**:

```java
package br.edu.exemplo.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OlaController {

    @GetMapping("/ola")
    public String ola() {
        return "Olá, Spring!";
    }
}
```

### Passo 5 — Executar

Pela IDE, execute a classe `DemoApplication`. Ou, no terminal, dentro da pasta do projeto:

```bash
./mvnw spring-boot:run        # Linux / macOS
mvnw.cmd spring-boot:run      # Windows
```

### Passo 6 — Testar

Abra no navegador:

```
http://localhost:8080/ola
```

Ou use o terminal:

```bash
curl http://localhost:8080/ola
```

Se aparecer **Olá, Spring!**, sua primeira aplicação está funcionando. 🎉

### Passo 7 — Evoluir aos poucos

Depois do "Olá", o caminho natural é:

```
1. Retornar um objeto (JSON) em vez de texto
        ↓
2. Criar um CRUD em memória (Controller + Service)
        ↓
3. Persistir com Spring Data JPA + H2
        ↓
4. Trocar o H2 por PostgreSQL
        ↓
5. Documentar com Swagger UI
        ↓
6. Proteger com Spring Security
```

Exemplo do passo 1 (usando `record` do Java moderno):

```java
public record Aluno(Long id, String nome) {}

@RestController
public class AlunoController {

    @GetMapping("/alunos/1")
    public Aluno buscar() {
        return new Aluno(1L, "Maria");
    }
}
```

O Spring converte o objeto em JSON automaticamente:

```json
{ "id": 1, "nome": "Maria" }
```

### Se der erro

| Sintoma | Causa provável | Solução |
|---|---|---|
| `Port 8080 was already in use` | Outra aplicação usa a porta | Defina `server.port=8081` em `application.properties` |
| `release version X not supported` | JDK instalado é mais antigo que o configurado no `pom.xml` | Instale o JDK correto ou ajuste a versão do Java no projeto |
| `404 Not Found` | Controller fora do pacote da classe principal, ou caminho errado | Mova o Controller para o pacote (ou subpacote) da `@SpringBootApplication` |
| IDE não reconhece o projeto | Dependências não baixadas | Recarregue o projeto Maven na IDE |

---

## 7. Spring Boot

O **Spring Boot** facilita a criação, a configuração e a execução de aplicações Spring. Ele reduz a configuração manual por meio de:

- **configuração automática** (*auto-configuration*);
- **gerenciamento de dependências** (BOM);
- **starters** (pacotes de dependências prontos, como o de Web ou de JPA);
- **servidor Web embutido** (Tomcat por padrão);
- **configuração por convenção** (`application.properties` / `application.yml`).

```
Spring Framework
       +
Configurações automáticas
       +
Dependências organizadas (starters)
       +
Servidor embutido
       ↓
Spring Boot
       ↓
Aplicação pronta para executar
```

O Spring Boot **não substitui** o Spring Framework: ele torna o uso do ecossistema muito mais simples. Por isso costuma ser a **porta de entrada** do desenvolvimento moderno com Spring.

---

## 8. Spring MVC e API REST

Depois do Spring Boot, o próximo passo é entender **como a aplicação recebe requisições**. É o papel do **Spring MVC** (Model — View — Controller).

No desenvolvimento de APIs REST, o componente central é o **Controller**:

```
Cliente
   │  HTTP Request
   ▼
Spring MVC (DispatcherServlet)
   │
   ▼
Controller
   │
   ▼
Service (regra de negócio)
   │
   ▼
HTTP Response (JSON)
   │
   ▼
Cliente
```

Uma **API REST** permite que outros sistemas, aplicações Web ou aplicativos móveis se comuniquem com a sua aplicação. As operações usam os métodos HTTP:

| Método | Ação | Exemplo |
|---|---|---|
| `GET` | Consultar | `GET /alunos` |
| `POST` | Criar | `POST /alunos` |
| `PUT` | Atualizar (substituir) | `PUT /alunos/1` |
| `PATCH` | Atualizar parcialmente | `PATCH /alunos/1` |
| `DELETE` | Excluir | `DELETE /alunos/1` |

Anotações mais usadas: `@RestController`, `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PathVariable`, `@RequestParam` e `@RequestBody`.

---

## 9. OpenAPI e Swagger

Quando a API passa a ter dezenas de endpoints, surge a pergunta: **como saber o que ela oferece?** É aqui que entram o **OpenAPI** e o **Swagger**.

- **OpenAPI** é uma **especificação** para descrever APIs (endpoints, métodos, parâmetros, entradas, saídas, respostas e autenticação). Pense nele como o **contrato** da API.
- **Swagger** é o nome associado ao conjunto de ferramentas em torno dessa especificação. A mais conhecida é o **Swagger UI**, que mostra a documentação em uma interface visual e permite **testar** os endpoints.
- **springdoc-openapi** é a biblioteca que **integra** uma aplicação Spring ao OpenAPI/Swagger UI.

### Swagger não é um módulo do Spring

```
Spring
 ├── Spring Boot
 ├── Spring MVC
 ├── Spring Data
 ├── Spring Security
 └── Spring Cloud

API
 └── OpenAPI / Swagger

Integração
 └── springdoc-openapi
```

### Como Spring MVC e Swagger se relacionam

```
SPRING MVC → Controller → Endpoint → springdoc-openapi → OpenAPI → Swagger UI
```

> **Spring MVC cria a API; OpenAPI descreve a API; Swagger UI apresenta e permite interagir com a documentação.**

> **Atenção à compatibilidade:** a versão do springdoc-openapi depende da versão do Spring Boot. Consulte a tabela de compatibilidade em <https://springdoc.org/> antes de adicionar a dependência.

---

## 10. Spring Data JPA

Depois que a API funciona, surge a próxima pergunta: **onde os dados serão armazenados?**

O **Spring Data JPA** simplifica a camada de acesso a dados:

```
Cliente
   │
   ▼
Controller
   │
   ▼
Service
   │
   ▼
Repository
   │
   ▼
JPA / Hibernate
   │
   ▼
Banco de Dados
```

- **JPA** é a especificação de persistência de objetos Java em bancos relacionais.
- **Hibernate** é a implementação de JPA mais utilizada.
- **Spring Data JPA** reduz o código necessário: basta declarar uma interface `Repository`.

Exemplo conceitual:

```java
@Entity
public class Aluno {
    @Id @GeneratedValue
    private Long id;
    private String nome;
    // getters e setters
}

public interface AlunoRepository extends JpaRepository<Aluno, Long> {
}
```

### API + Swagger + Data JPA

```
Swagger UI → API REST → Controller → Service → Repository → Data JPA → Database
```

Observe que o **Swagger não acessa o banco de dados**. Ele interage com a **API**, que usa as camadas de negócio e persistência.

---

## 11. Spring Security, autenticação, autorização e JWT

Quando a aplicação já recebe requisições, processa regras e acessa dados, surge a pergunta: **quem pode acessar cada recurso?** É o papel do **Spring Security**.

```
Cliente → Spring Security → Controller → Service → Repository → Banco de Dados
```

### Autenticação e autorização

| Conceito | Pergunta | Exemplos |
|---|---|---|
| **Autenticação** | **Quem é você?** | usuário e senha, token, certificado |
| **Autorização** | **O que você pode fazer?** | Administrador cadastra usuários; Professor consulta alunos; Aluno vê apenas seus dados |

```
Usuário → Autenticação → Identidade → Autorização → Recurso da API
```

### Swagger + Spring Security

O Swagger UI continua útil em APIs protegidas: durante o desenvolvimento, ele permite informar um token e testar endpoints autenticados.

> **Swagger não faz a segurança da aplicação.** Quem controla o acesso é o **Spring Security**.

### JWT

O **JWT (JSON Web Token)** é um token assinado que transporta informações de identidade e autorização:

```
Usuário → Login → Autenticação → JWT → Requisições seguintes → Spring Security → API
```

Estude o JWT **depois** de compreender autenticação e autorização.

---

## 12. Spring Cloud e microsserviços

Até aqui, imaginamos **uma aplicação** com API, dados e segurança. Sistemas maiores podem ser divididos em **vários serviços**:

```
                 Sistema
                    │
       ┌────────────┼────────────┐
       ▼            ▼            ▼
  Serviço      Serviço       Serviço
  Usuários     Produtos      Pedidos
```

Surgem novos problemas:

- comunicação entre serviços;
- configuração distribuída;
- descoberta de serviços;
- roteamento (API Gateway);
- tolerância a falhas;
- gerenciamento de aplicações distribuídas.

O **Spring Cloud** reúne projetos para resolver esses problemas.

> **Não comece por aqui.** Microsserviços trazem complexidade real. Entenda primeiro uma aplicação Spring tradicional (monolítica).

```
Aplicação monolítica → API REST → Banco de dados → Segurança
→ Problemas de escala/distribuição → Microsserviços → Spring Cloud
```

---

## 13. A arquitetura completa

Ao concluir os módulos principais, você deverá enxergar uma aplicação assim:

```
                           CLIENTE
                              │
                              ▼
                         HTTP / HTTPS
                              │
                              ▼
                       SPRING SECURITY
                              │
                              ▼
                         SPRING MVC
                              │
                              ▼
                         CONTROLLER
                              │
                              ▼
                           SERVICE
                              │
                              ▼
                       SPRING DATA JPA
                              │
                              ▼
                           DATABASE
```

E, em paralelo, a documentação:

```
API REST → OpenAPI / Swagger → Swagger UI
```

Em uma arquitetura distribuída:

```
                         CLIENTE
                            │
                            ▼
                       API GATEWAY
                            │
             ┌──────────────┼──────────────┐
             ▼              ▼              ▼
         Serviço A      Serviço B      Serviço C
             │              │              │
             └──────────────┼──────────────┘
                            ▼
                       Spring Cloud
```

---

## 14. Módulos deste repositório

### Módulos principais

| Módulo | Conteúdo | Pasta |
|---|---|---|
| **Spring Boot** | Criação, configuração e execução de aplicações | `spring/boot/` |
| **Spring MVC** | HTTP, Controllers e APIs | `spring/mvc/` |
| **Spring Data JPA** | Persistência de dados com JPA | `spring/data_jpa/` |
| **Spring Security** | Autenticação, autorização e proteção de APIs | `spring/security/` |
| **Spring Cloud** | Microsserviços e aplicações distribuídas | `spring/cloud/` |

### Módulos complementares

Além dos cinco principais, o repositório prevê estudos sobre:

- Swagger/OpenAPI (um arquivo por módulo, em `spring/spring-swagger-<módulo>.md`);
- testes com JUnit 5 e Mockito;
- Testcontainers;
- Docker e Docker Compose;
- Flyway (versionamento de banco de dados);
- mensageria com RabbitMQ e Apache Kafka;
- OAuth2 e Keycloak;
- GraphQL (Spring for GraphQL);
- Spring Batch;
- Redis (cache);
- Actuator e observabilidade (Prometheus e Grafana).

> Ajuste os links desta seção conforme os arquivos forem publicados.

---

## 15. Ordem recomendada de estudo

Para quem nunca estudou Spring:

```
01 → Fundamentos: IoC, DI e beans
02 → Spring Boot (e a primeira aplicação)
03 → Spring MVC
04 → APIs REST
05 → Spring Data JPA
06 → OpenAPI / Swagger
07 → Testes (JUnit 5 e Mockito)
08 → Spring Security
09 → JWT
10 → Docker (banco de dados e aplicação em contêineres)
11 → Spring Cloud
```

Não é preciso usar todos os projetos ao mesmo tempo. A ideia é construir o conhecimento gradualmente. Quem preferir documentar a API desde o início pode antecipar o Swagger para logo depois das APIs REST.

---

## 16. Resumo para quem está começando

```
Spring Boot         → cria e configura a aplicação
Spring MVC          → recebe requisições HTTP
Controller          → recebe a requisição
Service             → executa a regra de negócio
Repository / JPA    → acessa os dados
Spring Security     → protege os recursos
Swagger / OpenAPI   → documenta e permite testar a API
Spring Cloud        → ajuda a construir sistemas distribuídos
```

O mais importante ao estudar Spring **não é decorar anotações**, é compreender **responsabilidades**:

| Pergunta | Resposta |
|---|---|
| Quem recebe a requisição? | **Controller** |
| Quem executa a regra de negócio? | **Service** |
| Quem acessa os dados? | **Repository** |
| Quem protege o acesso? | **Security** |
| Quem documenta a API? | **OpenAPI / Swagger** |
| Quem ajuda a estruturar sistemas distribuídos? | **Spring Cloud** |

Quando essas responsabilidades estão claras, o código e as configurações passam a fazer muito mais sentido.

---

## 17. Erros comuns de iniciantes

1. **Começar por Spring Cloud ou microsserviços** antes de dominar uma aplicação simples.
2. **Colocar regra de negócio no Controller.** O Controller deve apenas receber a requisição e delegar ao Service.
3. **Usar `new` para criar objetos que deveriam ser beans**, perdendo a injeção de dependências.
4. **Controllers fora do pacote da classe principal**, o que impede a varredura de componentes.
5. **Expor entidades JPA diretamente na API.** Prefira DTOs (por exemplo, `record`).
6. **Guardar senhas e segredos no código.** Use variáveis de ambiente ou arquivos de configuração externos e nunca envie segredos ao GitHub.
7. **Copiar tutoriais de versões muito antigas.** Verifique a versão do Spring Boot usada no tutorial; algumas configurações e nomes de dependências mudaram entre as versões 2.x, 3.x e 4.x.

---

## Objetivo deste repositório

Apresentar o ecossistema Spring de forma **progressiva, didática e integrada**, partindo de conceitos fundamentais e avançando gradualmente para APIs, persistência, segurança e sistemas distribuídos. A proposta é que o estudante compreenda:

- por que cada tecnologia existe;
- qual problema ela resolve;
- como ela se relaciona com as demais;
- em que momento deve ser utilizada;
- quais responsabilidades pertencem a cada camada;
- como uma aplicação Spring evolui ao longo do desenvolvimento.

---

## Mapa conceitual

```
                         ECOSSISTEMA SPRING
                                  │
                                  ▼
                           SPRING BOOT
                                  │
                                  ▼
                           SPRING MVC
                                  │
                                  ▼
                              API REST
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
              OpenAPI / Swagger          Spring Security
                    │                           │
                    ▼                           ▼
               Swagger UI                    JWT
                    │                           │
                    └─────────────┬─────────────┘
                                  │
                                  ▼
                           SPRING DATA JPA
                                  │
                                  ▼
                             DATABASE
                                  │
                                  ▼
                           SPRING CLOUD
                                  │
                                  ▼
                       SISTEMAS DISTRIBUÍDOS
```

---

## Referências

- Spring — <https://spring.io/>
- Spring Initializr — <https://start.spring.io/>
- Spring Boot — <https://spring.io/projects/spring-boot>
- Spring Framework — <https://spring.io/projects/spring-framework>
- Spring MVC — <https://docs.spring.io/spring-framework/reference/web/webmvc.html>
- Spring Data — <https://spring.io/projects/spring-data>
- Spring Security — <https://spring.io/projects/spring-security>
- Spring Cloud — <https://spring.io/projects/spring-cloud>
- Spring Guides (tutoriais oficiais) — <https://spring.io/guides>
- OpenAPI — <https://www.openapis.org/>
- Swagger — <https://swagger.io/>
- springdoc-openapi — <https://springdoc.org/>
