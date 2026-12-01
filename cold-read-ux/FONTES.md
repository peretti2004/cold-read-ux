# Fontes

Tudo o que veio de fora entrou adaptado: em paráfrase, reescrito no formato desta skill e, em vários pontos, modificado (os conflitos e a posição adotada foram registrados à parte pelo autor). Nenhum arquivo, tabela de dados ou programa das fontes foi copiado para cá. Os identificadores das 62 regras do detector aparecem em `references/detector.md` como referência à ferramenta.

## Licença desta skill

MIT, Copyright (c) 2026 André Peretti. O texto está no arquivo `LICENSE`. As fontes abaixo continuam sob as licenças delas, e esta lista é a atribuição devida a cada uma.

## Origem própria

As regras de processo, a régua como dado, os grupos A a F das práticas, a regra de texto em dois tipos e a leitura a frio vêm de um projeto do autor, onde foram decididas pelo dono do produto entre 18 e 27 nov 2026.

## Fontes externas

Datas de commit em horário universal (UTC). Consulta em 30 nov 2026.

| Fonte | Repositório e versão lida | Licença e titular | O que entrou | Onde |
|---|---|---|---|---|
| Web Interface Guidelines, pela skill web-design-guidelines | `github.com/vercel-labs/agent-skills`, commit `5a37a6329fbad3666c3207392a6a7c0110e92efb` (2026-11-20); regras do commit `434b7f91364665f2f733b310ec54809bf8f37937` de `github.com/vercel-labs/web-interface-guidelines` | MIT, declarada no README; Vercel | Regras de acessibilidade, foco, formulário, navegação e estado, conteúdo e texto | `acessibilidade.md`, `formularios-e-estados.md`, `praticas-de-tela.md` (grupo G), `texto-de-tela.md` |
| Impeccable | `github.com/pbakaus/impeccable`, commit `5b00d74e3b1cf63755ddba87c59fc85b0b6eed43` (2026-12-01) | Apache-2.0; Copyright 2025 Paul Bakaus. O README declara que o projeto partiu da skill frontend-design, da Anthropic | Modos de tela; resumo antes de desenhar; contexto do produto e sistema de design escritos; método de direção visual; crítica com heurísticas, carga e lentes; gravidade em quatro graus; texto por função; estados; a lista de regras do detector e sete mínimos de tipografia | `SKILL.md`, `identidade.md`, `critica.md`, `texto-de-tela.md`, `formularios-e-estados.md`, `regua.md` (seção 2b), `detector.md`, `assets/molde-linha-visual.md` |
| UI UX Pro Max | `github.com/nextlevelbuilder/ui-ux-pro-max-skill`, commit `8dcc92c1970fa40d204dcdcce42bda9862371501` (2026-11-30) | MIT; Copyright (c) 2024 Next Level Builder | Fluxo de sistema de design; botões de variação, movimento e densidade; documento geral com exceções por tela; regras de formulário, navegação, acessibilidade e gráficos; conferência final | `identidade.md`, `formularios-e-estados.md`, `acessibilidade.md`, `praticas-de-tela.md` (grupos G e H), `assets/molde-tabelas-de-entrega.md` |
| Web Content Accessibility Guidelines (WCAG) 2.2 | Recomendação do W3C | W3C Document License; W3C | Os critérios citados por número | `regua.md`, `acessibilidade.md`, `formularios-e-estados.md` |
| Dez heurísticas de usabilidade, de Jakob Nielsen | Nielsen Norman Group | Direitos reservados; aqui só os títulos e os conceitos, por meio da Impeccable | A lista das dez heurísticas | `critica.md` |
| Segunda opinião de outro modelo (Gemini), em 30 nov 2026 | Parecer sobre a versão 0.3, tratado ponto a ponto pelo autor | Opinião, não é fonte primária | Grupos I e J das práticas; regras A-26 a A-30; a regra de validação em quatro tempos; o caminho curto; a entrega por exceção; as travas do detector; a comparação entre versões na crítica | vários |
| Segunda opinião de outro modelo (Gemini), em 1 dez 2026 | Parecer sobre o levantamento de contexto da versão 0.5, tratado ponto a ponto pelo autor | Opinião, não é fonte primária | As perguntas novas, os blocos D e J e os módulos condicionais; a ordem em quatro etapas e as quinze essenciais; as travas da marcação; as regras do leitor mais frágil e do modo; o desenho defensivo; a trava de contradição; a tabela de conferência e as regras do roteiro | `levantamento.md`, `levantamento-completo.md`, `do-contexto-ao-desenho.md`, P-53, P-54, A-31 |

