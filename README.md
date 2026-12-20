<<<<<<< HEAD
# Sistema de Controle de Estoque

Projeto final de Desenvolvimento de Sistemas (3º módulo) do curso Técnico em Desenvolvimento de Sistemas, SENAI Bahia: sistema web de controle de estoque com **Spring Boot, Spring Data JPA, Spring Security e MySQL**, com interface em HTML, CSS e JavaScript.

**Integrantes:** Vinicius Santos, Reginaldo Neto e Delane Miranda.

## O que o sistema faz

| Requisito | Funcionalidade | Onde está |
|---|---|---|
| RF01 | Login e logout; acesso às telas somente após autenticação; mensagem de credenciais inválidas | `config/SecurityConfig`, `service/UsuarioDetailsService`, `login.html` |
| RF02 | Cadastro de usuários com login único e senha criptografada (BCrypt) | `service/UsuarioService`, `cadastro.html` |
| RF03 | Categorias: cadastrar, listar, pesquisar, alterar e excluir (bloqueia exclusão com produtos) | `service/CategoriaService`, `categorias.html` |
| RF04 e RF05 | Produtos com categoria e usuário responsável automático; pesquisa por nome; alteração e exclusão | `service/ProdutoService`, `produtos.html` |
| RF06 | Entrada e saída de estoque na mesma transação (`@Transactional`), sem permitir saída maior que o saldo | `service/MovimentacaoService`, `movimentacoes.html` |
| RF07 | Histórico de movimentações (produto, quantidade, data, tipo e usuário) | `controller/HistoricoController`, `historico.html` |

## Tecnologias

Java 17 · Spring Boot 4.2.0 · Spring Web MVC · Spring Data JPA (Hibernate) · Spring Security · Bean Validation · Lombok · MySQL 8 · JUnit 5 e Mockito · Maven Wrapper · HTML, CSS e JavaScript (sem frameworks).

## Como executar

### Pré-requisitos

| Item | Versão | Observação |
|---|---|---|
| Java (JDK) | 17 ou superior | Confira com `java -version`. Versões LTS (17, 21 ou 25) são as mais seguras |
| MySQL Server | 8.0.16 ou superior | Versões anteriores ignoram as regras `CHECK` do banco |
| Maven | não precisa | O projeto traz o Maven Wrapper (`mvnw` e `mvnw.cmd`) |

> **Atenção:** a pasta oculta `.mvn` (com `wrapper/maven-wrapper.properties`) faz parte do projeto. Sem ela, o `mvnw` não inicia. Ao copiar ou compactar o projeto, confira se ela foi junto.

### Passo a passo

1. **Criar o banco.** Execute o script `database/estoque_db.sql` no MySQL (Workbench: `File > Open SQL Script` e **Execute**; ou pelo terminal: `mysql -u root -p < database/estoque_db.sql`). Isso deve ser feito **antes** de iniciar a aplicação, porque o `ddl-auto` está como `validate`.
2. **Informar o acesso ao MySQL** por variáveis de ambiente, **sem aspas**: `DB_PASSWORD` (e `DB_USER`, se o usuário não for `root`).

   | Sistema | Comando |
   |---|---|
   | Windows (PowerShell) | `$env:DB_PASSWORD="minhasenha"` |
   | Windows (CMD) | `set DB_PASSWORD=minhasenha` |
   | Linux / macOS | `export DB_PASSWORD=minhasenha` |

   As variáveis valem só para o terminal em que foram definidas. O `application.properties` lê `${DB_USER}` e `${DB_PASSWORD}`, e a senha **não deve ser escrita no arquivo nem enviada ao repositório**.
3. **Iniciar**, no mesmo terminal e na pasta que contém o `pom.xml`:

   | Sistema | Comando |
   |---|---|
   | Windows (PowerShell) | `.\mvnw.cmd spring-boot:run` |
   | Windows (CMD) | `mvnw.cmd spring-boot:run` |
   | Linux / macOS | `./mvnw spring-boot:run` |

   Na primeira vez, o Maven baixa as dependências (precisa de internet). A aplicação está pronta quando aparece `Started EstoqueApplication`.
4. **Acessar** http://localhost:8080 e criar a primeira conta em **Cadastre-se**.

Para rodar pela IDE (VS Code, IntelliJ, Eclipse), execute a classe `EstoqueApplication`. As variáveis de ambiente precisam ser configuradas na própria execução da IDE; as do terminal não são repassadas.

