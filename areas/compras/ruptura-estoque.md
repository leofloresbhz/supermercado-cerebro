# Compras — Ruptura de Estoque

> O que fazer quando falta produto na gôndola. A IA usa isto para identificar risco de ruptura e sugerir o plano de contingência certo.

> ⚠️ Exemplo fictício. Ajuste ao seu mercado.

---

## O que é ruptura

**Ruptura** = o produto acabou na gôndola e o cliente não encontra. É a gôndola vazia (ou o item sumido do sistema) na hora da compra.

## Por que dói

- **Perde a venda** daquele item — o cliente ia levar e não levou.
- **Perde a imagem** — "aqui vive faltando", e o cliente passa a comprar no concorrente.
- **Perde a compra inteira** — se falta o básico da lista, ele fecha o carrinho em outro lugar.

---

## Itens que NUNCA podem faltar (âncoras)

São os que formam a imagem de preço e trazem o cliente. Ruptura neles é a mais cara. Ver `areas/comercial/precificacao.md`.

- Arroz 5kg, feijão 1kg, óleo de soja, açúcar, café, leite.
- Banana, tomate, batata, cebola (FLV de base).
- Pão francês (padaria própria — não pode faltar).

---

## Ponto de pedido

**Ponto de pedido** = o nível de estoque em que você já dispara a compra, antes de zerar.

```
Ponto de pedido = (venda média por dia × dias até a entrega) + estoque de segurança
```

Exemplo: vende 40 pacotes de arroz/dia, fornecedor entrega em 2 dias, segurança de 20 → pedir quando o estoque bater **100 unidades**. Ver como o pedido nasce do giro em `areas/compras/reposicao.md`.

---

## Plano de contingência

Quando o item está prestes a faltar:

1. **Acionar o fornecedor B** da categoria (ver `areas/compras/fornecedores.md`, regra dos 2).
2. **Transferência entre lojas** — se a Matriz Centro tem e a Filial Jardim zerou (ou o inverso), transfere. Ver `empresa/contexto/unidades.md`.
3. **Compra pontual no atacado** para item âncora, mesmo com margem menor — melhor vender apertado do que não vender.
4. **Registrar a ruptura** para ajustar o ponto de pedido e não repetir.

---

*Atualizado: julho 2026*
