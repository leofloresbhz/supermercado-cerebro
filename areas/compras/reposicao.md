# Compras — Reposição

> A rotina de manter a gôndola cheia e o pedido de compra nascendo na hora certa. A IA usa isto para orientar a reposição e transformar giro em pedido.

> ⚠️ Exemplo fictício. Ajuste ao seu mercado.

---

## Rotina de reposição de FLV

Hortifruti é o mais sensível — repõe **2x por dia** para não ficar murcho nem vazio:

| Horário | Ação |
|---------|------|
| **Abertura (7h)** | Montar as bancas com a entrega da madrugada, tirar o que passou |
| **Meio da tarde (15h)** | Reforçar bancas, remontar visual, retirar avariado antes do pico da noite |

> FLV bonito vende sozinho. Banca cheia e organizada é o cartão de visita da loja.

---

## Regra PVPS (Primeiro que Vence, Primeiro que Sai)

Ao repor, o produto de **validade mais próxima vai para a frente**; o novo, para trás. Assim o cliente pega primeiro o que vence antes e a loja evita perda. Vale para frios, laticínios, padaria e mercearia com data. Ver `areas/estoque/validade.md`.

---

## Reposição de gôndola por giro

Não repor tudo igual — repor pelo **giro** (o quanto sai):

- **Alto giro** (arroz, leite, refri, pão): conferir e repor **todo dia**.
- **Médio giro** (enlatados, biscoito, limpeza): 2–3x por semana.
- **Baixo giro** (temperos especiais, importados): 1x por semana.

Regra da gôndola: **nível dos olhos** para o que dá mais margem e gira bem; itens âncora sempre visíveis.

---

## Como o pedido de compra nasce do giro

O pedido não é chute — ele sai da conta entre o que vende e o que resta:

```
Pedido = (venda média × dias de cobertura) − estoque atual + estoque de segurança
```

Fluxo prático:
1. Ver o **giro** do item (quanto saiu na semana).
2. Ver o **estoque atual** na loja.
3. Se bateu o **ponto de pedido**, dispara a compra — ver `areas/compras/ruptura-estoque.md`.
4. Fechar o pedido respeitando o **mínimo do fornecedor** — ver `areas/compras/fornecedores.md`.

---

*Atualizado: julho 2026*
