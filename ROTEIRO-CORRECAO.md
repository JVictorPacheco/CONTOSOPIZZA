# Roteiro do ContosoPizza (tarefas e memória)

> **Como usamos este arquivo**
> - O projeto segue **Spec Driven Development**. Os documentos em `specs/` mandam neste roteiro:
>   - [`specs/constitution.md`](specs/constitution.md): regras inegociáveis;
>   - [`specs/spec.md`](specs/spec.md): o quê e por quê (negócio);
>   - [`specs/plan.md`](specs/plan.md): como (técnica);
>   - [`specs/conceitos.md`](specs/conceitos.md): Clean Code, SOLID, Clean Architecture, DDD e padrões de projeto, e em que fase cada um é praticado.
> - Este arquivo é a **lista de tarefas** (fases e passos) e a **memória** (onde paramos, estado atual, diário).
> - **Modo de aula:** o Claude mostra o código no chat e explica cada parte; o João digita, compila e mostra o resultado. Ao terminar um passo, marcamos `[x]` e atualizamos **📍 Onde paramos** e o **Diário**.
> - **Obsidian:** o repositório é um cofre. Abra a pasta `CONTOSOPIZZA` como cofre e comece pela nota [`00 - Início`](00%20-%20Início.md).
> - Para retomar em outra conversa: *"Continue o ContosoPizza pelo `ROTEIRO-CORRECAO.md`"*.

---

## 📍 Onde paramos

- **Fase:** 2 — Migrar para .NET 10
- **Passo atual:** 2.5 — Dockerfile com as imagens do .NET 10
- **Branch:** `fix/restaurar-api` (no GitHub desde 2026-12-17; último commit `b466aaf`)
- **Próxima ação:** no `Dockerfile`, trocar `mcr.microsoft.com/dotnet/sdk:9.0` e `aspnet:9.0` por `10.0`. Com isso a Fase 2 termina.

---

## 🧠 Memória: como o projeto está hoje

> Foto rápida do estado real do código. Atualize sempre que algo daqui mudar.
> Última conferência: 2026-12-24 (PC de casa).

| Assunto | Estado atual | Onde vai ser resolvido |
|---|---|---|
| Compilação | ✅ 4 projetos compilam em `net10.0` (SDK 10.0.405 via `global.json`) | — |
| Escopo | Definido em 2026-12-23: cardápio, ingredientes, clientes, pedidos com personalização, pagamento e entrega simulados (`specs/spec.md`). Hoje só existe o cardápio (entidade `Pizza`) | Fases 5 a 8 |
| Arquitetura | Decidido: **CQRS com MediatR** + FluentValidation, Controllers. Hoje o MediatR está instalado, mas não há comandos nem handlers; o controller chama o repositório direto | Fases 3 e 5 |
| Banco escolhido | **Supabase** (PostgreSQL gerenciado). Provider do EF Core: **Npgsql** `10.0.4`, já instalado na Infrastructure (passo 2.2). Testes com Testcontainers | Fase 4 |
| SQL Server | ❌ **Nunca foi usado**: não há `UseSqlServer`, `AddDbContext` nem migrations. O pacote `Microsoft.EntityFrameworkCore.SqlServer` era só sobra no `.csproj` | ✅ Removido no passo 2.2 (commit `7232972`) |
| `Program.cs` | Modelo "weatherforecast": não registra controllers, `DbContext` nem repositórios | Fase 3 |
| `ApplicationDbContext` | Existe na Infrastructure, mas ninguém o registra | Fase 3 / 4 |
| Migrations | Nenhuma (foram apagadas) | Fase 4 (passo 4.5) |
| Persistência | `SaveChangesAsync` do repositório está comentado: nada seria gravado | Fase 4 (passo 4.4) |
| `docker-compose.yml` | Sobe **PostgreSQL 16**, **pgAdmin** e a **API**. Decidido: o Postgres e o pgAdmin saem (dev no Supabase, testes no Testcontainers) | Fase 4 |
| `Dockerfile` | Usa a imagem `sdk:9.0`: compila com .NET 9 | Fase 2 (passo 2.5) |
| Connection string | `appsettings.Development.json` aponta para um Postgres local **com a senha `postgres123` no Git**. A do Supabase **nunca** pode ir para esse arquivo | Fase 4 (passo 4.3) |
| Testes | ✅ `UnitTests` na solução desde o passo 2.3 (commit `b466aaf`), mas **ainda sem nenhum teste** (sem arquivos `.cs`) | Fase 5 (passo 5.3) |
| Git | 55 arquivos de `bin/`/`obj/` ainda versionados (por isso o `git status` mostra arquivos de `Tests/.../obj/` modificados depois de todo build: **não** commitar); pastas `.postman/` e `postman/` não rastreadas (PC do trabalho) | Fase G |

