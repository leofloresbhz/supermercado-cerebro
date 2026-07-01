# Como Conectar a IA a este Segundo Cérebro

> A IA (o Claude) tem uma memória que "zera" a cada conversa nova. Este repositório no GitHub é a memória **permanente** do mercado. Aqui está como fazer a IA usar o repositório como cérebro.

---

## O problema

Sem o repositório, você re-explica tudo pro Claude toda vez: quem são os fornecedores, como fecha o caixa, qual a meta. E o conhecimento fica preso na cabeça das pessoas.

## A solução

Guardar o contexto do mercado num repositório (esta pasta), versionado no GitHub. O Claude lê estas pastas antes de responder — e passa a trabalhar com o jeito da **sua** loja.

```
Seu computador
├── supermercado-brain/   ← 🔗 Clone deste repositório (a fonte de verdade)
│   ├── CLAUDE.md          ← Regras que o Claude lê primeiro
│   ├── empresa/           ← Contexto da loja
│   ├── areas/             ← Contexto por área
│   └── agentes/           ← Como cada agente se comporta
```

---

## Passo a passo

### 1. Clonar o repositório no seu computador
```bash
git clone https://github.com/SEU-MERCADO/supermercado-brain.git
cd supermercado-brain
```

### 2. Apontar o Claude para a pasta
Abra o Claude dentro da pasta `supermercado-brain/`. O arquivo **`CLAUDE.md`** na raiz é lido automaticamente e ensina o Claude a navegar o cérebro.

### 3. Alimentar e salvar (o ciclo de todo dia)
```bash
git add .
git commit -m "Atualiza contexto de compras"
git push
```
> **Regra de ouro:** se importa, escreve no arquivo certo e dá push. O que fica só no chat, some.

### 4. Trazer o que a equipe mudou
```bash
git pull
```

---

## Os agentes deste cérebro

Cada agente é uma "personalidade" de IA com um foco. A configuração de cada um está em sua pasta:

| Agente | Pasta | Foco |
|--------|-------|------|
| Geral do Supermercado | `agentes/geral-supermercado/` | Braço direito da gerência, acesso amplo |
| Compras | `agentes/compras/` | Fornecedores, pedidos, ruptura |
| Estoque | `agentes/estoque/` | Inventário, validade, perdas |
| Marketing | `agentes/marketing/` | Encarte, promoções, WhatsApp |
| Financeiro | `agentes/financeiro/` | Caixa, margem, contas |

Cada agente tem, na sua pasta:
- **`SOUL.md`** — quem ele é, tom e jeito de agir
- **`AGENTS.md`** — regras operacionais e escopo (o que pode ler/escrever)
- **`USER.md`** — quem ele atende

---

## Por que isso importa

| Sem o cérebro | Com o cérebro |
|---------------|---------------|
| Re-explica tudo toda vez | A IA já conhece a loja |
| Conhecimento na cabeça das pessoas | Conhecimento versionado e seguro |
| Sai alguém, some o combinado | Fica tudo registrado com histórico |
| Resposta genérica | Resposta com o jeito do seu mercado |

---

*Atualizado: julho 2026*
