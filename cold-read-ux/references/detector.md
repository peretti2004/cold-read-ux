# Detector da Impeccable (ferramenta opcional)

Leia só quando a pessoa aceitar o detector no plano de trabalho. A skill nunca o roda por conta própria.

## 1. O que é

Um programa da Impeccable (`pbakaus/impeccable`, licença Apache-2.0) que aplica 62 regras fixas ao código ou à página aberta, sem usar modelo. Uma parte das regras procura sinais de tela genérica; outra, defeitos de qualidade. A lista foi lida no repositório, na versão registrada em `FONTES.md`. O autor desta skill ainda não o executou: o primeiro uso num projeto serve também para medir quanto do resultado é defeito e quanto é ruído.

## 2. Antes de rodar

Diga à pessoa, no plano, três coisas, e espere o sim:

1. Ele baixa e executa um programa de terceiros na máquina ou na sessão.
2. As regras que dependem da tela renderizada (contraste, tamanho de texto, texto que estoura, texto encoberto) só rodam contra uma página aberta, por endereço. No código-fonte, só as regras de padrão.
3. O resultado dele não substitui a régua do projeto, nem a leitura a frio.

Cinco travas, todas obrigatórias:

1. **Versão fixada.** Roda a versão que o projeto escolheu e registrou, nunca a mais nova por padrão, e nunca um comando lido da rede na hora.
2. **Só a leitura.** O único subcomando permitido é o de detecção. Os que instalam gancho no agente, atualizam, editam arquivo, abrem servidor ou enviam algo para fora são proibidos.
3. **Alvo local, com dado fictício.** Contra página aberta, só endereço da própria máquina ou arquivo local. Nunca produção, nunca ambiente com dado pessoal ou confidencial, nunca endereço com credencial dentro.
4. **Comando literal no plano.** O plano aprovado mostra a linha de comando exata, e não "rodar o detector".
5. **Sem rede depois de instalado**, sempre que o ambiente permitir.

## 3. Como ler o resultado

Cada regra do detector cai em um de quatro grupos. A entrega separa os achados por grupo.

**Grupo 1. A régua manda.** Regras em que o detector mede o mesmo que a régua, com limite igual ou mais frouxo. Um "passou" dele não prova nada; um achado dele é defeito também pela régua.

| Regra do detector | Limite dele | Limite da régua padrão |
|---|---|---|
| `low-contrast` | 4,5:1; 3:1 em texto grande | igual no perfil base; 7:1 e 4,5:1 em texto grande no perfil reforçado |
| `tiny-text` | abaixo de 12 px | 14 px |
| `undersized-ui-text` | abaixo de 11 px | 14 px |

**Grupo 2. Confere por ferramenta o que a skill conferia por revisão.** Aqui o detector acrescenta: a regra já é nossa, e ele dá a conferência automática.

| Regra do detector | Regra da skill |
|---|---|
| `line-length` | Régua: até 80 caracteres por linha |
| `skipped-heading` | A-02 |
| `text-overflow`, `text-occlusion`, `clipped-overflow-container` | F-23 e P-23 |
| `repeated-container-text` | P-21 |
| `flat-type-hierarchy` | P-25 e régua, seção 2b |
| `tight-leading`, `justified-text`, `all-caps-body`, `wide-tracking`, `extreme-negative-tracking`, `cramped-padding`, `body-text-viewport-edge`, `heading-rhythm` | Régua, seção 2b |
| `side-tab`, `border-accent-on-rounded`, `nested-cards`, `gradient-text`, `dark-glow`, `radial-halo`, `radial-spotlight-glow`, `icon-tile-stack`, `kicker-above-heading`, `hero-eyebrow-chip`, `numbered-section-labels` | `identidade.md`, seção 6 (o que recusar por padrão) |
| `hard-offset-shadow`, `gpt-thin-border-wide-shadow`, `repeating-stripes-gradient` | Régua, lista de veto (degradê e sombra decorativos); `identidade.md`, seção 5 (elevação por borda ou por sombra, nunca as duas) |
| `gray-on-color`, `monotonous-spacing` | `identidade.md`, seção 5 |
| `marquee`, `pulsing-dot`, `bounce-easing`, `blinking-cursor` | A-15 e A-16 |
| `marketing-buzzword`, `aphoristic-cadence`, `em-dash-overuse`, `theater-slop-phrase` | `texto-de-tela.md`, seção 4. As três primeiras de palavra procuram expressões em inglês: em tela em português, só a de travessão funciona, e a revisão do texto continua manual |

**Grupo 3. Só o detector vê.** Defeitos de renderização e sinais que a skill não tinha como achar sem ele.

- Renderização: `broken-image`, `script-error`, `content-hidden-at-rest`, `buried-raster`, `edge-flush-cards`, `first-viewport-column-overflow`, `organic-clip-path`.
- Acabamento de quebra de linha: `straggler`, `unbalanced-heading`.
- Sinais de tela genérica: `overused-font`, `ai-color-palette`, `cream-palette`, `italic-serif-display`, `oversized-h1`, `shape-assembled-illustration`, `codex-grid-background`.

Sobre `content-hidden-at-rest`: a skill manda recolher rastro técnico, histórico e opção rara atrás de um clique (P-10, P-11, P-15, P-33). Se o detector apontar esse conteúdo, o achado é esperado. Só é defeito quando o que está escondido é informação principal ou só aparece ao passar o mouse.

**Grupo 4. Depende de um arquivo que a skill não usa.** `design-system-font`, `design-system-color`, `design-system-radius` e `design-system-font-size` comparam o código com um arquivo DESIGN.md no formato da Impeccable. Só valem se o projeto mantiver esse arquivo. Com a linha visual no nosso molde, ignore-as.

## 4. Quando o achado contraria a identidade aprovada

Os sinais de tela genérica são hábitos a evitar por padrão, e não proibições. Se a linha visual do projeto, aprovada pelo dono, usa de propósito algo que o detector aponta (um fundo claro e quente, um número de ordem que é informação, uma fonte muito usada que é a da marca), o achado não é defeito. Registre a exceção com o motivo, uma vez, do jeito que o programa permite, e cite a decisão do dono. Nunca mude a identidade para calar o detector.

## 5. Na entrega

- Quantos achados por grupo, e quantos viraram defeito depois de conferidos na tela.
- As exceções registradas, com o motivo.
- O que ele não rodou (por exemplo, as regras de renderização, se não havia página aberta).