No commit lido, o banco da UI UX Pro Max tinha 89 estilos (51 ativos, 29 complementares, 9 descontinuados), 194 tipos de produto, 74 pares de fontes, 141 regras de UX e 25 tipos de gráfico. Esses números mudam, e por isso ficam só aqui.

As regras de formulário da UI UX Pro Max citam, por sua vez, GOV.UK Design System, Baymard Institute, Nielsen Norman Group e os padrões de autoria da WAI-ARIA. O parecer do segundo modelo cita Luke Wroblewski e Baymard para a validação de campo. O parecer sobre o levantamento cita, para a ordem das perguntas, Dillman e Tourangeau; para formulários, Wroblewski e o GOV.UK Design System; para suposições e validação, Bland e Osterwalder, Gothelf e Gilad; para a conversa com usuários, Fitzpatrick, Hall, Krug e Nielsen; para painéis, Few e Tufte. Nenhuma dessas fontes foi lida diretamente para esta versão: as regras entraram como proposta do parecer, e os números que ele traz estão marcados como ponto de partida.

## A faixa de risco

Os critérios de `references/faixa-de-risco.md` são da própria skill (custo do erro, ato sem volta, exposição). A ideia de classificar o pedido por risco antes de executar, e de pedir leitura humana conforme a faixa, foi calibrada por uma nota de pesquisa de uma empresa de análise de mercado, lida pelo autor em 1 dez 2026 sob assinatura. Nenhuma frase, tabela ou figura dessa nota foi usada. A referência completa (publicador, título, identificador e data) será acrescentada aqui quando o autor confirmar que a política de uso da assinatura permite citá-la.

## Skills de estética

A etapa estética (`references/estetica.md`) nasceu de um teste do autor em 1 dez 2026. Três skills foram lidas e as instruções de cada uma foram aplicadas à mesma tela. Nada delas foi copiado ou parafraseado para dentro desta skill: o que entrou foi o processo do teste.

| Skill | Versão lida | Licença | Papel aqui |
|---|---|---|---|
| frontend-design, da Anthropic | A instalada na sessão do autor em 1 dez 2026 | Apache-2.0, conforme o arquivo de licença que a acompanha | Companheira recomendada, não obrigatória. Não vem no pacote |
| Impeccable | Commit `5b00d74e3b1cf63755ddba87c59fc85b0b6eed43` | Apache-2.0 | Uma das três direções do teste |
| Taste Skill | `github.com/Leonxlnx/taste-skill`, commit `952435f63acece7d2fcb4b4d3c1786c1c43603e0` (2026-11-27) | MIT, conforme o repositório | Uma das três direções do teste. Os programas que ela traz não foram executados |

## Ferramentas que não vêm no pacote

- **Catálogo de estilos, paletas e pares de fontes**: o banco da UI UX Pro Max, no repositório dela. Serve como lista de opções no passo de direções (`identidade.md`, seção 7).
- **Detector por regras**: programa da Impeccable, com 62 regras, que procura sinais de tela genérica e defeitos de qualidade sem usar modelo. A lista de regras foi lida no repositório (`crates/live/assets/antipatterns.json`, no commit acima); o programa não foi executado nem testado para esta versão. Como usar, as travas e como ler o resultado, em `references/detector.md`.

## O que foi deixado de fora, e por quê

Desempenho de carregamento, regras por tecnologia (React, Vue, Flutter e outras), aplicativo nativo de celular, idiomas da direita para a esquerda, animação elaborada, convenções tipográficas do inglês e itens de infraestrutura (segurança, integração contínua).