## 💻 Pastas do projeto em cada PC

| PC | Pasta em uso | Observação |
|---|---|---|
| Trabalho (cmrjd10) | `C:\Users\jpacheco.CAMARJ.001\Documents\CSharp-DotNet\CONTOSOPIZZA` | SDKs 9.0.316, 10.0.405, 11.0.101 |
| Casa (cmrjdn14) | `C:\Users\Camarj\source\repos\JVictorPacheco\CONTOSOPIZZA` | Clonado em 2026-12-23. A pasta antiga `Documents\Projeto c#\CONTOSOPIZZA` está desatualizada e pode ser apagada (não tem nada que não esteja no GitHub) |

**Rotina com dois PCs:** chegou → `git pull`. Vai sair → `git add` (arquivos específicos), `git commit`, `git push`.

---

## 🎯 Objetivo final

A pizzaria completa do `specs/spec.md` (cardápio, ingredientes, clientes, pedidos com personalização, pagamento e entrega simulados), em **.NET 10** com **CQRS**, gravando no **Supabase**, com testes unitários e de integração, autenticação JWT, CI, publicada na nuvem e com o front Blazor. Tudo entrando na `main` por Pull Request, e o João entendendo cada linha.

## Decisões já tomadas

As decisões técnicas, com os motivos, estão no [`specs/plan.md`](specs/plan.md). As de negócio, no [`specs/spec.md`](specs/spec.md). Resumo das que já afetam o trabalho:

| Decisão | Onde está |
|---|---|
| .NET 10 (LTS) com `global.json` | constitution (regra 8), plan §1 |
| Branch `fix/restaurar-api`; `main` só por PR | constitution (regra 16) |
| Banco Supabase; testes com Testcontainers | constitution (regra 11), plan §5 e §6 |
| CQRS com MediatR + FluentValidation; Controllers | plan §1 e §2 |
| Escopo completo da pizzaria | spec §4 |
| Sabor + preço por tamanho; personalização por adicionar/remover | spec §5 |
| JWT só na fase final (perfis Cliente e Atendente) | spec §2, plan §1 |

---

## Fase 0 — Preparação ✅

- [x] **0.1** Criar a branch `fix/restaurar-api` (nos dois PCs).
- [x] **0.2** Entender e criar o `global.json` (nos dois PCs, ainda sem commit).
- [x] **0.3** Instalar o SDK 10 no PC do trabalho (`winget install Microsoft.DotNet.SDK.10`). O SDK 10.0.401 tinha sido substituído pelo 11 por uma atualização, e o `global.json` acusou.

**Aprendido:** o `global.json` não instala nada, só escolhe entre os SDKs instalados. `dotnet --list-sdks` funciona mesmo quando ele bloqueia.

---

## Fase 1 — Fazer a solução compilar ✅

**Pronto quando:** `dotnet build` na raiz termina com **0 erros**.

- [x] **1.1 Construtor do `NotFoundException`** ✅ 2026-12-16
  - Arquivo: `src/ContosoPizza.Application/Common/Exceptions/NotFoundException.cs`
  - Problema: o construtor tem `: base(...)` mas não tem corpo `{ }`.
  - Conceitos: construtor, herança, `: base(...)`.
  - Pergunta: por que o corpo pode ficar vazio?
  - Bônus: mensagem que não dependa do gênero da palavra (ficou para depois).
  - **Aprendido:** `: base(...)` é o inicializador do construtor; fica entre a assinatura e o corpo, nunca dentro das chaves. O corpo pode ser vazio porque o `base` já entregou a mensagem para `Exception.Message`.
  - **Uso:** a classe ainda não é usada por ninguém. Entra na Fase 3 (passo 3.6).

