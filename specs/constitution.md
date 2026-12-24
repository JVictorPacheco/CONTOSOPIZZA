# Constituição do ContosoPizza

> Regras que **nunca** quebramos. Se uma decisão do `plan.md` ou uma tarefa do roteiro entrar em conflito com este arquivo, este arquivo vence.
> Mudar uma regra daqui exige uma decisão explícita do João, registrada no histórico no fim do arquivo.

Ratificada em: 2026-12-23

---

## I. Como estudamos

1. **O João entende cada linha que entra no projeto.** O Claude mostra o código no chat e explica o **porquê** de cada parte, como numa aula, sem supor conhecimento prévio. O João **digita** (ou cola) o código, roda o build e mostra o resultado. Nada entra sem passar por ele.
2. **Um passo de cada vez.** Cada passo tem objetivo, conceito, código, verificação e o que foi aprendido. Só se avança depois que o passo atual compila e foi entendido.
3. **A documentação oficial é a fonte de verdade.** Toda decisão técnica é conferida na documentação da Microsoft (Microsoft Learn) ou na documentação oficial da ferramenta (Supabase, Npgsql, MediatR...) antes de ser aplicada. Opinião de blog não decide nada sozinha.
4. **Spec antes de código.** Funcionalidade nova primeiro aparece no `spec.md` (o quê e por quê), depois no `plan.md` (como) e só então vira tarefa no roteiro.
5. **O roteiro é a memória.** Ao fim de cada sessão, o `ROTEIRO-CORRECAO.md` diz onde paramos, o estado atual e o que foi aprendido.

## II. Segurança

6. **Nenhum segredo no Git.** Senha, connection string com senha, token e chave ficam em *user-secrets* (desenvolvimento) ou variável de ambiente/cofre (nuvem). Nunca no `appsettings*.json`, no código ou em commit.
7. **Validar no servidor sempre.** A API valida toda entrada, mesmo que o front também valide.

## III. Tecnologia e arquitetura

8. **.NET 10 (LTS)**, fixado pelo `global.json`. Pacotes ligados ao .NET (EF Core, ASP.NET Core, `Microsoft.Extensions.*`, Npgsql do EF) sempre na versão 10.
9. **Clean Architecture com a regra de dependência:** `WebApi → Infrastructure → Application → Domain`. O **Domain não depende de ninguém** (nem de EF Core, nem de MediatR, nem de ASP.NET).
10. **Regra de negócio mora no Domain.** Entidades protegem o próprio estado (setters privados, métodos com nome de negócio). Controller não decide regra.
11. **Banco oficial: Supabase (PostgreSQL).** Testes **nunca** usam o Supabase; usam um PostgreSQL descartável (Testcontainers).

## IV. Qualidade de código e design

14. **Conceito a serviço do problema.** Clean Code, SOLID e Clean Architecture valem em todo o código. Padrões de projeto e DDD tático (value objects, agregados, eventos) entram onde resolvem um problema real, e o motivo fica registrado no `plan.md` ou no passo do roteiro. Nada de padrão "porque é bonito" (KISS e YAGNI).
15. **Todo passo diz o que pratica.** Cada passo do roteiro informa os conceitos envolvidos, seguindo o mapa de [`conceitos.md`](conceitos.md).

## V. Git

16. **A `main` só recebe código por Pull Request.** Trabalho sempre em branch.
17. **Antes de todo commit, ler o `git status`** e adicionar arquivos específicos (nunca `git add .` às cegas).

---

## Histórico de mudanças

| Data | Mudança | Motivo |
|---|---|---|
| 2026-12-23 | Criação | Definição do projeto em Spec Driven Development |
| 2026-12-23 | Seção IV (regras 14 e 15): qualidade de código e design; Git passa a ser a seção V | Pedido do João: praticar Clean Code, SOLID, Clean Architecture, DDD e padrões de projeto |
