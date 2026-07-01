# Compras — Mapa da Área

> A área que garante **produto na gôndola pelo melhor custo**. Fornecedores, negociação, ruptura e reposição. A IA usa isto para conferir condições de compra e resolver falta de produto.

## Estrutura

```
compras/
├── MAPA.md
├── fornecedores.md      ← Operação de compra por fornecedor e como avaliá-los
├── negociacoes.md       ← Como negociar bonificação, prazo, verba e brindes
├── ruptura-estoque.md   ← O que fazer quando falta produto na gôndola
└── reposicao.md         ← Rotina de reposição e como nasce o pedido de compra
```

## O que tem em cada lugar

| Arquivo | O que você encontra |
|---------|---------------------|
| `fornecedores.md` | Fornecedores por categoria, condições de compra, como avaliar e regra de 2+ opções |
| `negociacoes.md` | Alavancas de negociação, calendário e como registrar acordos fechados |
| `ruptura-estoque.md` | Conceito de ruptura, itens âncora, ponto de pedido, plano de contingência |
| `reposicao.md` | Rotina de reposição de FLV e gôndola, regra PVPS, ligação giro → pedido |

## Responsável

**Comprador** conduz as compras e negociações das duas lojas. Aprova pedidos dentro da alçada; acima do limite, ou margem/prazo fora do padrão, a diretoria valida. Ver alçadas em `empresa/contexto/regras-operacionais.md`.

Complementa o panorama de fornecedores em `empresa/contexto/fornecedores.md` (visão geral) — aqui fica a **operação** de compra.

---

*Atualizado: julho 2026*
