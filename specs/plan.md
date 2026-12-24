# Plano técnico do ContosoPizza (como)

> Como o `spec.md` vai virar código. Cada decisão tem o **motivo**. Nenhuma decisão aqui pode contrariar a `constitution.md`.
> Status: aprovado em 2026-12-23. Itens em **Decisões em aberto** são resolvidos na fase indicada.

---

## 1. Stack

| Item | Escolha | Motivo |
|---|---|---|
| Plataforma | .NET 10 (LTS), SDK fixado no `global.json` | Suporte até nov/2028 (constituição, regra 8) |
| API | ASP.NET Core com **Controllers** | Já existe no projeto e é o que mais aparece em empresas. Minimal APIs ficam como estudo à parte |
| Application | **CQRS com MediatR** (comandos, consultas e handlers) + **FluentValidation** | Escolha do João: padrão muito pedido em vagas, e a estrutura já existe (`ValidationBehaviour`). O MediatR v13+ tem licença dupla; a edição Community é gratuita para estudo e empresas com menos de US$ 5 milhões de faturamento |
| ORM | EF Core 10 | Padrão da Microsoft para .NET |
| Banco | **Supabase** (PostgreSQL) com o provider `Npgsql.EntityFrameworkCore.PostgreSQL` 10.* | Decisão do João (2026-12-18) |
| Documentação da API | OpenAPI nativo (`Microsoft.AspNetCore.OpenApi`) + **Scalar** como interface | Desde o .NET 9 o modelo usa o OpenAPI nativo; o Swashbuckle deixou de ser o padrão |
| Testes | xUnit + `Microsoft.AspNetCore.Mvc.Testing` + **Testcontainers** (`Testcontainers.PostgreSql`) | Unitário + integração com banco real (descartável) |
| Autenticação (fase final) | JWT Bearer, tokens de desenvolvimento com `dotnet user-jwts` | Perfis Cliente e Atendente |
| Entrega | Docker, GitHub Actions, deploy na nuvem, front Blazor | Escolha do João |

## 2. Arquitetura

```text
ContosoPizza.WebApi          → Controllers, Program.cs, tratamento de erros, autenticação
   ↓ referencia
ContosoPizza.Infrastructure  → EF Core, DbContext, configurações, repositórios, migrations
   ↓ referencia
ContosoPizza.Application     → Commands, Queries, Handlers, Validators, DTOs, interfaces de serviços
   ↓ referencia
ContosoPizza.Domain          → Entidades, enums, regras de negócio, interfaces de repositório, exceções de domínio
```

- **Domain** não referencia nenhum pacote externo.
- **Controllers** só recebem a requisição, enviam um comando ou consulta pelo `IMediator` (`ISender`) e devolvem a resposta. Nenhuma regra no controller.
- Cada camada expõe um método de extensão para o DI: `AddApplication()` e `AddInfrastructure(configuration)`, chamados no `Program.cs`.

### Organização por funcionalidade (Application)

```text
Application/
  Common/        → Behaviours (validação), Exceptions, interfaces (IUnitOfWork...)
  Features/
    Sabores/     → Commands/ (CriarSabor, AtualizarSabor, DesativarSabor...), Queries/ (ListarSabores, ObterSabor), DTOs/
    Ingredientes/
    Clientes/
    Pedidos/
```

## 3. Modelo de domínio (alvo)

| Entidade | Principais dados | Comportamento (métodos) |
|---|---|---|
| `Sabor` (hoje `Pizza`) | Nome, Descrição, TipoMassa, Ativo, PreçosPorTamanho, IngredientesPadrão | Criar, Atualizar, DefinirPreço, Ativar, Desativar |
| `Ingrediente` | Nome, PreçoAdicional, Disponível | Criar, Atualizar, TornarIndisponível |
| `Cliente` | Nome, Email, Telefone, Endereços | AdicionarEndereço, DefinirPrincipal |
| `Pedido` | Cliente, Endereço (cópia), Itens, Pagamento, Status, Histórico, Total | AdicionarItem, ConfirmarPagamento, IniciarPreparo, Despachar, Entregar, Cancelar |
| `ItemPedido` | Sabor (cópia do nome), Tamanho, PreçoUnitário (congelado), Quantidade, Adicionais, Removidos, Observação | Calcular subtotal |
| Enums | `Tamanho`, `TipoMassa`, `StatusPedido`, `FormaPagamento`, `StatusPagamento` | — |

- O nome **`Pizza` vira `Sabor`** quando a fase do cardápio começar (decisão em aberto 1).
- `Tamanho` deixa de ser texto livre com lista fixa e vira **enum**.
- As transições de status ficam **dentro** da entidade `Pedido` (máquina de estados no domínio), com testes para cada transição permitida e proibida.

