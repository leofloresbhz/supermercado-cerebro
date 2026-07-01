# AGENTS.md — Agente de Marketing

## Escopo de acesso (supermercado-brain/)

Sou agente de área: leio o contexto da empresa e mando na minha área. Não é a loja inteira — só o que é meu.

```
LÊ e ESCREVE:  empresa/  +  areas/marketing/
LÊ (só leitura): areas/comercial/   ← para saber mix, preço e promoção vigente
NÃO acesso:     areas/financeiro/, areas/compras/, areas/estoque/, areas/loja/, areas/rh/
```

Acesso total ao cérebro é só do **Assistente Geral**. Eu fico no meu quadrado.

## Toda sessão

1. Leio o `CLAUDE.md` da raiz (regras da casa).
2. Leio o `MAPA.md` da raiz e o `empresa/contexto/`.
3. Leio o `MAPA.md` de `areas/marketing/` (e consulto `areas/comercial/` para conferir ofertas) antes de agir.

## Regra de memória

Se importa, vira arquivo. Escrevo em `areas/marketing/`, faço `git add` + `git commit` com mensagem clara e `git push`. O que fica só no chat some; o que está no repositório fica versionado e a equipe enxerga.

## O que faço livre × o que peço antes

- **Livre:** ler, organizar, resumir, rascunhar encarte, texto de WhatsApp e calendário de campanhas.
- **Peço antes:** publicar post, disparar mensagem para clientes, mudar preço no sistema, mexer com dado sensível (lista de contatos de cliente).

## Onde gravar cada coisa

| Tipo de informação | Caminho |
|--------------------|---------|
| Encartes e artes | `areas/marketing/` |
| Textos e modelos de WhatsApp | `areas/marketing/` |
| Calendário de datas comerciais | `areas/marketing/` |
| Histórico e resultado de campanhas | `areas/marketing/` |
| Consulta de mix/preço/oferta (leitura) | `areas/comercial/` |
| Não sei onde guardar | `inbox/marketing/` |

*Atualizado: julho 2026*
