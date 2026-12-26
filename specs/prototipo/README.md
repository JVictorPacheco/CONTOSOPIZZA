# Protótipo das telas

Desenho das telas do ContosoPizza, feito no Figma a partir da especificação. Serve de referência visual para o front-end em Angular.

- **Figma:** [ContosoPizza - Protótipo](https://www.figma.com/design/T43BYmD0UpIPMiKLGhrXrx)
- **Versão:** 1 (24/12/2026), com imagens exportadas em 26/12/2026
- **Telas:** 5 do cliente no celular (390 × 844) e 1 do atendente no computador (1440 × 900)

O Figma é a fonte do desenho. Se ele mudar, exporte as telas de novo e atualize a versão acima. Nomes, endereços e valores são exemplos.

## Cliente (celular)

| 01 · Login | 02 · Cardápio | 03 · Montar a pizza |
| :---: | :---: | :---: |
| <img src="telas/01-login.png" width="240" alt="Tela de login, com e-mail, senha, criar conta e acesso ao painel da loja"> | <img src="telas/02-cardapio.png" width="240" alt="Cardápio com busca, categorias, lista de sabores e resumo do carrinho"> | <img src="telas/03-montar-pizza.png" width="240" alt="Montagem da pizza, com tamanho, ingredientes, adicionais e quantidade"> |

| 04 · Carrinho e checkout | 05 · Acompanhar pedido |
| :---: | :---: |
| <img src="telas/04-carrinho-checkout.png" width="240" alt="Carrinho com itens, endereço, forma de pagamento e total"> | <img src="telas/05-acompanhar-pedido.png" width="240" alt="Acompanhamento do pedido, com as etapas e os horários"> |

## Atendente (computador)

**06 · Painel do atendente**

<img src="telas/06-painel-atendente.png" width="800" alt="Painel com indicadores do dia e pedidos em colunas por status">

## Base visual

Fonte: **Inter**. Valores lidos das variáveis do Figma.

| Cor | Valor | Cor suave | Valor |
| --- | --- | --- | --- |
| `cor/primaria` | `#C62828` | `cor/primaria-suave` | `#FDECEA` |
| `cor/primaria-escura` | `#8E1B1B` | `cor/neutro-suave` | `#EFEBE6` |
| `cor/sucesso` | `#2E7D32` | `cor/sucesso-suave` | `#E6F4E7` |
| `cor/alerta` | `#B26A00` | `cor/alerta-suave` | `#FFF3DD` |
| `cor/info` | `#1565C0` | `cor/info-suave` | `#E4EEFB` |
| `cor/texto` | `#1F1A17` | `cor/texto-suave` | `#6B625B` |
| `cor/fundo` | `#FAF7F2` | `cor/superficie` | `#FFFFFF` |
| `cor/borda` | `#E7E1D8` | | |

| Medida | Valores |
| --- | --- |
| Espaço | `xs` 4, `sm` 8, `md` 12, `lg` 16, `xl` 24 |
| Raio | `sm` 8, `md` 12, `pill` 999 |

**Componentes:** Botão, Chip, Status do pedido, Card de sabor, Card de pedido (atendente), Campo de texto, Checkbox, Barra inferior, Barra de status (iOS) e Ilustração de pizza.

## Ainda sem desenho

- **Cliente:** cadastro, recuperação de senha, perfil, lista de pedidos e troca de endereço.
- **Atendente:** Cardápio, Ingredientes e Clientes.
- **Estados:** carregando, erro, carrinho vazio, loja fechada e pedido cancelado.
