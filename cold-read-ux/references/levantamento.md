# Levantamento de contexto do produto

É o passo que vem antes de qualquer tela: saber quem usa, para fazer o quê, por que meio e em que ambiente. Faz-se uma vez por projeto, e de novo quando o produto ou o público muda. As respostas ficam gravadas no arquivo de contexto do produto (`assets/molde-contexto-do-produto.md`), que a skill relê em toda chamada.

Este arquivo traz o método e as quinze perguntas essenciais. As outras perguntas e os módulos condicionais estão em `levantamento-completo.md`. O que fazer com as respostas está em `do-contexto-ao-desenho.md`.

## 1. O que isto é, e o que não é

O levantamento é respondido pelo dono do produto. Ele registra o que o dono sabe e o que o dono supõe sobre quem usa. Não é pesquisa com usuário: pesquisa é ouvir e observar quem usa de verdade.

Daí a regra: **toda resposta nasce marcada**, na própria linha.

- **Sabido**: há evidência, e a linha diz qual, em poucas palavras, com o ano ("cadastro de clientes, 2026"; "8 entrevistas, 2024"; "cláusula do contrato").
- **Suposto**: é o que o dono acredita, sem evidência.
- **Não sei**: a linha diz se alguém da empresa sabe (e quem) ou se ninguém sabe. O que alguém de dentro sabe vira uma consulta rápida antes do desenho, e não pesquisa com usuário.

Duas travas, aplicadas pela skill e ditas ao dono com franqueza:

1. "Sabido" sem fonte que se possa conferir ("experiência de mercado", "conhecemos o cliente") passa a "suposto (opinião interna)".
2. Evidência com mais de dois anos, ou anterior a uma mudança de público ou de canal, continua "sabido", com o aviso "evidência antiga, conferir se ainda vale". O prazo de dois anos é ponto de partida, e o projeto ajusta.

Não há escala de confiança do dono. Convicção não é evidência, e a suposição mais perigosa costuma ser a que ninguém discute.

A marca muda o desenho, e não só o registro: ver `do-contexto-ao-desenho.md`, seção 5.

## 2. Como aplicar

1. **Portão de escopo primeiro.** As três perguntas da etapa 1 dizem em um minuto se o produto cabe no que a skill cobre. Se não cabe, a skill avisa ali, antes de o dono responder o resto.
2. **Duas passadas.** Primeiro só as quinze essenciais (★). Com elas a skill já consegue propor o leitor mais frágil, o perfil de contraste, o modo de cada tela, as larguras de teste e o que ela não cobre. Depois abrem só as perguntas completas e os módulos que as respostas pedirem.
3. **Preencha de antemão, com guarda.** Leia o que o projeto tem (documentos, telas, código, relatórios de uso) e preencha o que der. Documento antigo e código provam como o sistema foi construído, e não quem o usa. Por isso:
   - marca, contrato, idiomas implementados, componentes existentes e número medido entram como "sabido (extraído de <arquivo>, <data>)";
   - o que um documento afirma sobre público, ambiente ou preferência, sem pesquisa anexa, entra como "suposto (lido em <arquivo>, confirmar)".
   O dono só confirma ou corrige.
4. **Formato.** Em formulário, blocos de quatro a cinco perguntas, com no máximo uma aberta por bloco. Em conversa, de duas a três perguntas por vez, do mesmo assunto. As essenciais cabem em três blocos.
5. **Cortes.** Um grupo só em G-1: saem as perguntas por grupo e as de conflito entre perfis. Só computador em mesa fixa (M-1, M-2): saem M-8, M-9 e o módulo de campo. Uso obrigatório e sem compra (G-7, N-3): saem N-1b e os módulos de persuasão. Produto novo (N-4): sai E-4, e T-8 e J-3 perguntam sobre o processo atual, fora do sistema.
6. **Não se aplica** leva o motivo em três palavras. Não se força resposta.
7. **Ao fim, devolva as premissas** (`do-contexto-ao-desenho.md`, seção 6) e espere a confirmação. O leitor mais frágil, o perfil da régua e os modos são decisão do dono.

