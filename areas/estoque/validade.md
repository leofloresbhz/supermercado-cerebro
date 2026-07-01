# Validade

> Como o Supermercado Bom Preço controla validade para não perder produto. A IA usa isto para orientar a rotina de checagem, sugerir ação de queima e reforçar a retirada de vencidos.

> ⚠️ Exemplo fictício. Ajuste ao seu mercado.

---

## Regra PVPS

**Primeiro que Vence, Primeiro que Sai.** Ao repor, o produto mais **novo** vai atrás e o mais **próximo do vencimento** fica na frente, na mão do cliente.

> Não confundir com PEPS (primeiro que entra). O que manda é a **data de validade**, não a data de chegada.

## Rotina de checagem

| Frequência | O que checar |
|------------|--------------|
| **Diária** | Perecíveis: FLV, padaria, frios, laticínios, açougue |
| **Semanal** | Mercearia e itens de giro médio |
| **Mensal** | Seco de baixo giro, enlatados, limpeza |

Encarregado de estoque confere e registra o que entrar em faixa de ação.

## Faixas de ação por validade

Quanto da validade ainda resta define o que fazer:

| Validade restante | Ação |
|-------------------|------|
| > 30% | Vende normal, seguindo PVPS |
| **≤ 30%** | **Ação de queima**: desconto/etiqueta "última chamada" (ver `areas/comercial/promocoes.md`) |
| Vencido | **Retirada imediata** da gôndola e baixa como perda (ver `perdas.md`) |

> A queima a ≤ 30% evita virar vencimento. É melhor vender com margem menor do que jogar fora.

## Retirada de vencidos

Produto vencido sai da venda **na hora** em que for identificado — nunca "amanhã". Vai para descarte, é registrado como perda por vencimento e o caso segue as `empresa/contexto/regras-operacionais.md`.

---

*Atualizado: julho 2026*
