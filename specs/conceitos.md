# Conceitos praticados no ContosoPizza

> Mapa de estudo: **qual conceito**, **onde ele aparece no projeto** e **em que fase** você pratica.
> Regra de ouro (constituição, regra 14): conceito a serviço do problema. SOLID e Clean Code valem **sempre**; padrões de projeto e DDD tático entram **onde resolvem um problema real**, com o motivo escrito.

---

## 1. Clean Code (sempre)

| Prática | No projeto | Como verificar |
|---|---|---|
| **Nomes que revelam a intenção**, na linguagem do negócio | `Pedido.IniciarPreparo()`, e não `Pedido.SetStatus(2)` | Ler o método em voz alta faz sentido para o dono da pizzaria |
| **Sem números e textos mágicos** | `Tamanho` vira enum, em vez da lista `"Pequena", "Média"...` repetida dentro da `Pizza` | Nenhum texto de regra repetido em dois lugares |
| **Sem duplicação (DRY)** | Hoje as validações da `Pizza` estão copiadas no construtor e no `Atualizar`: viram um método só | Corrigir uma regra exige mexer num lugar só |
| **Métodos pequenos, uma coisa só** | Handler orquestra; entidade decide; controller só traduz HTTP | Método com mais de ~20 linhas é sinal de alerta |
| **Guard clauses** (retorno ou exceção cedo) | `if (preco <= 0) throw new DomainException(...)` no começo do método | Sem `if` aninhado em vários níveis |
| **Comentário explica o porquê, não o quê** | Hoje o código tem muitos comentários do tipo "Chama o construtor da classe base". Ficam só os que explicam decisões | Se o comentário repete o código, apague e melhore o nome |
| **Formatação padronizada** | `.editorconfig` + Formatar Documento antes do commit | Diff sem mudanças de espaço |

## 2. SOLID (sempre)

| Princípio | O que diz | Onde aparece no ContosoPizza |
|---|---|---|
| **S** — Responsabilidade única | Uma classe, um motivo para mudar | Controller (HTTP), handler (caso de uso), entidade (regras), repositório (persistência), validator (formato da entrada): cada um num arquivo |
| **O** — Aberto/fechado | Estender sem alterar o que funciona | Novas formas de pagamento ou de taxa de entrega entram como **novas classes** (Strategy), sem mexer no `Pedido` |
| **L** — Substituição de Liskov | Implementações intercambiáveis sem surpresa | O repositório falso dos testes e o repositório EF Core cumprem o mesmo contrato `IPizzaRepository` |
| **I** — Segregação de interfaces | Interfaces pequenas e específicas | `IUnitOfWork` separado dos repositórios; um repositório por agregado, não um "repositório genérico de tudo" |
| **D** — Inversão de dependência | Depender de abstrações, não de implementações | Domain/Application definem `IPizzaRepository` e `IUnitOfWork`; a Infrastructure implementa; o DI do ASP.NET Core liga as duas pontas |

## 3. Clean Architecture (sempre)

- **Regra de dependência:** `WebApi → Infrastructure → Application → Domain`. O centro (Domain) não conhece ninguém.
- **Persistence ignorance:** entidades não sabem que existe EF Core (sem atributos do EF no Domain; o mapeamento fica em `Configurations/` na Infrastructure).
- **Casos de uso explícitos:** cada comando ou consulta do CQRS é um caso de uso com nome de negócio (`CriarPedidoCommand`).
- **Como verificar:** o `.csproj` do Domain não tem nenhum `PackageReference` nem `ProjectReference`. A partir da Fase 5, um **teste de arquitetura** garante isso automaticamente.

## 4. DDD — Domain-Driven Design

A documentação da Microsoft é clara: os padrões táticos de DDD valem para partes com **regras de negócio significativas**; partes que são basicamente CRUD podem ser simples. A pizzaria tem as duas, e essa comparação é uma lição.

| Conceito | Onde aplicar | Onde **não** exagerar |
|---|---|---|
| **Linguagem ubíqua** | Termos do `spec.md` (Sabor, Adicional, Removido, Status) usados igual no código, nas rotas e nos testes | — |
| **Entidade rica** (dados + comportamento) | `Pedido`, `Sabor`, `Cliente` com métodos de negócio e setters privados | — |
| **Value Object** (sem identidade, imutável, comparado pelo valor) | `Endereco` do cliente e do pedido; `Dinheiro` (valor ≥ 0, duas casas) **(a confirmar na Fase 7/8)** | Não transformar todo `string` em Value Object |
| **Agregado e raiz de agregado** | `Pedido` é raiz; `ItemPedido` só muda através do `Pedido` (`pedido.AdicionarItem(...)`), garantindo o total e as regras | `Ingrediente` é um agregado simples, de uma entidade só |
| **Referência entre agregados por Id** | `Pedido` guarda `ClienteId`, não o objeto `Cliente` inteiro | — |
| **Invariantes no domínio** | Transições de status, troco maior que o total, pelo menos um item | — |
| **Domain Events** | Opcional: `PedidoStatusAlterado` para registrar o histórico **(decidir na Fase 8)** | Não criar eventos sem consumidor |

## 5. Padrões de projeto

