# Escalas de Trabalho

> Como o Supermercado Bom Preço monta a escala de cada loja. A IA usa isto para sugerir cobertura, apontar buraco de turno e planejar folgas e férias.

> ⚠️ Exemplo fictício. Ajuste ao seu mercado.

---

## Turnos por loja

As duas lojas trabalham em dois turnos que se cruzam no meio do dia (ver horários em `empresa/contexto/unidades.md`).

| Turno | Horário aproximado | Foco |
|-------|--------------------|------|
| Manhã | 7h–15h20 | Reposição, recebimento, abertura |
| Tarde/Noite | 13h40–22h | Pico de fim de tarde e fechamento |

- **Matriz Centro:** 30 colaboradores, 6 caixas. Forte no fim da tarde.
- **Filial Jardim:** 18 colaboradores, 4 caixas. Pico menor, mas concentrado.

## Cobertura reforçada nos picos

Os picos são **fins de semana** e **fim de tarde (17h–20h)**. Neles a fila cresce e a regra é abrir mais caixas:

- Aplicar a **"regra dos 4"**: nenhum cliente espera mais que 4 pessoas na fila — se passar, abre caixa (ver `areas/loja/atendimento.md`).
- Escalar repositor com **treino em caixa** para reforçar frente nos picos.
- Sexta, sábado e véspera de feriado entram com **escala cheia**; segunda e terça podem ter time enxuto.

## Rodízio de folgas

- Todo colaborador tem **1 folga semanal**, alternando para que ninguém fique sempre com o pior dia.
- **Domingo:** folga rodiziada — quem trabalha um domingo folga no próximo.
- Registrar a folga na escala para a IA não sugerir essa pessoa em cobertura.

## Planejamento de férias

- Programar férias na **baixa temporada** (fev–abr), evitando novembro/dezembro.
- **Nunca** dois colaboradores-chave da mesma função de férias juntos (ex.: os dois açougueiros da Matriz).
- Antecipar substituto ou reforço temporário antes de liberar as férias.

---

*Atualizado: julho 2026*