Passo a passo completo e solução de problemas: [`docs/INSTRUCOES_DE_EXECUCAO.md`](docs/INSTRUCOES_DE_EXECUCAO.md).

## Testes

| Tipo | Comando | Precisa do MySQL |
|---|---|---|
| Unitários (18 testes dos services, com Mockito) | `.\mvnw.cmd test` (Linux/macOS: `./mvnw test`) | Não |
| Integração (sobe a aplicação completa) | `.\mvnw.cmd test "-Dteste.integracao=true"` (Linux/macOS e Git Bash: sem aspas) | Sim |
| Ponta a ponta pela API (aplicação no ar) | `bash scripts/teste-ponta-a-ponta.sh` | Sim |

- O resultado esperado dos unitários é `Tests run: 18, Failures: 0, Errors: 0` e `BUILD SUCCESS`.
- O script de ponta a ponta deve terminar com `0 falha(s)`. No Windows, execute-o no **Git Bash** (o botão "Run Code" do VS Code não funciona para esse arquivo).

## Estrutura do projeto

```
.
├── .mvn/wrapper/                 Maven Wrapper (pasta oculta)
├── database/estoque_db.sql       script do banco (executar primeiro)
├── docs/                         documentação e modelo lógico
├── scripts/teste-ponta-a-ponta.sh
├── src/main/java/br/com/estoque/
│   ├── EstoqueApplication.java   classe principal
│   ├── config/                   SecurityConfig
│   ├── model/                    entidades JPA
│   ├── repository/               acesso ao banco (Spring Data JPA)
│   ├── service/                  regras de negócio e transações
│   ├── controller/               API REST e tratamento de erros
│   └── dto/                      MovimentacaoRequest
├── src/main/resources/
│   ├── application.properties
│   └── static/                   telas HTML, css/ e js/
├── src/test/                     testes automatizados
└── pom.xml, mvnw, mvnw.cmd
```

## Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| `Access denied for user 'root'` | Senha errada, ou escrita entre aspas | Defina `DB_PASSWORD` sem aspas e confirme a senha no MySQL |
| `Unable to determine Dialect without JDBC metadata` | Falha de conexão com o MySQL (é só consequência) | Procure no console o primeiro `WARN` ou `Caused by` e corrija a conexão |
| `Schema-validation: missing table` | Script SQL não executado | Execute `database/estoque_db.sql` e inicie de novo |
| Tela em inglês "Please sign in" | A pasta `config` (`SecurityConfig`) não está no projeto em execução | Use o projeto completo e reinicie |
| `Cannot start maven from wrapper` | Falta a pasta oculta `.mvn` | Restaure `.mvn/wrapper/maven-wrapper.properties` |
| `Unknown lifecycle phase` | Ponto ou texto extra no comando (por exemplo `test.`) | Digite só `.\mvnw.cmd test` |
| Porta 8080 em uso | Outra instância rodando | Encerre-a ou use `server.port=8081` no `application.properties` |

## Documentação

| Documento | Conteúdo |
|---|---|
| [`docs/INSTRUCOES_DE_EXECUCAO.md`](docs/INSTRUCOES_DE_EXECUCAO.md) | Configuração e execução passo a passo |
| [`docs/DOCUMENTACAO_DO_TRABALHO.md`](docs/DOCUMENTACAO_DO_TRABALHO.md) | Requisitos, modelagem, arquitetura, API, regras, testes e decisões |
| [`docs/img/modelo-logico.png`](docs/img/modelo-logico.png) | Modelo lógico do banco de dados |
| [`database/estoque_db.sql`](database/estoque_db.sql) | Script do banco (modelo físico) |
| [`docs/PLANEJAMENTO.md`](docs/PLANEJAMENTO.md) | Planejamento das etapas de desenvolvimento |

## Limitações conhecidas

Proteção CSRF desativada (para simplificar as páginas estáticas), cadastro de usuários aberto, perfil único de acesso e listagens sem paginação. Os detalhes e as melhorias propostas estão em `docs/DOCUMENTACAO_DO_TRABALHO.md`.
=======
# projeto_final_3modulo
Projeto final da matéria de Desenvolvimento de sistemas 
>>>>>>> 25c5ffbe1d97c589355aaa8d3a3d80585828e9cf
