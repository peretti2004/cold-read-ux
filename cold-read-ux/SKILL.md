---
name: cold-read-ux
description: Use ao criar, redesenhar, revisar ou criticar interfaces web (telas de operação, painéis, formulários, relatórios em HTML, pautas, páginas de apresentação), ao escrever ou corrigir texto de tela, ao conferir acessibilidade e ao definir a identidade visual de um projeto, mesmo que a palavra UX não apareça. A skill entrevista e apresenta um plano antes de executar, define o leitor mais frágil e a régua que ele pede, e fecha a entrega com leitura a frio e com o que não foi testado. Não use para defeito puramente lógico, integração de dados ou de estado sem decisão visual ou de texto, desempenho de rede, nem aplicativo nativo de celular.
license: MIT. Texto completo no arquivo LICENSE
---

# Cold Read

Versão 0.9 (proposta, 1 dez 2026). Na 0.6 a skill se chamava ux-de-tela; a 0.8 acrescentou a etapa estética; a 0.9 acrescenta a faixa de risco do pedido. Autor: André Peretti. Licença MIT (arquivo `LICENSE`): uso, cópia, alteração e distribuição livres, mantido o aviso de autoria. Fontes externas em `FONTES.md`.

## Para que serve

Cold Read quer dizer leitura a frio: a leitura de uma tela por quem não tem o contexto do projeto. É a conferência que fecha toda entrega desta skill, e deu o nome a ela. O identificador é `cold-read-ux`, porque já existem skills públicas chamadas `cold-read`, de outro assunto.

Uma tela pode cumprir cada número de acessibilidade e continuar difícil de entender, e pode ser bonita e não deixar a pessoa terminar a tarefa. Esta skill trata as duas coisas, em quatro camadas:

1. **Processo**: o que toda rodada de tela faz antes, durante e depois. Igual em qualquer projeto.
2. **Legibilidade e uso**: régua, práticas de composição, texto, formulário, estados e acessibilidade. Valem como padrão, e o projeto ajusta os números ao seu leitor.
3. **Identidade, o método**: como chegar a cores, fontes, formas e composição que sejam do produto, e não o padrão da categoria. A skill não traz gosto próprio: na etapa estética ela trabalha com uma skill de estética escolhida pelo dono (a recomendada é a frontend-design, da Anthropic, e ela não é obrigatória).
4. **Identidade, o resultado**: é de cada projeto e fica escrita na linha visual dele. A skill não traz nenhuma pronta.

Termos. **Leitor mais frágil** é a pessoa, entre as que vão usar a tela, que tem mais dificuldade para lê-la (por idade, por pouco contato com o produto, pelo aparelho). **Régua** é o conjunto de mínimos numéricos e de proibições que uma ferramenta consegue conferir. **Leitura a frio** é a leitura da imagem da tela por quem não tem o contexto do projeto, com um roteiro fixo. **Linha visual** é o documento do projeto que descreve a identidade aplicada às telas. **Modo** é o que o leitor veio fazer na tela. **Premissa de desenho** é uma frase que liga um fato do contexto do produto a uma consequência que se pode conferir na tela.

## Antes de qualquer coisa: entrevista e plano

A skill nunca começa executando. Quando é chamada, ela não revisa, não desenha, não mede e não roda ferramenta até a pessoa aprovar um plano.

Há duas entrevistas, e elas não se confundem:

- **O levantamento de contexto do produto** (`references/levantamento.md`): quem usa, para fazer o quê, por que meio e em que ambiente. Começa por quinze perguntas essenciais e abre o resto conforme as respostas. Faz-se uma vez por projeto e fica gravado no arquivo de contexto do produto, junto das premissas de desenho que saem dele (`references/do-contexto-ao-desenho.md`). Se esse arquivo não existe, o levantamento é o primeiro trabalho, antes de qualquer outro.
- **A entrevista do pedido**: que tela, que profundidade, que ferramentas. Faz-se a cada chamada, e é o que os passos abaixo descrevem.

A ordem é fixa:

1. **Entender o pedido.** Diga em uma ou duas linhas o que entendeu que foi pedido. Leia o arquivo de contexto do produto e o que mais o projeto tiver escrito (linha visual, régua, práticas próprias), para não perguntar o que está respondido. Sem arquivo de contexto, diga isso e proponha o levantamento. Se o pedido contraria uma premissa confirmada, pare e pergunte se a premissa se mantém ou se o contexto é atualizado. Ler não é executar: nenhuma análise sai dessa leitura ainda.
2. **Entrevistar.** De duas a três perguntas por vez, com a ferramenta de perguntas quando houver, e esperar a resposta. Uma rodada é o normal; a segunda, só se a resposta abrir uma lacuna que muda o trabalho. Não despeje questionário e não pergunte o óbvio: afirme a leitura provável e peça a correção. O que a entrevista precisa fechar:
   - o alvo (que tela, que arquivos, que endereço) e o que fica de fora;
   - a situação, de A a E, e a profundidade (revisão ou crítica completa);
   - o modo da tela, se o contexto do produto não o define;
   - o que mudou no produto ou no público desde o último levantamento;
   - o que não pode mudar e o que faria o resultado parecer errado;
   - o formato da entrega e para quem ela vai;
   - as ferramentas opcionais que a pessoa quer (seção "Ferramentas opcionais");
   - quando o pedido chega à identidade, a skill de estética: diga que a recomendada é a frontend-design, que ela não é obrigatória, e pergunte se a pessoa quer essa, outra ou nenhuma (`references/estetica.md`, seção 3).
3. **Apresentar o plano de trabalho.** Curto, nesta ordem: o alvo; a situação e a profundidade; a faixa de risco do pedido (baixa, média ou alta), com o motivo em uma linha e quem precisa ler a tela antes de publicar (`references/faixa-de-risco.md`); os passos; as referências que serão aplicadas e as que não serão, com o motivo; as ferramentas opcionais, cada uma com sim ou não; o que será entregue; o que não será testado; as decisões que continuam com o dono do produto.
4. **Esperar o sim.** Só a aprovação explícita do plano libera a execução. Correção ao plano gera plano novo, inteiro.
5. **Executar e entregar.** Se, no meio, o trabalho pedir algo fora do plano (outro alvo, outra ferramenta, uma mudança de identidade), pare e diga, em vez de seguir.

Sem pessoa para responder (execução agendada ou sem acompanhamento), entregue o plano com as premissas marcadas e pare ali.

**Caminho curto.** A entrevista é dispensada, e o plano cabe em uma linha com um sim, só quando as quatro condições abaixo valem ao mesmo tempo:

1. o projeto já tem o contexto do produto, a linha visual e a régua escritos;
2. o pedido mexe em uma tela ou um componente só, e se limita a um texto ou rótulo, a um atributo de acessibilidade ou à correção de um defeito já apontado, sem fluxo novo, sem ato sem volta novo e sem mudar valor com nome, e o pedido é de faixa de risco baixa;
3. o arquivo e a mudança esperada estão ditos no pedido, sem margem para duas leituras;
4. nenhuma ferramenta opcional vai rodar.

Mesmo no caminho curto, a skill diz em uma linha o que vai fazer e espera o sim. Fora dessas condições, valem os cinco passos.

## As oito regras que não se negociam

0. **Entrevista e plano aprovado antes de qualquer execução** (seção anterior).
1. **O leitor mais frágil define o mínimo de toda tela**, e não só da tela dele. Ele sai do levantamento de contexto e é confirmado pelo dono. Sem esse leitor escrito, não se desenha.
2. **Nenhuma tela nasce antes da linha visual do projeto**. Se ela não existe, o primeiro trabalho é chegar a ela com o dono do produto (`references/identidade.md` e `assets/molde-linha-visual.md`).
3. **A tela responde a uma pergunta, no primeiro bloco**, em estrutura e não em parágrafo.
4. **Todo texto de tela é escrito para quem ainda não domina o produto**.
5. **O modo da tela define quanta expressão cabe nela.** São quatro: persuadir (o leitor decide e age: página de apresentação, preço), operar (o leitor cumpre uma tarefa: aplicação, painel, cadastro), ler (o leitor entende algo: documento, relatório, pauta) e mostrar (o leitor está diante do próprio trabalho: portfólio, galeria). Em operar e ler, a identidade entra por tipo, paleta, densidade e um gesto próprio, e nunca muda o lugar das coisas nem o jeito de um controle funcionar. O modo é da tela, e não do produto. Quando uma tela junta dois modos (ler um parecer e registrar a decisão), valem os limites do mais restrito. Persuadir vale só para página pública de apresentação, de aquisição ou de preço, nunca para decisão interna sobre dado do produto.
6. **Passar na régua não é o pronto de uma tela.** O pronto é a régua, as práticas e a leitura a frio, na tela aberta de verdade. Se a sessão não consegue abrir a tela, ou não tem dado para mostrar todos os estados, é proibido simular a leitura a frio a partir do código: a entrega sai como "conferida só em código", com o roteiro para alguém capturar os estados que faltam e com toda conferência visual listada em "o que não foi testado".
7. **Toda entrega diz o que não foi testado.** Leitura por modelo não substitui leitura por pessoa. A faixa de risco do pedido diz quando a pessoa é necessária: em pedido de faixa média ou alta, a entrega abre dizendo quem precisa ler a tela antes de publicar e se isso foi feito. A skill informa e registra; publicar é decisão do dono.