A ordem das etapas é proposital: do concreto e eliminatório para o interpretativo. Pessoa e cena vêm juntas e antes de tarefa, para o dono descrever gente real num lugar real. Negócio e marca vêm por último, para o discurso de venda não contaminar o retrato de quem usa.

## 3. As quinze perguntas essenciais

Cada pergunta diz o que a resposta muda. Pergunta que não muda nada não entra.

### Etapa 1. Portão de escopo

| # | Pergunta | Opções | O que a resposta muda |
|---|---|---|---|
| M-1 ★ | Onde o produto roda? Marque todos os que fazem parte do projeto. | 1. Navegador, no computador. 2. Navegador, no celular ou tablet. 3. Aplicativo instalado pela loja do celular. 4. Programa instalado no computador. 5. Totem ou TV. | O que a skill cobre: as opções 3 e 4 ficam fora, e a skill avisa. As larguras de teste e o alvo de toque |
| N-6 ★ | Em que idiomas e países o produto será usado? | Idiomas: 1. Só português do Brasil. 2. Português e outros, escritos da esquerda para a direita. 3. Inclui idioma escrito da direita para a esquerda. Alcance: A. Um país só. B. Vários países, moedas ou fusos. | A opção 3 fica fora do que a skill cobre. Formato de data, número e moeda, e folga para tradução (F-25, F-27) |
| N-0 ★ | O que o produto faz, antes de tudo? Marque até duas e diga a principal. | 1. Convence a contratar, comprar ou se cadastrar. 2. Executa trabalho: lançamentos, cadastros, atendimento. 3. Acompanha números, relatórios ou documentos, para decidir. 4. Monta ou exibe um trabalho da própria pessoa. 5. Jogo, mapa interativo, vídeo ao vivo ou animação pesada. | O modo das telas (persuadir, operar, ler, mostrar). A opção 5 fica fora do que a skill cobre |

### Etapa 2. Quem usa, e em que cena

| # | Pergunta | Opções | O que a resposta muda |
|---|---|---|---|
| G-1 ★ | Que tipos diferentes de pessoas entram no produto, e qual é o papel de cada um? | Lista, uma linha por grupo, até quatro. Só entra grupo que vê telas diferentes ou faz coisas diferentes. | Os tipos de tela, quem vê o quê, as lentes da crítica e o leitor mais frágil de cada conjunto de telas |
| G-2 ★ | Que faixas de idade aparecem em cada grupo? Marque todas as que têm participação real, mesmo pequena. | 1. Até 11 anos. 2. De 12 a 17. 3. De 18 a 49. 4. De 50 a 64. 5. 65 ou mais. | Perfil de contraste (4 ou 5 pedem o reforçado), tamanho de texto e alvo. As opções 1 e 2 abrem o módulo de criança e adolescente |
| G-3a ★ | Quanto cada grupo entende do assunto do produto (contabilidade, saúde, logística)? | 1. Leigo. 2. Conhece o básico do dia a dia. 3. Especialista. | Vocabulário: palavra comum ou termo da profissão, e onde entra legenda |
| G-3b ★ | Quanta facilidade cada grupo tem com celular e computador, e com leitura de instruções? | 1. Pouca prática, ou leitura curta. 2. Usa bem o básico e lê texto direto. 3. Muita prática, com sistemas complexos e texto denso. | Sequência, o que a tela ensina na primeira vez, densidade e tamanho de texto. A opção 1 abre o módulo de pouca prática digital |
| G-5 ★ | Há pessoas com baixa visão, daltonismo, tremor ou limitação nas mãos, surdez, ou que usam só teclado ou leitor de tela? | 1. Sim, confirmado (quais). 2. Provável, pelo tamanho ou pela idade do público. 3. Não sei. 4. Público restrito e conhecido, sem essas condições. | Perfil de contraste, alvo, regras de acessibilidade e lentes da crítica. A opção 1 abre o módulo de pessoa com deficiência |
| G-7 ★ | Para quem usa, entrar no produto é obrigação ou escolha? | 1. Obrigação (trabalho, ou único canal oficial). 2. Escolha, entre alternativas. | Se há tela de persuadir, e quanto a primeira tela precisa mostrar valor antes de pedir algo |
| M-2 ★ | Como o uso se divide entre computador e celular ou tablet? | 1. Só computador. 2. Maioria computador. 3. Dividido. 4. Maioria celular. 5. Só celular ou tablet. | A largura desenhada primeiro e as testadas, o formato de tabela e a lente de quem está no celular |
| M-4b ★ | Sob que luz a tela é lida? Marque todas as situações reais. | 1. Luz interna comum. 2. Sol direto ou claridade forte. 3. Ambiente escuro ou noturno. 4. Projetor ou telão. | Perfil de contraste (2 ou 4 pedem o reforçado) e a escolha entre claro e escuro |
| M-8 ★ | Em que condição do corpo e das mãos a pessoa usa? Marque todas. | 1. Sentada, com as duas mãos livres. 2. Em pé ou andando. 3. Com uma mão só. 4. De luva, ou com a mão molhada ou suja. | De 2 a 4: alvo maior, mais espaço entre alvos, atos principais ao alcance do polegar e nenhum gesto de precisão |