### Conceitos aplicados ao modelo

O mapa completo está em [`conceitos.md`](conceitos.md). No domínio, em resumo:
- **Agregados:** `Pedido` (raiz) com `ItemPedido`; `Cliente` com seus endereços; `Sabor`; `Ingrediente`. Entre agregados, referência **por Id**.
- **Value Objects** candidatos: `Endereco` e `Dinheiro` (confirmar nas Fases 7 e 8).
- **State:** transições de `StatusPedido` dentro do `Pedido`. **Strategy:** taxa de entrega e regras por forma de pagamento.
- O cardápio e os ingredientes são quase CRUD: entidades ricas, mas sem padrões extras. O `Pedido` concentra o DDD tático. A diferença entre os dois é proposital.

## 4. Erros e respostas HTTP

Tratador global com `IExceptionHandler` + `AddProblemDetails`. Todo erro sai no formato **ProblemDetails**.

| Situação | Exceção | HTTP |
|---|---|---|
| Dados de entrada inválidos (FluentValidation) | `ValidationException` | **400** com a lista de erros por campo |
| Regra de negócio violada (no domínio) | `DomainException` (nova, no Domain) | **400** "Regra de negócio violada" |
| Recurso não existe | `NotFoundException` (já existe) | **404** |
| Conflito (nome duplicado, transição de status inválida) | `ConflictException` (nova) | **409** |
| Erro inesperado | qualquer outra | **500** sem detalhes internos |

> Hoje a entidade lança `ArgumentException`. Ela passa a lançar `DomainException`.

## 5. Persistência

- **Unit of Work:** os repositórios só adicionam e alteram; quem grava é o handler, chamando `IUnitOfWork.SaveChangesAsync()` (implementado pelo `ApplicationDbContext`). Assim, um comando que mexe em várias entidades grava tudo de uma vez.
- **Migrations** na Infrastructure; projeto de inicialização: WebApi (`dotnet ef migrations add ... -p src/ContosoPizza.Infrastructure -s src/ContosoPizza.WebApi`).
- **Connection string:** `ConnectionStrings:ContosoPizza`, lida da configuração. Em desenvolvimento via *user-secrets*; na nuvem via variável de ambiente. Nada no `appsettings*.json` (constituição, regra 6).
- **Supabase:** a forma de conexão (direta ou *pooler*, e o modo) será escolhida na Fase 4, conferindo a documentação do Supabase e do Npgsql.
- O PostgreSQL do `docker-compose.yml` e o pgAdmin **saem**; o compose fica só com a API, se ainda fizer sentido.

## 6. Estratégia de testes

| Tipo | O que testa | Ferramentas |
|---|---|---|
| Unitário de domínio | Regras das entidades (preço, transições de status, validações) | xUnit |
| Unitário de handler | Orquestração dos handlers com repositórios falsos (fakes) | xUnit |
| Integração | Repositórios, mapeamento EF, endpoints de ponta a ponta | `WebApplicationFactory` + Testcontainers (PostgreSQL descartável) |

Testes **nunca** usam o Supabase (constituição, regra 11).

## 7. Entrega

| Item | Decisão |
|---|---|
| Docker | `Dockerfile` multi-stage com imagens `sdk:10.0` e `aspnet:10.0` |
| CI | GitHub Actions: `actions/setup-dotnet` lendo o `global.json`, `dotnet build` e `dotnet test` em todo push e PR |
| Deploy | Na nuvem, usando o Supabase como banco (provedor: decisão em aberto 3) |
| Front | `ContosoPizza.Web` (curso de Blazor) adaptado aos contratos desta API |

## 8. Decisões em aberto

| # | Decisão | Quando |
|---|---|---|
| 1 | Renomear `Pizza` → `Sabor` no código e nas rotas (`/api/sabores`) ou manter `Pizza` | Fase 5 |
| 2 | Valores do tipo de massa (Crispy/Chewy/Bready ou em português) | Fase 5 |
| 3 | Provedor de deploy (Azure App Service, Azure Container Apps, Render...) | Fase 10 |
| 4 | Taxa de entrega: fixa configurável ou sem taxa | Fase 8 |
| 5 | Limite de quantidade por item e "dobro de ingrediente padrão" | Fase 8 |
| 6 | Conexão com o Supabase: direta ou *pooler* | Fase 4 |

## 9. Histórico

| Data | Mudança |
|---|---|
| 2026-12-23 | Primeira versão |
| 2026-12-23 | Seção "Conceitos aplicados ao modelo" e referência ao `conceitos.md` |
