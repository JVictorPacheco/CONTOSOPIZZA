# 🍕 ContosoPizza — Início

> Página inicial do cofre do Obsidian do projeto. Este repositório **é** o cofre: os documentos ficam versionados no Git e sincronizados entre os PCs.

## Por onde começar

| Quero... | Abra |
|---|---|
| Saber **onde paramos** e o estado atual | [Roteiro (tarefas e memória)](ROTEIRO-CORRECAO.md) |
| Ver as **regras inegociáveis** | [Constituição](specs/constitution.md) |
| Entender **o negócio** (o quê e por quê) | [Especificação](specs/spec.md) |
| Entender **a técnica** (como) | [Plano técnico](specs/plan.md) |
| Estudar **Clean Code, SOLID, Clean Architecture, DDD e padrões** | [Mapa de conceitos](specs/conceitos.md) |

## Fluxo do Spec Driven Development

```mermaid
flowchart LR
    C[Constituição<br/>regras] --> S[Spec<br/>o quê e por quê]
    S --> P[Plano<br/>como]
    P --> R[Roteiro<br/>tarefas e memória]
    K[Conceitos] -.-> P
    K -.-> R
```

## Rotina de uma sessão de estudo

1. `git pull` (sempre ao chegar no PC).
2. Abrir o [Roteiro](ROTEIRO-CORRECAO.md) em **📍 Onde paramos**.
3. Pedir ao Claude: *"Continue o ContosoPizza pelo `ROTEIRO-CORRECAO.md`"*.
4. Ao terminar: marcar os passos, atualizar o diário, `git add` (arquivos específicos), `git commit`, `git push`.

## Como abrir este cofre no Obsidian

1. Obsidian → **Abrir pasta como cofre** → escolha a pasta do repositório (`CONTOSOPIZZA`).
2. As pastas de código (`src`, `Tests`, `bin`, `obj`...) estão em **Arquivos excluídos** (configuração em `.obsidian/app.json`, que vai para o Git). Elas podem continuar aparecendo no explorador de arquivos, mas ficam fora da busca e do grafo.
3. Os links entre notas usam o formato Markdown padrão, então funcionam igual no Obsidian e no GitHub.
