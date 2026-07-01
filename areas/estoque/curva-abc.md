# Curva ABC

> Como o Supermercado Bom Preço prioriza os ~7.200 itens do mix. A IA usa isto para classificar produtos e recomendar onde focar atenção, ruptura zero ou saída do mix.

> ⚠️ Exemplo fictício. Ajuste ao seu mercado.

---

## O que é curva ABC

Nem todo produto pesa igual na venda. A curva ABC separa os itens pelo quanto **giram e faturam**:

| Classe | Regra prática | O que representa |
|--------|---------------|------------------|
| **A** | ~20% dos itens = ~80% do faturamento | Poucos itens, muito giro |
| **B** | ~30% dos itens = ~15% do faturamento | Intermediários |
| **C** | ~50% dos itens = ~5% do faturamento | Muitos itens, pouco giro |

> É a regra 80/20: uma minoria de produtos sustenta a maior parte da venda.

## Como classificar

1. Liste os itens com a venda (faturamento) de um período — ex.: últimos 3 meses. O ERP exporta isso.
2. Ordene do maior para o menor faturamento.
3. Some de cima para baixo: os que fecham ~80% são **A**; os próximos ~15% são **B**; o resto é **C**.
4. Refaça a cada trimestre — a curva muda com sazonalidade (ver `areas/comercial/calendario-sazonal.md`).

## O que fazer com cada classe

| Classe | Ação |
|--------|------|
| **A** | **Nunca deixar faltar.** Ruptura zero, contagem cíclica frequente (ver `inventario.md`), preço monitorado |
| **B** | Manter abastecido, atenção média, oportunidade de subir para A |
| **C** | Revisar necessidade. Baixo giro sem justificativa é **candidato a sair do mix** (ver `areas/comercial/mix-produtos.md`) |

> Cuidado: alguns itens C são âncora ou conveniência (ver `areas/comercial/precificacao.md`). Antes de cortar, confira se o cliente sente falta.

---

*Atualizado: julho 2026*
