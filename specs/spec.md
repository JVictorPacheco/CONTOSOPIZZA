# Especificação do ContosoPizza (o quê e por quê)

> Este arquivo descreve o **negócio**: o problema, quem usa, o que o sistema faz e as regras. Não fala de tecnologia (isso é o `plan.md`).
> Status: rascunho aprovado em 2026-12-23. Detalhes marcados com **(a confirmar)** são decididos quando a fase correspondente começar.

---

## 1. Visão

A ContosoPizza é uma pizzaria de delivery. O sistema permite que o **cliente** monte o pedido a partir do cardápio, personalize as pizzas (tirando ou acrescentando ingredientes), escolha a forma de pagamento e acompanhe o pedido até a entrega. O **atendente** mantém o cardápio e os ingredientes e faz o pedido andar: preparo, saída e entrega.

Pagamento e entrega são **simulados**: não há cobrança real nem motoboy real, mas as regras e os estados são os de uma pizzaria de verdade.

## 2. Quem usa (perfis)

| Perfil | O que faz |
|---|---|
| **Cliente** | Vê o cardápio, mantém o próprio cadastro e endereços, faz pedidos, cancela enquanto ainda não começou o preparo, acompanha o status |
| **Atendente** | Mantém sabores, preços e ingredientes; vê todos os pedidos; avança o status; confirma pagamentos; cancela quando necessário |

> A separação de perfis é garantida por autenticação (JWT) na fase final. Até lá, a API funciona sem login.

## 3. Glossário

| Termo | Significado |
|---|---|
| **Sabor** | Item do cardápio (ex.: Margherita). Tem descrição, tipo de massa, ingredientes padrão e preço por tamanho |
| **Tamanho** | Pequena, Média, Grande ou Família. Define o preço do sabor no pedido |
| **Ingrediente** | Componente de uma pizza (ex.: mussarela, manjericão). Tem preço de **adicional** |
| **Ingredientes padrão** | Os ingredientes que já vêm no sabor |
| **Adicional** | Ingrediente acrescentado pelo cliente; soma o preço de adicional |
| **Removido** | Ingrediente padrão que o cliente pediu para tirar; não dá desconto |
| **Item do pedido** | Um sabor, num tamanho, com quantidade, adicionais, removidos e observação |
| **Status do pedido** | Etapa em que o pedido está (seção 5.6) |

## 4. Funcionalidades

### 4.1 Cardápio (sabores)
- **Atendente** cadastra, edita, ativa e desativa sabores.
- **Cliente** lista apenas sabores **ativos** e vê os detalhes (ingredientes padrão e preços).
- Desativar não apaga: o sabor some do cardápio, mas os pedidos antigos continuam mostrando o que foi pedido.

### 4.2 Ingredientes
- **Atendente** cadastra, edita e marca ingredientes como disponíveis ou indisponíveis.
- Cada sabor tem uma lista de **ingredientes padrão**.

### 4.3 Clientes
- Cadastro com nome, e-mail e telefone.
- Um ou mais **endereços de entrega**, com um marcado como principal.

### 4.4 Pedidos
- O cliente monta o pedido com um ou mais itens: escolhe o sabor, o tamanho, a quantidade, os adicionais, os removidos e uma observação ("bem passada").
- Escolhe o endereço de entrega e a forma de pagamento.
- Acompanha o status e o histórico (quando mudou para cada etapa).

### 4.5 Pagamento (simulado)
- Formas: **Pix**, **Cartão** ou **Dinheiro**.
- Pix e Cartão começam como **Pendente** e passam a **Pago** quando o pagamento é confirmado (simulação).
- Dinheiro é pago na entrega; o cliente pode informar **troco para** quanto.

### 4.6 Entrega (simulada)
- O pedido avança por etapas, sempre pela API (seção 5.6).

## 5. Regras de negócio

### 5.1 Sabor
1. Nome obrigatório (até 100 caracteres) e **único** no cardápio.
2. Descrição obrigatória (até 500 caracteres).
3. Tipo de massa obrigatório. **(a confirmar: manter os valores atuais Crispy/Chewy/Bready ou traduzir, ex.: Fina, Tradicional, Pan)**
4. Preço por tamanho: cada sabor tem preço para pelo menos um tamanho, e todo preço é **maior que zero**.
5. Tem pelo menos um ingrediente padrão.
6. Só sabores **ativos** podem ser pedidos.

### 5.2 Ingrediente
1. Nome obrigatório e **único**.
2. Preço de adicional **maior ou igual a zero**.
3. Ingrediente **indisponível** não pode ser escolhido como adicional.

### 5.3 Cliente
1. Nome obrigatório; e-mail obrigatório, válido e **único**; telefone obrigatório.
2. Pelo menos um endereço para poder fazer pedido; exatamente um endereço **principal**.

### 5.4 Item do pedido
1. Quantidade entre 1 e 20. **(a confirmar o limite)**
2. O tamanho precisa ter preço no sabor escolhido.
3. **Removido** só pode ser um ingrediente padrão do sabor.
4. **Adicional** precisa estar disponível e não pode ser um ingrediente padrão (para repetir um padrão, por exemplo "dobro de queijo", **(a confirmar)**).
5. Preço do item = (preço do sabor no tamanho + soma dos adicionais) × quantidade. Removidos não descontam.

### 5.5 Pedido
1. Tem pelo menos um item.
2. Pertence a um cliente e usa um endereço desse cliente.
3. **Total** = soma dos itens + taxa de entrega. **(a confirmar: taxa fixa configurável ou sem taxa)**
4. Os **preços ficam congelados** no momento do pedido: se o cardápio mudar depois, o pedido não muda.
5. Pagamento em dinheiro com troco: o valor do troco precisa ser maior que o total.

### 5.6 Status do pedido

```text
Recebido ──▶ EmPreparo ──▶ SaiuParaEntrega ──▶ Entregue
   │             │
   └──▶ Cancelado ◀┘  (só o atendente cancela em EmPreparo)
```

1. Todo pedido nasce **Recebido**.
2. Só são permitidas as transições do desenho; qualquer outra é recusada.
3. O **cliente** cancela apenas em **Recebido**. O **atendente** cancela em **Recebido** ou **EmPreparo**.
4. Pedido com Pix ou Cartão só passa para **EmPreparo** depois de **Pago**.
5. **Entregue** e **Cancelado** são finais.
6. Cada mudança de status é registrada com data e hora.

## 6. Fora do escopo

- Pagamento real (gateway), nota fiscal.
- Cálculo de distância, mapas, rastreamento em tempo real.
- Estoque de ingredientes.
- Cupons, promoções, programa de fidelidade.
- Notificações (e-mail, SMS, push).
- Mais de uma loja.

## 7. Histórico

| Data | Mudança |
|---|---|
| 2026-12-23 | Primeira versão: escopo completo (cardápio, ingredientes, clientes, pedidos, pagamento e entrega simulados) |