| Padrão | Tipo | Onde | Por quê |
|---|---|---|---|
| **Repository** | Acesso a dados | `IPizzaRepository` e um por agregado | Isola o EF Core do resto |
| **Unit of Work** | Acesso a dados | `IUnitOfWork` (o `DbContext`) | Grava tudo de um caso de uso numa transação |
| **Mediator** | Comportamental | MediatR (`ISender`) | Controller não conhece os handlers |
| **CQRS** | Arquitetural | Commands (alteram) x Queries (leem) | Separa intenções; consultas podem ser otimizadas |
| **Pipeline / Decorator** | Estrutural | `ValidationBehaviour` do MediatR | Validação em um lugar só, antes de todo handler |
| **Factory Method** | Criacional | `Pedido.Criar(...)`, construtores protegidos | Garante que o objeto nasce válido |
| **State** (máquina de estados) | Comportamental | Transições do `StatusPedido` dentro do `Pedido` | Regras de "pode ou não pode mudar" em um lugar só |
| **Strategy** | Comportamental | Cálculo da taxa de entrega e regras por forma de pagamento | Trocar o comportamento sem `if`/`switch` espalhado (princípio O) |
| **Options** | Configuração | Valor da taxa de entrega e limites em `appsettings` com classe tipada | Configuração tipada e validada |
| **Dependency Injection** | Estrutural | Contêiner do ASP.NET Core | Implementação do princípio D |
| **Test Data Builder** | Testes | `PedidoBuilder` para montar cenários | Testes curtos e legíveis |

### 5.1 Acesso a dados: EF Core x Dapper

> Analogia: **EF Core é carro automático, Dapper é carro manual.**

| | EF Core (ORM completo) | Dapper (micro-ORM) |
|---|---|---|
| Como funciona | Você escreve LINQ; ele gera o SQL | Você escreve o SQL; ele só transforma o resultado em objetos |
| Produtividade | Alta (CRUD quase sem SQL) | Menor (todo SQL na mão) |
| Controle do SQL | Menor (pode gerar SQL ruim se descuidar) | Total |
| Desempenho | Bom (melhorou muito nas últimas versões) | Muito alto, perto do ADO.NET puro |
| Migrations | Sim | Não |
| Salvar mudanças | Automático: change tracking + `SaveChanges` (Unit of Work) | Manual: cada `INSERT`/`UPDATE` |
| Troca de banco | Fácil (troca o provider: foi o passo 2.2) | Difícil (SQL com dialeto do banco) |
| SQL injection | Parametriza sozinho | Seguro **só** com parâmetros (`@Preco`); nunca concatenar texto |

- **EF Core quando:** há regras de negócio e muitas escritas, você quer migrations e produtividade.
- **Dapper quando:** consultas pesadas (relatórios, joins complexos), desempenho extremo, banco legado que você não controla.
- **Os dois juntos (comum com CQRS):** Commands com EF Core, Queries com Dapper.
- **No ContosoPizza:** só EF Core (regra 14, KISS/YAGNI: uma pizzaria não tem consulta pesada que justifique duas ferramentas). Quando precisar de SQL direto, o próprio EF Core tem `FromSql` e `SqlQuery`. Dapper fica como exercício extra (X.1 no roteiro).

## 6. Em que fase cada conceito aparece

| Fase | Conceitos praticados |
|---|---|
| 3 — Fundação da API | DI e princípio D, separação de responsabilidades (S), Pipeline (ValidationBehaviour), tratamento de erros centralizado |
| 4 — Supabase | Repository, Unit of Work, persistence ignorance, Options/configuração segura |
| 5 — Cardápio | Clean Code na `Pizza`/`Sabor` (enum, DRY, guard clauses), entidade rica, CQRS + Mediator, testes de unidade e de arquitetura |
| 6 — Ingredientes | Agregado simples x relação muitos-para-muitos, linguagem ubíqua |
| 7 — Clientes | Value Object (`Endereco`), invariantes ("exatamente um principal") |
| 8 — Pedidos | Raiz de agregado, State, Strategy, Factory Method, (Domain Events), Test Data Builder |
| 9 — JWT | Separação de responsabilidades (autorização fora do domínio) |
| 10 — Entrega | Automação (CI) como garantia das regras da constituição |

## 7. Leituras oficiais

- [Microsoft Learn — Architectural principles (SoC, encapsulamento, inversão de dependência, dependências explícitas, responsabilidade única, persistence ignorance)](https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/architectural-principles)
- [Microsoft Learn — Common web application architectures (Clean Architecture)](https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)
- [Microsoft Learn — Use SOLID principles and Dependency Injection](https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-application-layer-web-api-design)
- [Microsoft Learn — Design a DDD-oriented microservice](https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice)
- [Microsoft Learn — Design a microservice domain model (entidade, value object, agregado)](https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)
- [Microsoft Learn — Seedwork (classes base, IRepository, IUnitOfWork)](https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/seedwork-domain-model-base-classes-interfaces)
- [Microsoft Learn — Dependency injection in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/dependency-injection)
- [Microsoft Learn — Options pattern in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/configuration/options)
- [Microsoft Learn — Entity Framework Core (visão geral)](https://learn.microsoft.com/ef/core/)
- [Microsoft Learn — Consultas SQL no EF Core (`FromSql`, `SqlQuery`)](https://learn.microsoft.com/ef/core/querying/sql-queries)

## 8. Histórico

| Data | Mudança |
|---|---|
| 2026-12-23 | Primeira versão: Clean Code, SOLID, Clean Architecture, DDD e padrões de projeto, com mapa por fase |
| 2026-12-24 | Seção 5.1: EF Core x Dapper |
