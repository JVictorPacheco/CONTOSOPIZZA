# Roteiro de correção do ContosoPizza

> **Como usamos este arquivo**
> - Ele é a **especificação** do trabalho: diz o que fazer, em que ordem e quando cada parte está pronta.
> - **João escreve o código.** O Claude explica o conceito, revisa e aponta o próximo passo, mas não entrega a solução pronta.
> - Ao terminar um passo, marque `[x]`, atualize **📍 Onde paramos** e anote no **Diário de sessões**.
> - Para retomar em outra conversa, diga: *"Continue o ContosoPizza pelo `ROTEIRO-CORRECAO.md`"*.

---

## 📍 Onde paramos

- **Fase:** 2 — Migrar para .NET 10
- **Passo atual:** 2.2 — Atualizar os pacotes da Microsoft para `10.*`
- **Branch:** `fix/restaurar-api` (no GitHub desde 2026-12-17; último commit `cc4858f`)
- **Próxima ação:** no **PC de casa**, sincronizar a branch (ver "Primeira vez no PC de casa" abaixo); depois preencher a tabela de pacotes (quais acompanham o .NET) e atualizar só esses com `dotnet add ... package ... --version 10.*`.

### Primeira vez no PC de casa
```powershell
cd "$HOME\Documents\Projeto c#\CONTOSOPIZZA"
git status                 # deve mostrar só global.json e desktop.ini; se aparecer .cs alterado, PARE
Remove-Item global.json    # o mesmo arquivo vem do GitHub
git fetch
git switch fix/restaurar-api
git branch -u origin/fix/restaurar-api
git pull
git log --oneline -5       # no topo: "docs: adiciona roteiro..." e logo abaixo cc4858f
dotnet --version           # 10.0.x
dotnet build               # 4 projetos net10.0 com êxito
```

---

## 🎯 Objetivo final

A API do ContosoPizza **compila, roda, grava no PostgreSQL e passa nos testes**, no .NET 10 (LTS), com o repositório limpo, e tudo isso vai para a `main` por Pull Request.

## Decisões já tomadas

| Decisão | Motivo |
|---|---|
| .NET 10 (LTS) com `global.json` (`10.0.100` + `latestFeature`) | .NET 8 e 9 saíram de suporte em 10/11/2026; o 10 tem suporte até nov/2028. O `global.json` impede o SDK 11 de ser usado por engano. |
| Trabalhar na branch `fix/restaurar-api` | A `main` não compila; nada vai para ela sem PR. |
| Corrigir um erro por vez e compilar só no fim da fase 1 | Para entender cada erro, em vez de olhar 30 mensagens de uma vez. |
| Banco: **PostgreSQL no Supabase** (decidido em 2026-12-18) | Desejo do João. O Supabase é um PostgreSQL gerenciado na nuvem, então o provider do EF Core continua sendo o **Npgsql**. Detalhes na Fase 4. |

## Ambiente

| PC | Pasta | SDKs instalados |
|---|---|---|
| Trabalho (cmrjd10) | `Documents\CSharp-DotNet\CONTOSOPIZZA` | 9.0.316, **10.0.405**, 11.0.101 |
| Casa (cmrjdn14) | `Documents\Projeto c#\CONTOSOPIZZA` | **10.0.405**, 11.0.100 |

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
- [ ] **2.2** Atualizar pacotes da Microsoft para `10.*` (EF Core, OpenAPI). Regra: pacote ligado ao .NET usa a versão do .NET; **não** usar 11.x, que exige .NET 11.
  - Tarefa: preencher a coluna "Acompanha o .NET?" e atualizar só esses, pelo terminal.

    | Pacote | Projeto | Versão hoje | Acompanha o .NET? |
    |---|---|---|---|
    | `Microsoft.EntityFrameworkCore.SqlServer` | Infrastructure | `9.*` | |
    | `Microsoft.EntityFrameworkCore.Design` | Infrastructure | `9.*` | |
    | `Microsoft.EntityFrameworkCore.Design` | WebApi | `9.0.1` | |
    | `Microsoft.AspNetCore.OpenApi` | WebApi | `9.0.16` | |
    | `MediatR` | Application | `14.1.0` | |
    | `FluentValidation.DependencyInjectionExtensions` | Application | `12.1.1` | |
    | `xunit`, `coverlet.collector`, `Microsoft.NET.Test.Sdk` | UnitTests | vários | |

  - Exemplo: `dotnet add src/ContosoPizza.Infrastructure package Microsoft.EntityFrameworkCore.SqlServer --version 10.*`
  - Conferir com `dotnet build` e `dotnet list package` (todos os `Microsoft.*` em `10.0.x`).
  - Pendência visual: no `ContosoPizza.WebApi.csproj`, o bloco do `Design` foi colado com TAB; alinhar com espaços.
- [ ] **2.3** Incluir o projeto de testes na solução (`dotnet sln add Tests/ContosoPizza.UnitTests`). Hoje ele está fora.
- [ ] **2.4** `dotnet build` com 0 erros.

---

## Fase 3 — A API de pé

**Pronto quando:** `dotnet run` sobe a API, a página do OpenAPI abre e `GET /api/pizzas` responde (mesmo que vazio).