## Como trabalhar

Descubra primeiro em qual das cinco situações o pedido cai.

### A. Projeto sem regras de interface

Nesta ordem, cada passo com a confirmação do dono do produto antes do seguinte:

1. O levantamento de contexto (`references/levantamento.md`), gravado no arquivo de contexto do produto.
2. O que sai dele (`references/do-contexto-ao-desenho.md`): as derivações, entre elas o leitor mais frágil, o perfil da régua e o modo de cada tipo de tela, e de oito a quinze premissas de desenho, confirmadas uma a uma.
3. A régua do projeto, a partir de `references/regua.md`, com cada número mantido ou ajustado e o motivo.
4. A linha visual, seguindo `references/identidade.md` e a etapa estética (`references/estetica.md`): a pergunta sobre a skill de estética, o briefing, as direções em tela real e a escolha do dono olhando.

A sessão propõe, com posição e motivo. Quem decide é o dono.

### B. Desenhar ou mudar uma tela

1. Leia a linha visual e a régua do projeto. Documento próprio do projeto vale no lugar das referências desta skill onde os dois divergirem.
2. Escreva o resumo da tela antes de desenhar, em até oito linhas: as premissas do produto que valem para ela, pelo número; quem chega e em que cena; a pergunta que a tela responde ou a tarefa que ela conclui; o modo; o conteúdo real que ela carrega, com o menor, o típico e o maior caso; os estados que importam (primeira vez, vazio, carregando, erro, sucesso, sem permissão); o que não pode mudar; o que ficou para o dono decidir. O que faltar aqui devia ter sido fechado na entrevista: se ainda falta, o plano volta ao dono, em vez de a sessão supor.
3. Desenhe aplicando as referências que a tela pede (tabela ao fim). Toda decisão que foge do padrão cita a premissa que a justifica; decisão sem premissa e sem regra por trás é escolha da sessão, e é dita como tal.
4. Abra a tela de verdade, com dado realista, e tire a imagem em duas larguras, uma de computador e uma estreita.
5. Faça a leitura a frio sobre a imagem, sem o código aberto (`references/leitura-a-frio.md`).
6. Entregue por exceção, como manda `assets/molde-tabelas-de-entrega.md`: à vista, só o que não cumpre, o que cumpre em parte e o que não foi conferido, por gravidade; o que cumpriu vai recolhido numa linha.

### C. Revisar uma tela que já existe

Dois níveis, e o pedido diz qual:

- **Revisão**: passos 4 a 6 da situação B. Cada defeito vai com a prática ou a pergunta que descumpre, o que se vê, a gravidade e a correção.
- **Crítica completa**: a revisão mais `references/critica.md` (dez heurísticas com nota, carga de leitura, lentes de leitor). Para tela importante, antes de ir a público.

Quando a revisão é sobre código, e não sobre imagem, devolva cada achado com arquivo e linha.

A tela é conferida contra as regras da skill e contra as premissas do produto. Quando a revisão cobre um produto ou várias telas, as melhorias são ordenadas pela gravidade e pela exposição que o contexto dá a cada defeito, e cada uma diz que regra ou premissa descumpre, quem atinge e em que tarefa (`references/do-contexto-ao-desenho.md`, seção 8).

Gravidade, em quatro graus: **impede** (a pessoa não conclui a tarefa), **atrapalha** (conclui com dificuldade ou erra), **incomoda** (há contorno) e **acabamento**. Na dúvida entre dois, pergunte: a pessoa pediria ajuda por causa disso? Se sim, é pelo menos "atrapalha".

Não corrija identidade numa revisão: se o defeito é da linha visual, proponha a mudança nela, ao dono.

### D. Chegar a uma identidade, ou trocá-la

Siga `references/identidade.md` e `references/estetica.md`. Antes das direções, pergunte ao dono com que skill de estética ele quer trabalhar: a recomendada é a frontend-design, da Anthropic, e ele pode indicar outra ou nenhuma. Premissa e régua vencem a orientação estética, e todo conflito fica registrado. O resultado é a linha visual preenchida e aprovada pelo dono, com os pares de cor medidos contra a régua, aplicada e conferida no produto, e não só na tela de teste.

### E. Avaliação vinda de fora

