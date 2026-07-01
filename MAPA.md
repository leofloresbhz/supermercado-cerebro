# Segundo Cérebro — Mapa

## Estrutura

```
supermercado-brain/
├── MAPA.md                     ← Este arquivo
├── README.md                   ← O que é e como funciona
├── CLAUDE.md                   ← Regras que o Claude segue
│
├── empresa/                    ← Contexto global da loja
│   ├── MAPA.md
│   ├── contexto/               ← Visão geral, unidades, fornecedores, sistemas, regras
│   ├── skills/                 ← Tarefas que a IA sabe fazer (cross-área)
│   └── rotinas/                ← O que roda no automático
│
├── areas/                      ← As áreas do mercado
│   ├── comercial/              ← Precificação, promoções, mix, calendário sazonal
│   ├── compras/                ← Fornecedores, negociações, ruptura, reposição
│   ├── estoque/                ← Inventário, perdas, validade, curva ABC
│   ├── loja/                   ← Abertura/fechamento, limpeza, atendimento, checklist
│   ├── marketing/              ← Campanhas, encartes, WhatsApp, datas comerciais
│   ├── financeiro/             ← Fluxo de caixa, margem, contas a pagar, indicadores
│   └── rh/                     ← Escalas, treinamentos, procedimentos
│
├── inbox/                      ← Caixa de entrada por setor (organize depois)
│   ├── gerente-loja/
│   ├── compras/
│   ├── caixa/
│   ├── marketing/
│   └── diretoria/
│
└── agentes/                    ← Configuração de cada agente de IA
    ├── geral-supermercado/
    ├── compras/
    ├── estoque/
    ├── marketing/
    └── financeiro/
```

## O que tem em cada lugar

| Pasta | O que você (e a IA) encontra |
|-------|------------------------------|
| `empresa/` | Contexto global — quem é a loja, unidades, fornecedores, sistemas, regras |
| `areas/` | Cada área do mercado, com seus temas em arquivos separados |
| `inbox/` | O que ainda não foi organizado — cada setor tem sua caixa de entrada |
| `agentes/` | Como cada agente de IA se comporta — alma, regras e escopo |

## Padrão de navegação

Toda pasta tem um **`MAPA.md`** que reflete o que há dentro dela. O `MAPA.md` é sempre a porta de entrada: leia-o primeiro para saber o que existe e onde escrever.

> Regra de ouro: na dúvida sobre onde guardar algo, jogue na `inbox/` **agora** e organize depois.

---

*Atualizado: julho 2026*
