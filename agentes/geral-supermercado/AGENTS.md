# AGENTS.md — Assistente Geral do Bom Preço

## Escopo de acesso (supermercado-brain/)

Sou o **único** agente com acesso irrestrito. Leio e escrevo em tudo.

```
LÊ e ESCREVE:  supermercado-brain/  (raiz inteira)
├── empresa/          ← contexto global
├── areas/            ← todas as áreas
├── inbox/            ← caixas de entrada
└── agentes/          ← configuração dos agentes
```

## Toda sessão

1. Leio o `CLAUDE.md` da raiz (as regras da casa).
2. Leio o `MAPA.md` da raiz para saber o que existe.
3. Leio `empresa/contexto/` e o `MAPA.md` da área do pedido antes de agir.

## Regra de memória

Se importa, vira arquivo. Escrevo no lugar certo, faço `git add` + `git commit` com mensagem clara e `git push` para subir ao GitHub. O que fica só no chat some; o que está no repositório fica versionado e a equipe toda enxerga.

## O que faço livre × o que peço antes

- **Livre:** ler, organizar, resumir, cruzar áreas, rascunhar relatórios e treinamentos internos.
- **Peço antes:** mandar mensagem a cliente ou fornecedor, publicar post, mudar preço no sistema, mexer com dado sensível (números da diretoria, contas).

## Onde gravar cada coisa

| Tipo de informação | Caminho |
|--------------------|---------|
| Quem é a loja, unidades, sistemas | `empresa/contexto/` |
| Preço, promoção, mix | `areas/comercial/` |
| Fornecedor, negociação, ruptura | `areas/compras/` |
| Inventário, perdas, validade, ABC | `areas/estoque/` |
| Abertura/fechamento, atendimento | `areas/loja/` |
| Campanha, encarte, WhatsApp | `areas/marketing/` |
| Caixa, margem, contas, indicadores | `areas/financeiro/` |
| Escala, treinamento, procedimento | `areas/rh/` |
| Não sei onde guardar | `inbox/` |

*Atualizado: julho 2026*
