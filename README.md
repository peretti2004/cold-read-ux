# Cold Read

A UX skill for Claude. Before it designs or reviews a web screen, it interviews you, agrees on a plan and turns your product context into design premises you confirm. Every delivery closes with a cold read: can someone with no project context understand and use this screen?

**Manual: [peretti2004.github.io/cold-read-ux](https://peretti2004.github.io/cold-read-ux/)**

The skill and its manual are written in Brazilian Portuguese. Version 0.9 is a proposal: it has been applied twice so far, and the manual says what has not been tested yet.

## What it does

- **Asks before acting.** No review, drawing or tool runs until you approve a plan.
- **Collects product context once.** 15 essential questions, up to 85 depending on your answers, each marked as known, assumed or unknown.
- **Turns answers into design premises** you confirm one by one. Any decision that departs from the default cites its premise.
- **Checks against measurable minimums**: contrast, text size, touch target, line length.
- **Rates the risk of each request.** Low, medium or high, decided before any work. On medium and high, the delivery says who must read the screen before it ships. The skill informs; you decide.
- **Delivers by exception.** You read what failed, what was only partly met and what was not tested.
- **Leaves taste to an aesthetics skill you choose.** The recommended one is Anthropic's frontend-design, and it is optional. Your premises and the minimums win over aesthetic guidance.

## Install

In the Claude app: turn on code execution and file creation, open Customize, then Skills, then "+", "Create skill", "Upload a skill", and upload [`dist/cold-read-ux-v0.9.zip`](dist/cold-read-ux-v0.9.zip).

In Claude Code:

```
unzip cold-read-ux-v0.9.zip -d ~/.claude/skills/
```

## What is in this repository

| Path | Contents |
|---|---|
| `cold-read-ux/` | The skill: `SKILL.md`, 14 reference files, 3 templates, sources and license |
| `dist/` | The same folder, zipped for upload |
| `docs/index.html` | The manual, a single self-contained HTML file, served by GitHub Pages |
| `LICENSE` | MIT |

## Sources

The skill adapts ideas, in paraphrase, from Vercel's Web Interface Guidelines (MIT), Impeccable (Apache-2.0) and UI UX Pro Max (MIT), and cites WCAG 2.2 by criterion. Nothing was copied. Versions, licenses and what came from each source are in [`cold-read-ux/FONTES.md`](cold-read-ux/FONTES.md).

## License

MIT, Copyright (c) 2026 André Peretti.

---

## Em português

Cold Read é uma skill para o Claude desenhar e revisar telas web que quem não conhece o produto entende e consegue usar na primeira leitura. Ela pergunta antes de agir, registra quem usa o produto e em que condições, transforma isso em premissas que você confirma, e só então desenha ou revisa. Cada entrega diz o que cumpre, o que não cumpre e o que não foi testado.

O manual está em [peretti2004.github.io/cold-read-ux](https://peretti2004.github.io/cold-read-ux/): a primeira parte apresenta a skill, e a segunda é o guia de uso. Para instalar, envie o arquivo [`dist/cold-read-ux-v0.9.zip`](dist/cold-read-ux-v0.9.zip) no aplicativo Claude, ou descompacte a pasta em `~/.claude/skills/`.

A versão 0.9 é uma proposta. Licença MIT.