- [ ] **3.1** Ler o `Program.cs` atual: ele voltou a ser o modelo "weatherforecast" e não registra controllers, banco nem repositórios.
- [ ] **3.2** Registrar os controllers (`AddControllers` / `MapControllers`) e remover o weatherforecast.
- [ ] **3.3** Registrar os serviços de cada camada (DbContext, repositório, MediatR, FluentValidation). Conceito: injeção de dependência e métodos de extensão `AddApplication()` / `AddInfrastructure()`.
- [ ] **3.4** OpenAPI para testar (`AddOpenApi` / `MapOpenApi`).
- [ ] **3.5** Rodar e chamar `GET /api/pizzas` pelo `ContosoPizza.http` ou pelo Bruno (pasta `ContosoPizza/`).
- [ ] **3.6** Tratador global de exceções: `IExceptionHandler` + `AddProblemDetails` convertendo `NotFoundException` em **404** e erros de validação em **400**.

---

## Fase 4 — Banco de dados

**Pronto quando:** `POST` cria uma pizza no PostgreSQL e `GET` a devolve depois de reiniciar a API.

- [ ] **4.1** Banco decidido: **Supabase** (PostgreSQL gerenciado). Hoje o projeto só referencia **SqlServer** e o `docker-compose.yml` sobe um PostgreSQL local. A branch `feat-pizza` já tinha o Npgsql. Neste passo:
  - criar o projeto no Supabase e pegar a connection string (estudar na documentação do Supabase qual usar com o EF Core: conexão direta ou pelo *pooler*, e em qual modo);
  - decidir o papel do PostgreSQL do `docker-compose.yml`: manter como banco local de desenvolvimento/testes (sem internet, sem custo) ou remover;
  - lembrar que os testes de integração (Fase 5) devem usar um banco descartável, não o Supabase.
- [ ] **4.2** Trocar o provider (pacote `Npgsql.EntityFrameworkCore.PostgreSQL` versão 10.* e `UseNpgsql`).
- [ ] **4.3** Connection string do Supabase via **user-secrets** em desenvolvimento e variável de ambiente em produção. A senha do Supabase **nunca** vai para o `appsettings.json` nem para o Git.
- [ ] **4.4** Persistência: hoje o `SaveChangesAsync` do repositório está comentado, então nada é gravado. Decidir onde salvar (no repositório ou num Unit of Work) e implementar.
- [ ] **4.5** As migrations foram apagadas. Criar a migration inicial (`dotnet ef migrations add Inicial`) e aplicar (`dotnet ef database update`).
- [ ] **4.6** `docker compose up -d postgres`, rodar a API e testar criar, listar, atualizar e excluir.

---

## Fase 5 — Testes

**Pronto quando:** `dotnet test` passa.

- [ ] **5.1** Rodar os testes que existem e ler os resultados.
- [ ] **5.2** Ver o que a branch `fix-pizza` tinha de testes e trazer o que fizer sentido.
- [ ] **5.3** Pelo menos um teste por regra de negócio da pizza.

---

## Fase 6 — Repositório limpo e entrega

**Pronto quando:** PR aberto, revisado e com merge na `main`.

- [x] **6.1** `desktop.ini` no `.gitignore` e os 21 que tinham entrado no commit `c437d11` removidos do Git com `git rm --cached "*desktop.ini"` (commit `a5a4e9d`). ✅ 2026-12-17
  - **Aprendido:** `.gitignore` só impede rastrear arquivos novos; o que já está no Git sai com `git rm --cached` (continua no disco). Ler o `git status` antes de todo commit.
- [ ] **6.2** Os 55 arquivos de `bin/` e `obj/` foram commitados **antes** da regra existir, e o `.gitignore` não vale para o que já está no Git. Tirá-los com `git rm -r --cached`, sem apagar do disco.
- [ ] **6.3** Os `desktop.ini` dentro de `.git/refs` (criados pelo Windows na pasta Documentos) geram os avisos `ignoring broken ref`. Remover esses arquivos.
- [ ] **6.4** Commits pequenos, com mensagens claras (ex.: `fix: corrige construtor do NotFoundException`).
- [x] **6.5a** `git push -u origin fix/restaurar-api` ✅ 2026-12-17
- [ ] **6.5b** Abrir o Pull Request (só no fim, com a API rodando e testada).
- [ ] **6.6** Sincronizar o PC de casa (`git fetch` + `git switch fix/restaurar-api`).

---

## 📓 Diário de sessões

| Data | PC | O que foi feito | Aprendizado |
|---|---|---|---|
| 2026-12 (antes) | Casa | Branch criada, `global.json` explicado e criado | Para que serve o `global.json` e o `rollForward` |
| 2026-12-16 | Trabalho | `global.json` criado; SDK 10.0.405 instalado; roteiro criado; passos 1.1, 1.2, 1.3 e 1.5 concluídos; build com 0 erros; branch enviada ao GitHub; `desktop.ini` fora do Git | O `global.json` bloqueia em vez de usar outro SDK; `: base(...)` vem antes do corpo do construtor |
| 2026-12-18 | Trabalho | Passo 1.4: `.csproj` duplicado removido. **Fase 1 concluída**. Passo 2.1: projetos em `net10.0`. Decidido usar Supabase. Roteiro movido de `docs/` para a raiz, para ir ao Git | Projeto de destino x de inicialização no `dotnet ef`; OpenAPI nativo x Swashbuckle |