### Etapa 3. O que a pessoa faz, e quanto custa errar

| # | Pergunta | Opções | O que a resposta muda |
|---|---|---|---|
| T-1a ★ | Quais são as até três coisas que cada grupo faz com mais frequência? | Aberta e curta, até três por grupo, começando por verbo ("conferir", "aprovar", "lançar"). | A primeira tela, o modo de cada tela, a sequência e a ordem das melhorias |
| N-2 ★ | Se alguém errar ao usar o produto, qual é a pior consequência real? | 1. Incômodo leve, corrigido na hora. 2. Retrabalho ou atraso. 3. Perda relevante de dinheiro, de cliente ou de reputação. 4. Risco jurídico, regulatório ou contratual grave. 5. Risco à saúde, à vida ou à segurança. | Desfazer (1 e 2) ou confirmação com recibo (3 a 5), e o peso de cada suposição na lista do que validar. A opção 5 abre o módulo de profissional sob pressão |

### Etapa 4. Negócio

| # | Pergunta | Opções | O que a resposta muda |
|---|---|---|---|
| N-3 ★ | Quem decide contratar ou pagar é a mesma pessoa que usa? | 1. Sim. 2. Não: um contrata, outros usam. 3. Não há compra (serviço público, ferramenta interna já definida). | Se existem telas de persuadir, se as telas de quem decide se separam das de quem opera, e o vocabulário de cada uma |

Das quinze, treze são de marcar e duas pedem texto curto (G-1 e T-1a).

## 4. O que abre depois das essenciais

| Resposta | Abre |
|---|---|
| Sempre | As perguntas completas das quatro etapas, menos as cortadas pela regra 5 da seção 2 |
| G-2, opção 1 ou 2 | Módulo de criança e adolescente |
| G-2, opção 4 ou 5 | Módulo de pessoa com 50 anos ou mais |
| G-5, opção 1 | Módulo de pessoa com deficiência |
| G-3b, opção 1 | Módulo de pouca prática digital |
| M-4a, rua, obra, fábrica, campo ou veículo | Módulo de profissional em campo |
| G-8, emergência, ou N-2, opção 5 | Módulo de profissional sob pressão |
| G-1 ou N-0 indicam quem só lê e decide | Módulo de executivo ou conselheiro |
| G-7, opção 1 | Módulo de aplicação interna |
| G-7, opção 2, com pessoa física | Módulo de produto para consumidor |
| N-0, opção 3 | Módulo de painel de dados, e o de conteúdo e documentação quando o que se lê é texto |
| N-0 ou T-1a indicam contratação, compra ou abertura de conta | Módulo de cadastro ou compra |
| T-3 indica aprovação por colegiado | Módulo de decisão em comitê |
| N-0, opção 1 | Módulo de página de apresentação |

As perguntas completas e os módulos estão em `levantamento-completo.md`.
