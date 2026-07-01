# 🧠 Segundo Cérebro — Supermercado Bom Preço

> Repositório central de conhecimento do supermercado. É a **memória permanente** que a IA (o Claude) lê para trabalhar com o jeito da sua loja — não com respostas genéricas.

> ⚠️ **Este é um modelo de exemplo.** "Supermercado Bom Preço" é fictício. Troque os nomes, números e processos pelos do **seu** mercado. Comece pequeno: uma pasta bem preenchida vale mais que dez vazias.

---

## O que é o Segundo Cérebro?

É uma pasta organizada, cheia de arquivos de texto simples (`.md`), onde você documenta como o seu mercado funciona: fornecedores, precificação, fechamento de caixa, escalas, promoções, metas.

**Sem o cérebro**, você re-explica tudo pro Claude toda vez — e o conhecimento vive só na cabeça das pessoas.
**Com o cérebro**, o Claude lê estas pastas e responde do jeito do seu mercado. E, no GitHub, tudo fica seguro, versionado e a equipe inteira acessa.

---

## Como funciona

```
┌─────────────────────────────────────────────────────────────┐
│                  FLUXO DO SEGUNDO CÉREBRO                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Repositório no GitHub (supermercado-brain/)               │
│         │                                                   │
│         ▼ clone / pull                                      │
│   Seu computador                                            │
│         │                                                   │
│         ▼ o Claude lê as pastas                             │
│   IA trabalhando com o contexto do SEU mercado              │
│         │                                                   │
│         ├── lê os arquivos  → entende como a loja funciona  │
│         ├── produz o pedido  → treinamento, relatório, etc. │
│         ├── você registra o que mudou → edita os arquivos   │
│         └── commit + push    → sobe pro GitHub com histórico│
│                                                             │
│   GitHub ← a equipe e a IA acessam e editam de qualquer lugar│
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Por onde começar

1. Leia o **`MAPA.md`** — o índice de tudo que existe aqui.
2. Leia o **`CLAUDE.md`** — as regras que o Claude segue ao usar este cérebro.
3. Preencha **`empresa/contexto/`** com a realidade da sua loja.
4. Escolha **uma área** (ex.: `areas/compras/`) e alimente-a de verdade.
5. Use a **`inbox/`** como regra de ouro: na dúvida, jogue lá agora e organize depois.

---

*Versão: 1.0 · Supermercado Bom Preço (exemplo fictício) · Modelo da Comunidade VarejoTech*
