# Estoque — Mapa da Área

> A área que cuida do que **temos guardado e como não perder dinheiro com ele**. Contagem, perdas, validade e priorização de itens. A IA usa isto para conferir divergências, sugerir ações e explicar decisões de estoque.

## Estrutura

```
estoque/
├── MAPA.md
├── inventario.md    ← Como contamos o estoque (geral e cíclica)
├── perdas.md        ← Tipos de perda, metas e como registrar
├── validade.md      ← Regra PVPS, checagem e retirada de vencidos
└── curva-abc.md     ← Priorização de itens por giro/faturamento
```

## O que tem em cada lugar

| Arquivo | O que você encontra |
|---------|---------------------|
| `inventario.md` | Diferença entre inventário geral e contagem cíclica, frequência, como contar e tratar divergência |
| `perdas.md` | Tipos de perda, metas aceitáveis por categoria, como registrar e analisar causas |
| `validade.md` | Regra PVPS, rotina de checagem, faixas de ação por validade e retirada de vencidos |
| `curva-abc.md` | O que é curva ABC, como classificar e o que fazer com cada classe |

## Responsável

Encarregado de estoque executa contagens e registra perdas; o gerente da loja valida divergências e aprova ajustes no ERP. Ajustes acima do limite seguem alçada em `empresa/contexto/regras-operacionais.md`.

---

*Atualizado: julho 2026*
