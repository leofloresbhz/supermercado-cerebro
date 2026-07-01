# Inventário

> Como o Supermercado Bom Preço conta o estoque. A IA usa isto para explicar o método de contagem, apontar divergências e orientar o ajuste no sistema.

> ⚠️ Exemplo fictício. Ajuste ao seu mercado.

---

## Dois jeitos de contar

Contar estoque não é só o "inventário de fim de ano". Usamos dois métodos que se completam:

| Método | O que é | Quando fazer |
|--------|---------|--------------|
| **Inventário geral** | Contagem de **toda** a loja de uma vez. Loja fechada ou fora do horário | Periódico: a cada 6 meses (jun e dez) |
| **Contagem cíclica** | Contagem **rotativa** de poucos itens por dia, sem parar a loja. Foco em alto valor/giro | Toda semana, em rodízio |

> A contagem cíclica pega o erro cedo. Em vez de descobrir um rombo só em dezembro, você corrige toda semana.

## O que priorizar na contagem cíclica

Comece pelos itens **classe A** (ver `curva-abc.md`): açougue, bebidas, itens caros e de alto giro. São os que mais doem quando somem.

## Como contar direito

1. Congele a movimentação do item enquanto conta (evite repor no meio da contagem).
2. Conte o físico **sem olhar o saldo do sistema** — para não se enganar.
3. Some gôndola + estoque + depósito. Não esqueça o que está no açougue/câmara.
4. Anote quem contou e a data.

## Divergência: físico ≠ sistema

Achou diferença? Não apague, **investigue**:

- Erro de recebimento (nota conferida errado)?
- Venda sem baixa, quebra não registrada ou furto (ver `perdas.md`)?

Depois de entender a causa, faça o **ajuste no ERP** (Bomsoft) para o saldo bater com o físico. Ver como em `empresa/contexto/sistemas.md`. Ajuste acima do limite precisa do gerente.

---

*Atualizado: julho 2026*