Quando alguém traz uma avaliação externa de uma tela (de pessoa ou de outro modelo), trate cada achado um por um: aceito, adaptado ou recusado, com o motivo, e nenhum sem destino. Quem avalia de fora erra por falta de contexto e acerta justamente por não ter contexto. Confira cada achado contra o produto antes de aceitar, e transforme o que for aceito em prática escrita no documento do projeto.

## Ferramentas opcionais

Nenhuma roda sem a pessoa dizer sim no plano. Ofereça as que fazem sentido para o alvo, com uma linha sobre o que cada uma acrescenta e o que custa.

| Ferramenta | O que acrescenta | O que custa |
|---|---|---|
| Régua do projeto, quando ele tem a sua | Confere os mínimos por ferramenta | Nada: é do projeto |
| Leitura a frio por um segundo modelo | Olhar sem contexto, que acha o que quem desenhou não vê | A pessoa leva as imagens ao outro modelo e traz a resposta |
| Detector da Impeccable (`references/detector.md`) | Sinais de tela genérica e defeitos de tipografia e de renderização que a régua não mede | Baixa e executa um programa de terceiros; pede a tela aberta para as regras de renderização |
| Crítica completa (`references/critica.md`) | Dez heurísticas, carga de leitura e lentes de leitor | Mais tempo e um relatório mais longo |
| Skill de estética (`references/estetica.md`) | Propõe as direções visuais a partir do briefing que a Cold Read monta. A recomendada é a frontend-design, da Anthropic; o dono pode indicar outra ou nenhuma | Precisa estar instalada na sessão. Sem ela, as direções saem só do método de identidade |

## Arquivos

| Arquivo | Quando ler |
|---|---|
| `references/levantamento.md` | Quando o projeto não tem o arquivo de contexto do produto, ou quando o produto ou o público mudou |
| `references/levantamento-completo.md` | Na segunda passada do levantamento, depois das quinze essenciais |
| `references/do-contexto-ao-desenho.md` | Ao tirar derivações e premissas das respostas, ao propor melhorias de um produto, e quando um pedido contraria o contexto |
| `references/faixa-de-risco.md` | Ao montar o plano de todo pedido que desenhe, mude ou revise tela |
| `references/regua.md` | Ao montar a régua de um projeto e ao conferir uma tela contra os mínimos |
| `references/praticas-de-tela.md` | Grupos A, C, D, E e F em toda tela. Grupo B, só em tela de acompanhamento ou de fluxo. G, quando há navegação entre telas. H, só com gráfico ou tabela de dados. I, só em tabela de trabalho, filtro ou operação longa. J, só em tela de leitura para decisão |
| `references/texto-de-tela.md` | Sempre que a tela tiver texto novo ou alterado |
| `references/formularios-e-estados.md` | Seções 1 a 3, só quando há campo, envio ou ato que grava. Seções 4 e 5, em toda tela com dado |
| `references/acessibilidade.md` | Em toda tela com controle; obrigatório em revisão de código |
| `references/identidade.md` | Situações A e D, e quando a tela pede algo que a linha visual não previu |
| `references/estetica.md` | Situações A e D, antes das direções, e quando o dono pede que uma tela fique mais bonita ou marcante |
| `references/critica.md` | Crítica completa (situação C) |
| `references/leitura-a-frio.md` | Ao fim de toda tela, antes de entregar |
| `assets/molde-contexto-do-produto.md` | Para o projeto preencher, no levantamento |
| `assets/molde-linha-visual.md` | Para o projeto preencher |
| `assets/molde-tabelas-de-entrega.md` | Em toda entrega de tela |
| `references/detector.md` | Só quando a pessoa aceitar o detector no plano |
| `FONTES.md` | Para saber de onde veio cada parte e a licença de cada fonte |
| `LICENSE` | A licença desta skill (MIT) |

## Limites desta versão

Não cobre aplicativo nativo de celular, desempenho de carregamento, regras de uma tecnologia específica, idiomas escritos da direita para a esquerda, nem movimento como linguagem (animação elaborada). Para esses, use uma fonte própria e cite-a. As práticas dos grupos A a F nasceram de um projeto só; as de formulário, acessibilidade e identidade vêm de fontes externas, em paráfrase; as dos grupos I e J e as regras A-26 a A-30 vêm de uma segunda opinião de outro modelo, sem leitura da fonte primária. O levantamento de contexto e as regras de `do-contexto-ao-desenho.md` foram enriquecidos por uma segunda opinião de outro modelo e ainda não foram aplicados a um produto. A etapa estética foi usada uma vez, no manual desta skill. A faixa de risco ainda não foi aplicada a um produto. Nenhuma dessas partes foi provada em uso continuado por este autor.
