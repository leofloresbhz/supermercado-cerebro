# Sistemas

> O que faz a loja funcionar por dentro: PDV, ERP, balança e apps. A IA usa isto para saber de onde vêm os dados.

> ⚠️ Nomes de sistemas fictícios/genéricos. Ajuste para os seus.

---

## Sistemas em uso

| Sistema | Função | Quem usa | Onde ficam os dados |
|---------|--------|----------|---------------------|
| PDV Frente de Caixa | Registro de vendas nos caixas | Operadores | Exporta CSV de vendas diário |
| Bomsoft (ERP de retaguarda) | Estoque, compras, financeiro, cadastro | Gerência, compras, financeiro | Base central (relatórios em CSV/planilha) |
| Balança Etiquetadora | Pesagem de FLV/açougue e etiqueta | Repositores, açougue | Integra com ERP via código de produto |
| App de Encarte | Monta e publica o encarte | Marketing | Exporta PDF e imagem |
| Planilha de Metas | Metas e acompanhamento | Diretoria, gerência | Google Sheets |

---

## Fluxo dos dados (simplificado)

```
Venda no caixa (PDV)  →  CSV diário  →  ERP consolida  →  Relatórios
Pedido de compra (ERP) → Fornecedor → Entrega → Conferência → Estoque atualizado
```

---

## Exportações que a IA costuma usar

| Arquivo | De onde sai | Usado em |
|---------|-------------|----------|
| `vendas-YYYY-MM-DD.csv` | PDV | Fechamento de caixa, curva ABC, indicadores |
| `estoque-atual.csv` | ERP | Ruptura, validade, inventário |
| `contas-a-pagar.csv` | ERP | Fluxo de caixa, contas a pagar |

> Coloque os arquivos de dados exportados numa pasta `dados/` (ignorada pelo Git se contiverem informação sensível — ver `.gitignore`).

---

*Atualizado: julho 2026*
