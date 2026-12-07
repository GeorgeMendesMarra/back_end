# 🌐 CGI — Common Gateway Interface no Back-End

![CGI](https://img.shields.io/badge/CGI-RFC%203875-informational)
![Back-End](https://img.shields.io/badge/Desenvolvimento-Back--End-blue)
![Apache](https://img.shields.io/badge/Apache-mod__cgid-D22128?style=flat&logo=apache&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

---

# 📚 Conceito

**CGI** (*Common Gateway Interface*) é um **padrão** (RFC 3875) que define como um **servidor web** executa um **programa externo** para gerar uma resposta dinâmica. Ele foi o primeiro mecanismo amplamente usado para criar páginas dinâmicas na web, e por isso é a base conceitual de tudo o que veio depois (PHP, Servlets, FastCGI, WSGI).

> **CGI não é uma linguagem.** É um *contrato* entre o servidor web e um programa. Qualquer linguagem que leia variáveis de ambiente, leia a entrada padrão e escreva na saída padrão pode ser usada: Bash, Python, Perl, C, Java, Go, Rust...

## A ideia central

```
Servidor web ──(variáveis de ambiente + stdin)──►  Programa CGI
Servidor web ◄──────────────(stdout)──────────────  Programa CGI
```

| Canal | Direção | Conteúdo |
| ----- | ------- | -------- |
| **Variáveis de ambiente** | Servidor → Programa | Método, URL, parâmetros, cabeçalhos HTTP, IP do cliente |
| **Entrada padrão (stdin)** | Servidor → Programa | Corpo da requisição (POST/PUT) |
| **Saída padrão (stdout)** | Programa → Servidor | Cabeçalhos + linha em branco + corpo da resposta |
| **Saída de erro (stderr)** | Programa → Servidor | Mensagens gravadas no log de erros do servidor |

## Por que estudar CGI?

- 🧠 Mostra **o que o HTTP realmente é**, sem camadas de abstração;
- 🔍 Ajuda a entender o que PHP, Servlets e frameworks automatizam;
- 🧱 Funciona com **qualquer linguagem**;
- 🛠️ Ainda aparece em sistemas legados, equipamentos embarcados, roteadores e servidores simples;
- 🎓 É um excelente exercício didático sobre processos, variáveis de ambiente e fluxos de entrada e saída.

---

# 🔄 Como Funciona

```
┌──────────────────────────────┐
│          Cliente             │
│    Browser / curl / App      │
└──────────────┬───────────────┘
               │  1. Requisição HTTP
               ▼
┌──────────────────────────────┐
│        Servidor Web          │
│    Apache (mod_cgi/cgid)     │
└──────────────┬───────────────┘
               │  2. Cria um NOVO PROCESSO
               │     • define variáveis de ambiente
               │     • envia o corpo pelo stdin
               ▼
┌──────────────────────────────┐
│       Programa CGI           │
│   (Python, Bash, C, ...)     │
│   3. Processa a requisição   │
└──────────────┬───────────────┘
               │  4. Escreve a resposta no stdout
               ▼
┌──────────────────────────────┐
│        Servidor Web          │
│   5. Devolve ao cliente      │
└──────────────────────────────┘
               │
               ▼
        6. O processo termina
```

> ⚠️ **Característica fundamental:** a cada requisição, o servidor **cria um processo novo**, executa o programa e o **encerra**. Nada fica na memória entre uma requisição e outra. Isso torna o modelo simples, porém caro em desempenho.

---

# 📨 Entrada: Variáveis de Ambiente

## Principais variáveis (RFC 3875)

| Variável | Conteúdo | Exemplo |
| -------- | -------- | ------- |
| `REQUEST_METHOD` | Método HTTP | `GET`, `POST` |
| `QUERY_STRING` | Parâmetros da URL (após o `?`) | `nome=Ana&idade=20` |
| `CONTENT_LENGTH` | Tamanho do corpo em bytes | `42` |
| `CONTENT_TYPE` | Tipo do corpo | `application/json` |
| `PATH_INFO` | Caminho extra após o nome do script | `/5` |
| `SCRIPT_NAME` | Caminho do script na URL | `/cgi-bin/produtos.py` |
| `SERVER_NAME` | Nome do servidor | `localhost` |
| `SERVER_PORT` | Porta | `80` |
| `SERVER_PROTOCOL` | Protocolo | `HTTP/1.1` |
| `REMOTE_ADDR` | IP do cliente | `192.168.0.10` |
| `HTTP_*` | Cabeçalhos da requisição, em maiúsculas e com `_` | `HTTP_USER_AGENT`, `HTTP_COOKIE`, `HTTP_AUTHORIZATION`* |

\* Alguns servidores não repassam `Authorization` ao CGI por padrão; no Apache é preciso configurar isso explicitamente.

## Como uma URL vira variáveis

```
http://localhost/cgi-bin/produtos.py/5?formato=json
                 └──────┬─────┘└─┬┘ └──────┬──────┘
                   SCRIPT_NAME  PATH_INFO  QUERY_STRING
```

---

# 📤 Saída: Formato da Resposta

A resposta é escrita no `stdout` e **deve** seguir esta ordem:

```
Cabeçalho-1: valor
Cabeçalho-2: valor
                          ← linha em branco (obrigatória)
Corpo da resposta
```

| Cabeçalho | Função |
| --------- | ------ |
| `Content-Type` | **Obrigatório** (a menos que use `Location`). Define o tipo do conteúdo. |
| `Status` | Define o código HTTP. Ex.: `Status: 404 Not Found`. Se omitido, é `200 OK`. |
| `Location` | Redirecionamento. Ex.: `Location: /login.html`. |
| `Set-Cookie` | Cria um cookie. |

> ❗ **O erro mais comum** em CGI é esquecer a **linha em branco** após os cabeçalhos. O servidor então responde `500 Internal Server Error` e registra *"Premature end of script headers"* no log.

---

# ⚙️ Preparando o Ambiente

| Ferramenta | Finalidade |
| ---------- | ---------- |
| Apache HTTP Server | Servidor web com suporte a CGI |
| Python 3 / Bash / GCC | Linguagens dos exemplos |
| curl | Testes de requisições |
| Git | Controle de versão |

## Habilitando CGI no Apache (Debian/Ubuntu)

```bash
sudo apt install apache2
sudo a2enmod cgid        # com MPM event/worker; use "cgi" com o MPM prefork
sudo systemctl restart apache2
```

## Configuração mínima

```apache
# /etc/apache2/conf-available/meus-cgis.conf
ScriptAlias /cgi-bin/ /var/www/cgi-bin/

<Directory "/var/www/cgi-bin">
    AllowOverride None
    Options +ExecCGI
    Require all granted
</Directory>
```

```bash
sudo a2enconf meus-cgis
sudo systemctl reload apache2
```

## Preparando um script

```bash
sudo mkdir -p /var/www/cgi-bin
sudo cp ola.py /var/www/cgi-bin/
sudo chmod 755 /var/www/cgi-bin/ola.py     # precisa ser executável
```

Requisitos para o script funcionar:

1. Ter **permissão de execução** (`chmod +x`);
2. Começar com a **linha *shebang*** (`#!/usr/bin/env python3`);
3. Usar finais de linha **Unix (LF)**, não Windows (CRLF), senão o *shebang* falha;
4. Estar em um diretório com `ExecCGI` habilitado;
5. Ser executável pelo usuário do servidor (geralmente `www-data`).

## Alternativa rápida para estudo (sem Apache)

O Python traz um servidor de teste com suporte a CGI:

```bash
mkdir -p cgi-bin
python3 -m http.server --cgi 8000
```

Acesse `http://localhost:8000/cgi-bin/ola.py`.

> ⚠️ O suporte a CGI do módulo `http.server` está **obsoleto (*deprecated*)** nas versões recentes do Python e é **apenas para estudo**. Nunca o use em produção.

## Nginx

O Nginx **não executa CGI diretamente**. Ele precisa de um intermediário, como o **fcgiwrap**, que traduz FastCGI para CGI.

---

# 🧪 Seus Primeiros CGIs

## 1. "Olá, Mundo" em Bash

```bash
#!/bin/bash
echo "Content-Type: text/plain; charset=utf-8"
echo ""
echo "Olá, CGI!"
echo "Método: $REQUEST_METHOD"
echo "Query:  $QUERY_STRING"
echo "Cliente: $REMOTE_ADDR"
```

## 2. Página HTML dinâmica em Python

```python
#!/usr/bin/env python3
import html
import os
import sys
from urllib.parse import parse_qs

sys.stdout.reconfigure(encoding="utf-8")   # evita erros de acentuação sob o Apache

params = parse_qs(os.environ.get("QUERY_STRING", ""))
nome = params.get("nome", ["visitante"])[0]

print("Content-Type: text/html; charset=utf-8")
print()                                    # linha em branco obrigatória
print(f"""<!DOCTYPE html>
<html lang="pt-BR">
<head><meta charset="utf-8"><title>Olá</title></head>
<body>
  <h1>Olá, {html.escape(nome)}!</h1>
  <p>Hora do servidor: {os.popen('date').read().strip()}</p>
</body>
</html>""")
```

Teste: `http://localhost/cgi-bin/ola.py?nome=Maria`

> 🔐 `html.escape()` impede **XSS**: sem ele, `?nome=<script>...</script>` seria executado no navegador.

## 3. CGI em C

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    const char *metodo = getenv("REQUEST_METHOD");
    const char *query  = getenv("QUERY_STRING");

    printf("Content-Type: text/plain; charset=utf-8\r\n\r\n");
    printf("Método: %s\n", metodo ? metodo : "desconhecido");
    printf("Query:  %s\n", query ? query : "");
    return 0;
}
```

```bash
gcc -o ola.cgi ola.c
sudo cp ola.cgi /var/www/cgi-bin/
```

## Testando **sem** servidor

Como o CGI é só um programa com variáveis de ambiente, você pode simulá-lo no terminal:

```bash
REQUEST_METHOD=GET QUERY_STRING="nome=Ana" ./ola.py
```

```bash
echo -n '{"nome":"Mouse","preco":89.9}' | \
  REQUEST_METHOD=POST CONTENT_LENGTH=29 CONTENT_TYPE=application/json \
  ./produtos.py
```

> 💡 Isso facilita muito a depuração: você enxerga exatamente o que o servidor receberia.

---

# 📝 Processando Formulários (POST)

## Formulário HTML

```html
<form action="/cgi-bin/cadastro.py" method="post">
  <label>Nome:  <input type="text"  name="nome"></label>
  <label>Email: <input type="email" name="email"></label>
  <button type="submit">Enviar</button>
</form>
```

## Script que recebe o formulário

```python
#!/usr/bin/env python3
import html
import os
import sys
from urllib.parse import parse_qs

sys.stdout.reconfigure(encoding="utf-8")

LIMITE = 1_000_000   # 1 MB

def ler_corpo() -> str:
    try:
        tamanho = int(os.environ.get("CONTENT_LENGTH") or 0)
    except ValueError:
        tamanho = 0
    if tamanho <= 0 or tamanho > LIMITE:
        return ""
    return sys.stdin.buffer.read(tamanho).decode("utf-8", errors="replace")

if os.environ.get("REQUEST_METHOD") != "POST":
    print("Status: 405 Method Not Allowed")
    print("Allow: POST")
    print("Content-Type: text/plain; charset=utf-8")
    print()
    print("Use o método POST.")
    sys.exit(0)

dados = parse_qs(ler_corpo())
nome  = dados.get("nome",  [""])[0].strip()
email = dados.get("email", [""])[0].strip()

if not nome or "@" not in email:
    print("Status: 422 Unprocessable Entity")
    print("Content-Type: text/plain; charset=utf-8")
    print()
    print("Informe nome e e-mail válidos.")
    sys.exit(0)

print("Content-Type: text/html; charset=utf-8")
print()
print(f"<h1>Obrigado, {html.escape(nome)}!</h1>")
print(f"<p>Confirmação enviada para {html.escape(email)}.</p>")
```

> ⚠️ O corpo **precisa** ser lido com `CONTENT_LENGTH`. Em CGI, o `stdin` não sinaliza fim de dados de forma confiável; ler "até o fim" pode travar o processo.

## Redirecionamento após o POST (padrão PRG)

```python
print("Status: 303 See Other")
print("Location: /obrigado.html")
print()
```

## Cookies

```python
print("Set-Cookie: tema=escuro; Path=/; HttpOnly; SameSite=Lax; Max-Age=86400")
print("Content-Type: text/plain; charset=utf-8")
print()
print("Cookie definido.")
```

Para **ler** cookies enviados pelo cliente:

```python
from http.cookies import SimpleCookie
import os

cookies = SimpleCookie(os.environ.get("HTTP_COOKIE", ""))
tema = cookies["tema"].value if "tema" in cookies else "claro"
```

---

# 🌐 API REST em CGI

O mesmo CRUD de produtos dos módulos de PHP e Java, agora como **um único script CGI** com SQLite (biblioteca padrão do Python).

## Criando o banco

```bash
sudo mkdir -p /var/lib/cgi-data
sqlite3 /var/lib/cgi-data/loja.db "
CREATE TABLE IF NOT EXISTS produtos (
    id    INTEGER PRIMARY KEY AUTOINCREMENT,
    nome  TEXT NOT NULL,
    preco REAL NOT NULL CHECK (preco >= 0)
);"
# O usuário do servidor precisa escrever na pasta (o SQLite cria arquivos auxiliares)
sudo chown -R www-data:www-data /var/lib/cgi-data
```

## `produtos.py`

```python
#!/usr/bin/env python3
import json
import os
import sqlite3
import sys

sys.stdout.reconfigure(encoding="utf-8")

DB_PATH = os.environ.get("DB_PATH", "/var/lib/cgi-data/loja.db")
LIMITE_CORPO = 1_000_000


def responder(status: str, corpo=None):
    """Escreve cabeçalhos + corpo e encerra o processo."""
    print(f"Status: {status}")
    print("Content-Type: application/json; charset=utf-8")
    print()
    if corpo is not None:
        print(json.dumps(corpo, ensure_ascii=False))
    sys.exit(0)


def ler_json() -> dict:
    try:
        tamanho = int(os.environ.get("CONTENT_LENGTH") or 0)
    except ValueError:
        responder("400 Bad Request", {"erro": "Content-Length inválido"})
    if tamanho <= 0 or tamanho > LIMITE_CORPO:
        responder("400 Bad Request", {"erro": "Corpo ausente ou grande demais"})
    try:
        dados = json.loads(sys.stdin.buffer.read(tamanho))
    except json.JSONDecodeError:
        responder("400 Bad Request", {"erro": "JSON inválido"})
    if not isinstance(dados, dict):
        responder("400 Bad Request", {"erro": "Esperado um objeto JSON"})
    return dados


def validar(dados: dict) -> tuple[str, float]:
    nome = dados.get("nome")
    preco = dados.get("preco")
    if not isinstance(nome, str) or not nome.strip() or len(nome) > 100:
        responder("422 Unprocessable Entity", {"erro": "Nome obrigatório (até 100 caracteres)"})
    if isinstance(preco, bool) or not isinstance(preco, (int, float)) or preco < 0:
        responder("422 Unprocessable Entity", {"erro": "Preço deve ser um número >= 0"})
    return nome.strip(), float(preco)


def main():
    metodo = os.environ.get("REQUEST_METHOD", "GET")
    partes = [p for p in os.environ.get("PATH_INFO", "").split("/") if p]

    id_produto = None
    if partes:
        if len(partes) > 1 or not partes[0].isdigit():
            responder("400 Bad Request", {"erro": "Id inválido"})
        id_produto = int(partes[0])

    con = sqlite3.connect(DB_PATH)
    con.row_factory = sqlite3.Row
    try:
        if metodo == "GET":
            if id_produto is None:
                linhas = con.execute("SELECT id, nome, preco FROM produtos ORDER BY id").fetchall()
                responder("200 OK", [dict(l) for l in linhas])
            linha = con.execute(
                "SELECT id, nome, preco FROM produtos WHERE id = ?", (id_produto,)
            ).fetchone()
            if linha is None:
                responder("404 Not Found", {"erro": "Produto não encontrado"})
            responder("200 OK", dict(linha))

        elif metodo == "POST":
            nome, preco = validar(ler_json())
            cur = con.execute("INSERT INTO produtos (nome, preco) VALUES (?, ?)", (nome, preco))
            con.commit()
            responder("201 Created", {"id": cur.lastrowid, "nome": nome, "preco": preco})

        elif metodo == "PUT":
            if id_produto is None:
                responder("400 Bad Request", {"erro": "Informe o id"})
            nome, preco = validar(ler_json())
            cur = con.execute(
                "UPDATE produtos SET nome = ?, preco = ? WHERE id = ?", (nome, preco, id_produto)
            )
            con.commit()
            if cur.rowcount == 0:
                responder("404 Not Found", {"erro": "Produto não encontrado"})
            responder("200 OK", {"id": id_produto, "nome": nome, "preco": preco})

        elif metodo == "DELETE":
            if id_produto is None:
                responder("400 Bad Request", {"erro": "Informe o id"})
            cur = con.execute("DELETE FROM produtos WHERE id = ?", (id_produto,))
            con.commit()
            if cur.rowcount == 0:
                responder("404 Not Found", {"erro": "Produto não encontrado"})
            responder("204 No Content")

        else:
            print("Status: 405 Method Not Allowed")
            print("Allow: GET, POST, PUT, DELETE")
            print("Content-Type: application/json; charset=utf-8")
            print()
            print(json.dumps({"erro": "Método não permitido"}))

    except sqlite3.Error as e:
        print(f"Erro de banco: {e}", file=sys.stderr)       # vai para o log do servidor
        responder("500 Internal Server Error", {"erro": "Erro interno do servidor"})
    finally:
        con.close()


if __name__ == "__main__":
    main()
```

## Testando

```bash
# Listar
curl http://localhost/cgi-bin/produtos.py

# Criar
curl -X POST http://localhost/cgi-bin/produtos.py \
  -H "Content-Type: application/json" \
  -d '{"nome": "Teclado", "preco": 150.00}'

# Buscar um
curl http://localhost/cgi-bin/produtos.py/1

# Atualizar
curl -X PUT http://localhost/cgi-bin/produtos.py/1 \
  -H "Content-Type: application/json" \
  -d '{"nome": "Teclado Mecânico", "preco": 320.00}'

# Excluir
curl -X DELETE http://localhost/cgi-bin/produtos.py/1
```

> 💡 Em `GET /cgi-bin/produtos.py/1`, o `/1` chega ao script pela variável **`PATH_INFO`**. É o mecanismo de "rota" mais simples do CGI.

## Códigos HTTP em CGI

Para definir o código, o programa escreve o cabeçalho `Status:` — o servidor o converte na linha de status HTTP.

| Código | Quando usar |
| ------ | ----------- |
| `200` | Sucesso (padrão se `Status` for omitido) |
| `201` | Recurso criado |
| `204` | Sucesso sem corpo |
| `303` | Redirecionar após POST |
| `400` | Requisição malformada |
| `404` | Recurso inexistente |
| `405` | Método não permitido |
| `422` | Falha de validação |
| `500` | Erro interno |

---

# ☕ E o Java com CGI?

É possível, mas pouco prático: como o CGI inicia **um processo por requisição**, cada chamada pagaria o custo de iniciar a **JVM** (centenas de milissegundos). Um *wrapper* em Bash ilustra a ideia:

```bash
#!/bin/bash
# /var/www/cgi-bin/ola-java.cgi
exec java -cp /opt/cgi-java ProgramaCgi
```

```java
public class ProgramaCgi {
    public static void main(String[] args) {
        String query = System.getenv("QUERY_STRING");

        System.out.print("Content-Type: text/plain; charset=utf-8\r\n\r\n");
        System.out.println("Query recebida: " + (query == null ? "" : query));
    }
}
```

> Foi exatamente esse custo que motivou a criação dos **Servlets**: um programa Java que fica **carregado em memória** e atende a várias requisições (veja o módulo *Java sem framework*).

---

# 🔐 Segurança

CGI executa programas no servidor, então erros de segurança têm impacto direto.

| Ameaça | Descrição | Proteção |
| ------ | --------- | -------- |
| **Injeção de comandos** | Entrada do usuário chegando a `os.system`, `os.popen`, `` `...` `` ou `eval` | Nunca passe entrada ao shell; use `subprocess.run([...])` com lista de argumentos e **sem** `shell=True` |
| **SQL Injection** | Concatenar entrada em consultas | Consultas parametrizadas (`?`) |
| **XSS** | Imprimir entrada sem escapar no HTML | `html.escape()` |
| **Path Traversal** | `?arquivo=../../etc/passwd` | Validar nomes; usar lista de arquivos permitidos; resolver o caminho e conferir o diretório base |
| **Injeção de cabeçalhos** | `\r\n` em valores de cabeçalho (ex.: `Location`) | Rejeitar quebras de linha em qualquer valor usado em cabeçalhos |
| **Corpo gigante** | Esgotar memória/disco | Limitar `CONTENT_LENGTH` |
| **Excesso de requisições** | Cada requisição cria um processo (DoS) | `LimitRequestBody`, limites de taxa, `RLimitCPU`, `RLimitMEM` |
| **Shellshock** | Falha de Bash antigo (CVE-2014-6271) explorável via cabeçalhos HTTP em CGIs Bash | Manter o Bash atualizado; evitar Bash em CGI exposto à internet |
| **httpoxy** | Cabeçalho `Proxy` vira `HTTP_PROXY` e desvia requisições de saída do programa | Ignorar/remover `HTTP_PROXY` no servidor ou no programa |
| **Privilégios excessivos** | Script rodando com permissões demais | Usuário sem privilégios; **suEXEC**; permissões mínimas |
| **Exposição de código** | Script visualizado como texto | `ScriptAlias`/`ExecCGI` configurados corretamente; fora do `DocumentRoot` |
| **Vazamento de erros** | *Stack trace* exibido ao cliente | Gravar em `stderr` (log) e responder `500` genérico |

## Exemplo: executando comando externo com segurança

```python
import subprocess

# ❌ PERIGOSO — a entrada vai para o shell
# os.system("ping -c 1 " + host)

# ✅ SEGURO — lista de argumentos, sem shell, com validação e tempo limite
import re
if not re.fullmatch(r"[A-Za-z0-9.-]{1,253}", host):
    responder("422 Unprocessable Entity", {"erro": "Host inválido"})

resultado = subprocess.run(
    ["ping", "-c", "1", "--", host],
    capture_output=True, text=True, timeout=5, check=False,
)
```

## Checklist de implantação

- [ ] Scripts **fora** do `DocumentRoot`, expostos apenas por `ScriptAlias`;
- [ ] Permissões `755` para scripts e `640`/`600` para dados e configurações;
- [ ] Banco de dados e segredos **fora** de diretórios públicos;
- [ ] Segredos em variáveis de ambiente (`SetEnv` no Apache) e **nunca** no repositório;
- [ ] HTTPS habilitado;
- [ ] Limites de tamanho e de tempo de execução configurados;
- [ ] Logs de erro monitorados.

---

# 🛠️ Depuração

| Sintoma | Causa provável |
| ------- | -------------- |
| `500` + *"Premature end of script headers"* | Faltou a **linha em branco** ou o script falhou antes de imprimir os cabeçalhos |
| `500` + *"Permission denied"* | Falta de `chmod +x` ou de permissão para o usuário do servidor |
| `500` + *"bad interpreter"* / *"No such file"* | *Shebang* incorreto ou finais de linha **CRLF** |
| `403 Forbidden` | `Options +ExecCGI` ou `Require all granted` ausentes |
| O navegador **baixa** o arquivo ou mostra o código | O diretório não está configurado como CGI |
| Acentos quebrados / `UnicodeEncodeError` | Saída em ASCII sob o Apache; use `sys.stdout.reconfigure(encoding="utf-8")` |
| Script trava esperando dados | Leitura do `stdin` sem usar `CONTENT_LENGTH` |

## Onde olhar

```bash
# Log de erros (Debian/Ubuntu)
sudo tail -f /var/log/apache2/error.log

# Teste direto, mostrando cabeçalhos da resposta
curl -i http://localhost/cgi-bin/ola.py

# Verificar se o script roda (e se o shebang está correto)
./ola.py
file ola.py            # indica "CRLF line terminators", se houver
sed -i 's/\r$//' ola.py   # converte CRLF para LF
```

Mensagens enviadas para `stderr` (`print(..., file=sys.stderr)`) aparecem no **`error.log`** — a melhor forma de depurar em CGI.

---

# 📈 Limitações e Evolução

## O problema do desempenho

Cada requisição implica **criar um processo, carregar o interpretador, executar e destruir tudo**. Em linguagens interpretadas ou com máquina virtual, isso é lento; sob alto tráfego, o servidor se esgota.

## Como a web evoluiu

```
CGI (1993)
 │   um processo por requisição
 ▼
FastCGI / SCGI
 │   processos persistentes, reutilizados entre requisições
 ▼
Módulos no servidor (mod_php, mod_perl) e Servlets
 │   código executado dentro do servidor ou de um contêiner
 ▼
Interfaces por linguagem: WSGI/ASGI (Python), Rack (Ruby), PHP-FPM
 │
 ▼
Frameworks e servidores embutidos (Spring Boot, Laravel, Express, Django...)
```

| Tecnologia | Ideia | Resolve o quê |
| ---------- | ----- | ------------- |
| **CGI** | Processo novo por requisição | — (simples, mas lento) |
| **FastCGI** | Processos persistentes que atendem várias requisições | Custo de criação de processos |
| **PHP-FPM** | FastCGI especializado em PHP | PHP com bom desempenho |
| **Servlets** | Objeto Java persistente em contêiner | Custo da JVM por requisição |
| **WSGI/ASGI** | Interface padrão Python ↔ servidor web | Padronização para Python |

---

# ⚖️ CGI × PHP × Java

| Aspecto | CGI clássico | PHP (FPM) | Java sem framework |
| ------- | ------------ | --------- | ------------------ |
| **Modelo** | Processo por requisição | Processos persistentes (pool) | Aplicação sempre ativa (JVM) |
| **Linguagem** | Qualquer uma | PHP | Java |
| **Estado entre requisições** | Nenhum (só disco/banco) | Nenhum por padrão (sessões em armazenamento) | Memória compartilhada (exige cuidado com concorrência) |
| **Custo por requisição** | Alto | Baixo | Muito baixo |
| **Roteamento** | `PATH_INFO` / um script por rota | Manual ou framework | Manual ou framework |
| **Facilidade de começar** | Alta | Alta | Média |
| **Escalabilidade** | Baixa | Média/Alta | Alta |
| **Uso atual** | Legado, embarcados, scripts simples | Muito comum | Muito comum |

---

# ✅ Boas Práticas

- Imprima **sempre** os cabeçalhos, a **linha em branco** e só depois o corpo;
- Defina `Content-Type` com **charset**;
- Use o cabeçalho **`Status`** com o código HTTP correto;
- Leia o corpo usando **`CONTENT_LENGTH`** e imponha um **limite**;
- **Valide e escape** toda entrada do usuário;
- Use **consultas parametrizadas** e nunca monte SQL com concatenação;
- Nunca passe entrada do usuário a um shell;
- Envie diagnósticos para **`stderr`**, não para a resposta;
- Mantenha o programa **rápido e sem estado**: ele será executado e destruído a cada chamada;
- Para produção com tráfego real, **migre para FastCGI/PHP-FPM, WSGI ou um framework**.

---

# 🎯 Quando Usar CGI

✅ **Indicado para:**

- Estudo de HTTP, processos e arquitetura web;
- Scripts administrativos simples e pouco acessados;
- Equipamentos embarcados e servidores web mínimos;
- Manutenção de sistemas legados;
- Protótipos rápidos usando qualquer linguagem.

⚠️ **Evite quando:**

- Houver muitas requisições simultâneas;
- A aplicação precisar de baixa latência;
- O sistema exigir conexões persistentes, cache em memória ou WebSockets;
- Houver necessidade de autenticação e controle de acesso sofisticados (use um framework).

---

# 🗺️ Roteiro de Estudos

```
Fundamentos
 │
 ├── Protocolo HTTP (métodos, cabeçalhos, códigos de status)
 │
 ├── Processos, variáveis de ambiente, stdin/stdout/stderr
 │
 ├── CGI (RFC 3875) com Bash e Python
 │
 ├── Formulários, cookies e sessões
 │
 ├── Banco de dados e API REST em CGI
 │
 ├── Segurança em CGI
 │
 ├── FastCGI e PHP-FPM
 │
 └── Servlets ➜ Frameworks (Spring Boot, Laravel) ✅
```

---

# 📖 Referências

- [RFC 3875 — The Common Gateway Interface (CGI) Version 1.1](https://www.rfc-editor.org/rfc/rfc3875)
- [Apache HTTP Server — Dynamic Content with CGI](https://httpd.apache.org/docs/current/howto/cgi.html)
- [Apache — mod_cgid](https://httpd.apache.org/docs/current/mod/mod_cgid.html)
- [Documentação do Python — `http.server`](https://docs.python.org/3/library/http.server.html)
- [Documentação do Python — `urllib.parse`](https://docs.python.org/3/library/urllib.parse.html)
- [FastCGI — Especificação](https://github.com/FastCGI-Archives/fastcgi-archives.github.io)
- [MDN — Visão geral do HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Overview)
- [OWASP — Top 10](https://owasp.org/www-project-top-ten/)

---

## 🌐 CGI • 🏗️ Back-End • 🐍 Python • 🐚 Bash • 🔐 Segurança
