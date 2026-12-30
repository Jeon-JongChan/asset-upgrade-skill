# Asset Up

![Asset Up](../assets/banner.png)

[English](../README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Français](README.fr.md) · **Português (Brasil)**

O Asset Up é uma habilidade em Markdown para agentes de programação de jogos. Descreva com suas palavras o que incomoda, como uma floresta sem profundidade ou um golpe sem impacto. O agente identifica os recursos usados na cena, planeja as mudanças e verifica o resultado no jogo.

[23 fluxos de trabalho](../skills/asset-up/references/pipelines.md) · [470 verbetes](../skills/asset-up/references/terms.md) · [Buscar por sintoma](../skills/asset-up/references/symptoms.md) · [Guia de execução](../skills/asset-up/references/run.md)

## Experimente este pedido

> Use o asset-up para dar profundidade à floresta do meu jogo de plataforma 2D. Preserve as colisões e a paleta de pixel art. Quero escolher a direção de arte antes das alterações.

O [fluxo de cenários 2D](../skills/asset-up/references/pipelines/tile.md) inclui contraste e profundidade (`tile-4`), paralaxe (`tile-5`) e obstruções no primeiro plano (`tile-6`). Depois que você escolher a direção de arte, o agente poderá conferir se os inimigos e os pontos de pouso continuam visíveis quando a câmera se move.

## Instalação no projeto

Copie a pasta [`skills/asset-up/`](../skills/asset-up/) inteira para o diretório de habilidades do agente. A pasta indicada na tabela deve conter diretamente `SKILL.md` e `references/`. Não é preciso executar scripts nem instalar pacotes para carregar a habilidade.

| Agente | Pasta do projeto | Como iniciar |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/asset-up/` | `$asset-up` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/asset-up/` | `/asset-up` |
| [Cursor](https://cursor.com/docs/context/skills) | `.agents/skills/asset-up/` | Digite `/` e selecione `asset-up` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/asset-up/` | Peça ao Gemini para usar o `asset-up` |
| [Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/asset-up/` | `/asset-up` |

Codex, a janela de agentes do Cursor, Gemini CLI e Antigravity podem compartilhar a mesma cópia. O Claude Code usa um diretório separado. Para outros agentes com acesso a arquivos, informe o caminho de [SKILL.md](../skills/asset-up/SKILL.md) junto com a tarefa.

### Confira a instalação

> Use o asset-up para consultar `prop-4`. Informe as técnicas e o critério de aprovação sem editar arquivos.

A resposta deve mencionar **Bevel**, **Weighted Normals** e a estabilidade dos reflexos ao girar o objeto. Se o agente não encontrar [essa etapa](../skills/asset-up/references/pipelines/prop.md), confira se o caminho contém uma pasta duplicada, como `asset-up/asset-up/`.

## Escolha como trabalhar

- **Fluxo completo** — “Use o asset-up para melhorar a espada. Confira a silhueta, os chanfros e os materiais com a espada na mão do personagem.”
- **Somente o plano** — “Planeje a iluminação do mercado à noite. Liste as mudanças e os testes sem editar os arquivos.”
- **Escolher primeiro** — “Apresente duas opções de efeito para a magia e compare o visual e o custo de processamento. Aguarde minha escolha.”

## Resultados

O agente consulta as páginas relevantes, registra os identificadores das etapas e acrescenta passos quando necessário. O relatório distingue as mudanças verificadas, os itens mantidos ou excluídos e as verificações pendentes. Executar a cena ou medir o tempo por quadro exige acesso às ferramentas do jogo.