- [x] **1.2 `UpdatePizzaRequest` com dois namespaces** ✅ 2026-12-16
  - Arquivo: `src/ContosoPizza.Application/Features/Pizzas/DTOs/UpdatePizzaRequest.cs`
  - Problemas: duas declarações `namespace` (o C# só aceita uma em formato de arquivo) e o tipo `PizzaStyle` sem `using`.
  - Conceitos: namespace com escopo de arquivo, `using`, onde mora cada tipo (Domain x Application).
  - Compare com o `CreatePizzaRequest.cs`, que está certo.
  - **Aprendido:** `namespace X;` (escopo de arquivo) só uma vez por arquivo; `using` resolve o nome do tipo e `ProjectReference` dá acesso ao outro projeto. Erro de origem gera erros em cascata: comece pelo primeiro.
  - Pendência opcional: documentar o parâmetro `Estilo` no `/// <param>`.

- [x] **1.3 `using` antigo no controller** ✅ 2026-12-16
  - Arquivo: `src/ContosoPizza.WebApi/Controllers/PizzasController.cs`
  - Problema: `using ContosoPizza.Application.DTOs.Pizza;` aponta para um namespace que não existe mais (os DTOs foram para `Features.Pizzas.DTOs`).
  - Conceito: por que mover arquivo de pasta exige atualizar `using`s.
  - **Aprendido:** ler o erro (`arquivo(linha,coluna): código: mensagem`); o namespace no `using` tem de ser idêntico ao declarado; `CS0234` no `using` gera vários `CS0246` em cascata.
  - **Extra (iniciativa do João):** o método privado `MapToResponse` do controller foi trocado pelo método de extensão `pizza.ToResponse()` do `PizzaMappings`, que já existia na Application. Menos código duplicado.

- [x] **1.4 Dois `.csproj` na pasta da WebApi** ✅ 2026-12-18 (commit `820a74b`)
  - Pasta: `src/ContosoPizza.WebApi/` tem `ContosoPizza.csproj` **e** `ContosoPizza.WebApi.csproj`.
  - A solução (`.sln`) usa o `ContosoPizza.WebApi.csproj`. O outro é sobra do projeto antigo e confunde o build (`dotnet build` dentro da pasta não sabe qual usar).
  - Decidir o que aproveitar do antigo (pacotes) e remover o que sobrar.
  - Conceitos: o que é um `.csproj`, o que é a solução, `PackageReference` x `ProjectReference`.
  - **Decisão:** trazer só o `Microsoft.EntityFrameworkCore.Design` (o `dotnet ef` roda o projeto de inicialização, a WebApi, e o pacote é dependência de desenvolvimento: não passa de um projeto para outro). O Swashbuckle ficou de fora: desde o .NET 9 o modelo usa o OpenAPI nativo (`Microsoft.AspNetCore.OpenApi`); a interface será o Scalar.
  - **Aprendido:** `git rm` (sai do Git e do disco) x `git rm --cached` (sai só do Git).

- [x] **1.5 Compilar** ✅ 2026-12-17 — `dotnet build` da raiz: 4 projetos com êxito, 0 erros (o 1.4 continua pendente: não quebra o build da raiz, só o build dentro da pasta da WebApi)
  - `dotnet build` na raiz. Ler os erros que restarem, um por um, e anotá-los aqui como novos passos (1.6, 1.7...).

---

## Fase 2 — Migrar para .NET 10

**Pronto quando:** todos os projetos em `net10.0`, pacotes da Microsoft em `10.*` e `dotnet build` com 0 erros.

- [x] **2.1** Trocar `<TargetFramework>net9.0</TargetFramework>` por `net10.0` nos 5 projetos (Domain, Application, Infrastructure, WebApi, UnitTests). ✅ 2026-12-18 (commit `cc4858f`)
  - **Aprendido:** SDK (compila, `global.json`) x target framework (onde roda, `.csproj`). Quem referencia precisa estar em versão igual ou maior que quem é referenciado (senão `NU1201` no restore). Todos os projetos na mesma versão.
  - O build mostrou só 4 projetos: o UnitTests não está na solução (passo 2.3).
- [x] **2.2** Atualizar pacotes da Microsoft para `10.*` (EF Core, OpenAPI). Regra: pacote ligado ao .NET usa a versão do .NET; **não** usar 11.x, que exige .NET 11. ✅ 2026-12-24 (commit `7232972`)
  - Resultado do `dotnet list package`:

    | Pacote | Projeto | Versão resolvida | Acompanha o .NET? |
    |---|---|---|---|
    | ~~`Microsoft.EntityFrameworkCore.SqlServer`~~ | Infrastructure | — | **Removido**: banco é Supabase |
    | `Npgsql.EntityFrameworkCore.PostgreSQL` | Infrastructure | `10.0.4` | **Sim, no número principal**: o 10 = feito para o EF Core 10; o final anda sozinho |
    | `Microsoft.EntityFrameworkCore.Design` | Infrastructure | `10.0.16` | **Sim** (Microsoft, sai junto com o .NET) |
    | `Microsoft.EntityFrameworkCore.Design` | WebApi | `10.0.16` | **Sim** |
    | `Microsoft.AspNetCore.OpenApi` | WebApi | `10.0.16` | **Sim** (faz parte do ASP.NET Core) |
    | `MediatR` | Application | `14.1.0` | **Não** (terceiro, versão própria; licença dupla desde a v13, Community grátis cobre estudo) |
    | `FluentValidation.DependencyInjectionExtensions` | Application | `12.1.1` | **Não** (terceiro, versão própria) |
    | `xunit`, `coverlet.collector`, `Microsoft.NET.Test.Sdk` | UnitTests | vários | Ver no passo 2.3, quando o projeto entrar na solução |

  - **Aprendido:** `dotnet list package` mostra só os pacotes de **nível superior** (os que você pediu); o `Microsoft.EntityFrameworkCore` base vem **transitivo** pelo Npgsql (ver com `--include-transitive`). Pacote da Microsoft ou provider do EF = mesmo número principal do .NET; o resto segue a própria versão.

  - Comandos:
    ```powershell
    dotnet remove src/ContosoPizza.Infrastructure package Microsoft.EntityFrameworkCore.SqlServer
    dotnet add src/ContosoPizza.Infrastructure package Npgsql.EntityFrameworkCore.PostgreSQL --version 10.*
    dotnet add src/ContosoPizza.Infrastructure package Microsoft.EntityFrameworkCore.Design --version 10.*
    dotnet add src/ContosoPizza.WebApi package Microsoft.EntityFrameworkCore.Design --version 10.*
    dotnet add src/ContosoPizza.WebApi package Microsoft.AspNetCore.OpenApi --version 10.*
    ```
  - Regra: todos os pacotes da família EF Core (`Microsoft.EntityFrameworkCore.*` e o `Npgsql.EntityFrameworkCore.PostgreSQL`) na **mesma** versão principal.
  - Conferir com `dotnet build` e `dotnet list package` (todos os `Microsoft.*` em `10.0.x`).
  - Pendência visual: no `ContosoPizza.WebApi.csproj`, o bloco do `Design` foi colado com TAB; alinhar com espaços.
- [x] **2.3** Incluir o projeto de testes na solução (`dotnet sln add Tests/ContosoPizza.UnitTests`). ✅ 2026-12-24 (commit `b466aaf`)
  - **Aprendido:** o `.sln` é só a lista de projetos; o `dotnet build` compila apenas o que está nela. O `dotnet sln add` cria a pasta de solução `Tests` (só visual). O diff grande do `.sln` era fim de linha (CRLF x LF); a mudança real foram 17 linhas (`git diff --ignore-all-space`).
- [x] **2.4** `dotnet build` com 0 erros. ✅ 2026-12-24 — 5 projetos em `net10.0`, 0 erros, 0 avisos.
  - **Aprendido:** o build segue a ordem das **dependências**, não a do `.sln`: Domain → Application → UnitTests / Infrastructure → WebApi (a regra de dependência da Clean Architecture na prática).
- [ ] **2.5** `Dockerfile`: trocar as imagens `mcr.microsoft.com/dotnet/sdk:9.0` e `aspnet:9.0` pelas versões `10.0`.

---

## Fase 3 — Fundação da API

🧩 **Conceitos:** DI e princípio D (SOLID), responsabilidade única, Pipeline (`ValidationBehaviour`), tratamento de erros centralizado.

**Pronto quando:** `dotnet run` sobe a API, o Scalar abre, `GET /api/pizzas` responde e um erro devolve ProblemDetails.

- [ ] **3.1** Ler o `Program.cs` atual (modelo "weatherforecast") e entender o pipeline do ASP.NET Core: `builder` (serviços) x `app` (middlewares).
- [ ] **3.2** Registrar controllers (`AddControllers` / `MapControllers`) e remover o weatherforecast.
- [ ] **3.3** Métodos de extensão de DI por camada: `AddApplication()` (MediatR, validators, `ValidationBehaviour`) e `AddInfrastructure(configuration)`.
- [ ] **3.4** OpenAPI nativo (`AddOpenApi` / `MapOpenApi`) + Scalar (`Scalar.AspNetCore`) só em desenvolvimento.
- [ ] **3.5** Exceções da aplicação: criar `DomainException` (Domain) e `ConflictException` (Application), ao lado da `NotFoundException`.
- [ ] **3.6** Tratador global: `IExceptionHandler` + `AddProblemDetails`, com o mapa de erros do plan §4 (400, 404, 409, 500).
- [ ] **3.7** Rodar e testar pelo `ContosoPizza.http` ou Bruno.

---

## Fase 4 — Banco de dados no Supabase

🧩 **Conceitos:** Repository, Unit of Work, persistence ignorance, Options e configuração segura.

**Pronto quando:** `POST` cria uma pizza no Supabase e `GET` a devolve depois de reiniciar a API.

- [ ] **4.1** Criar o projeto no Supabase e escolher a forma de conexão (plan, decisão em aberto 6), conferindo a documentação do Supabase e do Npgsql.
- [ ] **4.2** `AddDbContext` com `UseNpgsql` dentro do `AddInfrastructure`, lendo `ConnectionStrings:ContosoPizza`.
- [ ] **4.3** Connection string em **user-secrets**; tirar do `appsettings.Development.json` a connection string com a senha `postgres123`.
- [ ] **4.4** Persistência com **Unit of Work** (`IUnitOfWork` na Application, implementado pelo `ApplicationDbContext`); limpar o `SaveChangesAsync` comentado do repositório.
- [ ] **4.5** Ferramenta `dotnet-ef` 10.*, migration inicial e `database update` no Supabase.
- [ ] **4.6** Tirar o PostgreSQL e o pgAdmin do `docker-compose.yml`.
- [ ] **4.7** Testar criar, listar, atualizar e desativar contra o Supabase.

---

## Fase 5 — Cardápio em CQRS, testes e primeiro PR

🧩 **Conceitos:** Clean Code na entidade (enum, DRY, guard clauses), entidade rica, CQRS + Mediator, testes de unidade e de arquitetura.

**Pronto quando:** o cardápio segue o spec §5.1, tem testes unitários e de integração passando, e o PR da `fix/restaurar-api` está na `main`.

- [ ] **5.1** Resolver as decisões em aberto 1 (`Pizza` → `Sabor`?) e 2 (tipo de massa) do plan.
- [ ] **5.2** Domínio: `Tamanho` vira enum; preço por tamanho; ingredientes padrão ficam para a Fase 6; regras lançando `DomainException`; `Atualizar` passa a tratar o tipo de massa.
- [ ] **5.3** Testes unitários do domínio (aproveitar o `PizzaTests.cs` da branch `fix-pizza`).
- [ ] **5.4** Comandos e consultas com MediatR: criar, atualizar, desativar, ativar, listar ativos, listar todos, obter por id; validators com FluentValidation.
- [ ] **5.5** Controller usando só o `ISender`; respostas com o DTO atualizado (incluindo tipo de massa e preços).
- [ ] **5.6a** Teste de arquitetura: garantir que o Domain não referencia outros projetos nem pacotes.
- [ ] **5.6** Projeto de testes de integração: `WebApplicationFactory` + Testcontainers (PostgreSQL).
- [ ] **5.7** Nova migration com o modelo do cardápio.
- [ ] **5.8** Higiene do Git antes do PR (ver Fase G).
- [ ] **5.9** Abrir o **Pull Request** `fix/restaurar-api` → `main`, revisar e fazer o merge.

---

## Fase 6 — Ingredientes  (branch `feat/ingredientes`)

🧩 **Conceitos:** agregado simples, relação muitos-para-muitos, linguagem ubíqua.

**Pronto quando:** spec §4.2 e §5.2 implementados, com testes, e PR na `main`.

- [ ] **6.1** Entidade `Ingrediente` e regras (spec §5.2); testes de domínio.
- [ ] **6.2** CRUD de ingredientes (comandos, consultas, validators, controller).
- [ ] **6.3** Ingredientes padrão do sabor (relação muitos-para-muitos no EF Core); regra "pelo menos um ingrediente padrão".
- [ ] **6.4** Consultar a branch `feature/ingrediente-complete` e aproveitar o que fizer sentido.
- [ ] **6.5** Migration, testes de integração e PR.

---

## Fase 7 — Clientes  (branch `feat/clientes`)

🧩 **Conceitos:** Value Object (`Endereco`), invariantes.

**Pronto quando:** spec §4.3 e §5.3 implementados, com testes, e PR na `main`.

- [ ] **7.1** Entidade `Cliente` com endereços (um principal); regras e testes de domínio.
- [ ] **7.2** Comandos e consultas: cadastrar, atualizar, adicionar endereço, definir principal, obter.
- [ ] **7.3** Migration, testes de integração e PR.

---

## Fase 8 — Pedidos, pagamento e entrega  (branch `feat/pedidos`)

🧩 **Conceitos:** raiz de agregado, State, Strategy, Factory Method, Domain Events (opcional), Test Data Builder.

**Pronto quando:** spec §4.4 a §4.6 e §5.4 a §5.6 implementados, com teste para cada regra e cada transição de status, e PR na `main`.

- [ ] **8.1** Resolver as decisões em aberto 4 (taxa de entrega) e 5 (limite de quantidade, dobro de ingrediente).
- [ ] **8.2** `Pedido` e `ItemPedido`: personalização (adicionais e removidos), preços congelados, cálculo do total; testes.
- [ ] **8.3** Pagamento simulado (Pix, Cartão, Dinheiro com troco) e confirmação de pagamento; testes.
- [ ] **8.4** Máquina de status no domínio com histórico; testes de todas as transições permitidas e proibidas.
- [ ] **8.5** Comandos e consultas: criar pedido, confirmar pagamento, iniciar preparo, despachar, entregar, cancelar, listar, obter.
- [ ] **8.6** Migration, testes de integração e PR.

---

## Fase 9 — Autenticação JWT

🧩 **Conceitos:** autorização separada do domínio (responsabilidade única).

**Pronto quando:** rotas protegidas por perfil (spec §2), testes de autorização passando e PR na `main`.

- [ ] **9.1** `AddAuthentication().AddJwtBearer()` e tokens de desenvolvimento com `dotnet user-jwts`.
- [ ] **9.2** Políticas por perfil: **Cliente** e **Atendente**.
- [ ] **9.3** O cliente só vê e cancela os próprios pedidos (o id vem do token).
- [ ] **9.4** Botão de autorização no Scalar; testes de 401 e 403; PR.

---

## Fase 10 — Entrega: Docker, CI e nuvem

🧩 **Conceitos:** automação como garantia das regras da constituição.

**Pronto quando:** a API está publicada na nuvem usando o Supabase, e todo PR roda build e testes automaticamente.

- [ ] **10.1** GitHub Actions: `setup-dotnet` lendo o `global.json`, `dotnet build` e `dotnet test` (com Testcontainers) em todo push e PR.
- [ ] **10.2** `Dockerfile` final e teste local do container.
- [ ] **10.3** Escolher o provedor (plan, decisão em aberto 3) e publicar, com a connection string em variável de ambiente/cofre.
- [ ] **10.4** Teste de fumaça na API publicada.

---

## Fase 11 — Front-end Blazor

**Pronto quando:** o `ContosoPizza.Web` (curso de Blazor) funciona contra esta API.

- [ ] **11.1** Comparar os contratos (rotas e DTOs) que o curso usa com os desta API e listar as diferenças.
- [ ] **11.2** Adaptar o front: cardápio, pedido com personalização, acompanhamento de status.
- [ ] **11.3** Login com JWT no front.

---

## ➕ Extras opcionais (depois da Fase 11)

- [ ] **X.1** Reescrever uma query de leitura (por exemplo, "pedidos do dia") com **Dapper** e comparar com a versão em EF Core: SQL gerado, código e desempenho. Ver `specs/conceitos.md`, seção 5.1.

---

## Fase G — Git e repositório (contínua)

Tarefas de higiene que acompanham todas as fases.

- [x] **G.1** `desktop.ini` no `.gitignore` e os 21 que tinham entrado no commit `c437d11` removidos do Git com `git rm --cached "*desktop.ini"` (commit `a5a4e9d`). ✅ 2026-12-17
  - **Aprendido:** `.gitignore` só impede rastrear arquivos novos; o que já está no Git sai com `git rm --cached` (continua no disco). Ler o `git status` antes de todo commit.
- [ ] **G.2** Tirar do Git os 55 arquivos de `bin/` e `obj/` versionados antes da regra existir (`git rm -r --cached`), sem apagar do disco. Também `.DS_Store`.
- [ ] **G.3** Remover os `desktop.ini` de dentro de `.git/refs` (PC do trabalho), que geram os avisos `ignoring broken ref`.
- [ ] **G.4** Decidir sobre as pastas `.postman/` e `postman/` (versionar as coleções ou ignorar).
- [x] **G.5** `git push -u origin fix/restaurar-api` ✅ 2026-12-17
- [x] **G.6** PC de casa sincronizado (novo clone em `source\repos`). ✅ 2026-12-23
- Prática contínua: commits pequenos no padrão `feat:` / `fix:` / `chore:` / `docs:`.

---

## 📓 Diário de sessões

| Data | PC | O que foi feito | Aprendizado |
|---|---|---|---|
| 2026-12 (antes) | Casa | Branch criada, `global.json` explicado e criado | Para que serve o `global.json` e o `rollForward` |
| 2026-12-16 | Trabalho | `global.json` criado; SDK 10.0.405 instalado; roteiro criado; passos 1.1, 1.2, 1.3 e 1.5 concluídos; build com 0 erros; branch enviada ao GitHub; `desktop.ini` fora do Git | O `global.json` bloqueia em vez de usar outro SDK; `: base(...)` vem antes do corpo do construtor |
| 2026-12-18 | Trabalho | Passo 1.4: `.csproj` duplicado removido. **Fase 1 concluída**. Passo 2.1: projetos em `net10.0`. Decidido usar Supabase. Roteiro movido de `docs/` para a raiz, para ir ao Git | Projeto de destino x de inicialização no `dotnet ef`; OpenAPI nativo x Swashbuckle |
| 2026-12-23 | Casa | Novo clone em `source\repos`, sincronizado com o GitHub. Passo 2.2 iniciado. Investigado o banco: SQL Server nunca foi usado; criada a seção "🧠 Memória" | `Solicitado` x `Resolvido` no `dotnet list package`; pacotes da família EF Core na mesma versão |
| 2026-12-23 | Casa | Definição do projeto em **Spec Driven Development**: criados `specs/constitution.md`, `specs/spec.md` e `specs/plan.md`; roteiro reorganizado até o final (Fases 3 a 11 + Fase G). Modo de aula: Claude mostra e explica, João digita | Diferença entre constituição (regras), spec (o quê/por quê), plano (como) e tarefas (em que ordem) |
| 2026-12-23 | Casa | Criado `specs/conceitos.md` (Clean Code, SOLID, Clean Architecture, DDD, padrões de projeto) e a seção IV da constituição; cada fase do roteiro passou a listar os conceitos que pratica | DDD tático só onde há regra de negócio significativa (Pedido), não no CRUD (Ingrediente) |
| 2026-12-23 | Casa | Repositório transformado em cofre do Obsidian: nota `00 - Início.md`, `.obsidian/app.json` versionado (exclui as pastas de código) e o resto da `.obsidian/` ignorado | Uma fonte da verdade só: documentação no repositório, Obsidian como forma de ler e navegar |
| 2026-12-24 | Casa | Quadro ContosoPizza no Trello (um card por fase) e protótipo no Figma (5 telas mobile + painel do atendente). **Passo 2.3 concluído** (commit `b466aaf`). Prompt de início de sessão salvo no projeto "c#" do Claude | `.sln` x `.csproj`; fim de linha CRLF x LF; memória do projeto fica no repositório, não na conversa |
| 2026-12-24 | Casa | Cofre aberto no Obsidian. **Passo 2.2 concluído**: SqlServer removido, Npgsql 10.0.4, EF Design e OpenAPI 10.0.16 (commit `7232972`). Conversa sobre EF Core x Dapper (anotado em `conceitos.md` e no extra X.1) | Pacotes de nível superior x transitivos; quais pacotes acompanham a versão do .NET; ORM completo x micro-ORM |
