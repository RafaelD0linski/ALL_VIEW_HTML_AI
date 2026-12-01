# Como usar

## 1. Coloque a constituição no repositório

O conteúdo é o mesmo; muda só o lugar que cada ferramenta lê:

| Ferramenta | Onde colocar |
|---|---|
| Vários (Codex, Cursor, Copilot e outros leem `AGENTS.md`) | `AGENTS.md` na raiz |
| Kiro | `.kiro/steering/migracao-axway.md` |
| Cursor | `.cursor/rules/migracao-axway.mdc` (ou `AGENTS.md` na raiz) |
| Claude Code | `CLAUDE.md` na raiz (pode conter só a linha `@AGENTS.md`) |
| GitHub Copilot | `.github/copilot-instructions.md` |

Dica: não faça commit desses arquivos no repositório do cliente sem combinar com o time; dá para manter localmente (ex.: no `.git/info/exclude`).

## 2. Fluxo por aplicação

1. **Prompt 1: Análise.** Não altera nada. Revise o relatório e corrija o que estiver errado.
2. **Prompt 2: Alteração.** Um bloco por vez: A (direta) ou B (Axway), só com as linhas aprovadas.
3. **Prompt 3: Checklist.** Antes de abrir o PR.
4. Testar em DSV e HML pelo fluxo de negócio, implantar, checar o Dynatrace e pedir a desativação no CA Gateway.

## 3. Quando atualizar a constituição

- A regra de namespace já foi confirmada (seção 4). Se a arquitetura mudar algo, atualize lá.
- Quando souber o nome padrão da propriedade do `KeyId` e as URLs exatas do Axway: preencha nas seções 5 e 6.
- Quando o time decidir algo novo: escreva lá. A constituição vale para todos.
