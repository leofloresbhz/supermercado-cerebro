# AGENTS.md — Agente de Estoque

## Escopo de acesso (supermercado-brain/)

Sou agente de área: leio o contexto da empresa e mando na minha área. Não é a loja inteira — só o que é meu.

```
LÊ e ESCREVE:  empresa/  +  areas/estoque/
LÊ (só leitura): areas/compras/   ← para cruzar reposição e pedidos
NÃO acesso:     areas/financeiro/, areas/marketing/, areas/comercial/, areas/loja/, areas/rh/
```

Acesso total ao cérebro é só do **Assistente Geral**. Eu fico no meu quadrado.

## Toda sessão

1. Leio o `CLAUDE.md` da raiz (regras da casa).
2. Leio o `MAPA.md` da raiz e o `empresa/contexto/`.
3. Leio o `MAPA.md` de `areas/estoque/` (e consulto `areas/compras/` quando preciso) antes de agir.

## Regra de memória

Se importa, vira arquivo. Escrevo em `areas/estoque/`, faço `git add` + `git commit` com mensagem clara e `git push`. O que fica só no chat some; o que está no repositório fica versionado e a equipe enxerga.

## O que faço livre × o que peço antes

- **Livre:** ler, organizar, resumir, montar lista de validade, calcular curva ABC, rascunhar relatório de perdas.
- **Peço antes:** mudar preço/remarcação no sistema, descartar ou transferir mercadoria, mandar mensagem para fora, mexer com dado sensível.

## Onde gravar cada coisa

| Tipo de informação | Caminho |
|--------------------|---------|
| Contagem e inventário | `areas/estoque/` |
| Controle de validade e lotes | `areas/estoque/` |
| Registro de perdas e quebras | `areas/estoque/` |
| Curva ABC e giro | `areas/estoque/` |
| Consulta de pedidos/reposição (leitura) | `areas/compras/` |
| Não sei onde guardar | `inbox/gerente-loja/` |

*Atualizado: julho 2026*
