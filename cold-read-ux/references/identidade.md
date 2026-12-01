# Como chegar a uma identidade visual

A skill não traz identidade pronta. Traz o caminho para o projeto chegar à dele, e exige que o resultado fique escrito na linha visual. Leia nas situações A e D.

Fontes: Impeccable (contexto do produto, direção visual, cor, tipografia, layout, piso de acabamento); UI UX Pro Max (fluxo de sistema de design, botões de variação, documento mestre e exceções). Em paráfrase. Detalhe em `FONTES.md`.

## 1. O que precisa existir antes

Sem estas respostas, qualquer direção é palpite. Elas vêm do arquivo de contexto do produto (`levantamento.md`); o que faltar ali se pergunta ao dono e se grava lá.

1. **Quem usa, em que cena e para quê.** Inclui o leitor mais frágil, o aparelho e a luz do lugar.
2. **O que o produto faz que o vizinho não faz**, em uma frase.
3. **O que já é compromisso**: marca, nome, cores ou fontes que não podem mudar, material que já existe.
4. **O modo de cada tipo de tela** (persuadir, operar, ler, mostrar).
5. **O que faria o resultado parecer errado**, mesmo bem acabado.

## 2. Quanto a identidade pode entrar, por modo

| Modo | O leitor veio | A identidade entra por | Nunca muda |
|---|---|---|---|
| Persuadir | decidir e agir | composição, tipo de destaque, cor em área grande, imagem | a clareza do ato pedido |
| Operar | cumprir uma tarefa | tipo, paleta, densidade e um gesto próprio | o lugar das coisas, o modelo de navegação, o jeito de um controle funcionar |
| Ler | entender algo | a moldura (cabeçalho, margem, navegação) | a coluna de leitura e a orientação de onde se está |
| Mostrar | ver o próprio trabalho | quase nada: a interface recua | o trabalho em primeiro plano |

Tela que junta dois modos segue os limites do mais restrito (regra 5 do `SKILL.md`).

Teste para operar e ler: com o nome coberto, a tela ainda parece um produto da categoria dela, e a pessoa consegue fazer a tarefa? Se parece primeiro uma peça de estilo, a identidade passou do ponto.

## 3. As direções

1. **Liste o que a categoria sempre entrega** (o painel com cartões de indicador, o azul de confiança, o tema escuro "técnico") e o oposto previsível. Os dois são o vício: servem para saber o que o leitor espera e o que evitar, e não para escolher.
2. **Procure no mundo do público**, e não na categoria do software: os objetos, publicações, instrumentos e lugares que esse leitor conhece de cor. Um conselheiro lê ata, balanço e jornal; um operador de campo lê ficha, placa e planilha. Para cada um, anote por que conversa com o produto e como é (fundo e cores principais, vozes de tipo, o traço que o torna reconhecível).
3. **Monte duas ou três direções vindas do mundo do público**, além da referência da categoria do item 4. Antes de detalhar, faça a tabela dos três eixos abaixo, com um valor diferente por direção em cada eixo. Sem isso, a segunda e a terceira direção saem como a primeira com outra cor.

   | Eixo | Exemplos de valor |
   |---|---|
   | Modelo de espaço e de navegação | coluna única com trilha no alto; mestre e detalhe lado a lado; índice lateral com grade de trabalho |
   | O que lidera o primeiro bloco | quadro de decisão; tabela viva com filtro; linha da travessia com o ponto atual |
   | Voz de tipo e densidade | com serifa, arejada; sem serifa, padrão; sem serifa, instrumental e densa |

   Duas direções nunca usam a mesma família de tipo principal nem a mesma relação entre fundo e superfície. Cada direção traz: o mundo de onde vem, a primeira tela descrita pela estrutura (navegação, áreas de trabalho, o dado que se lê primeiro e os estados dele), o gesto próprio, e o risco dito com honestidade.
4. **Apresente sempre, ao lado das direções, a referência da categoria bem feita**, com a mesma ficha, inclusive o risco dela: parecer genérica e herdar os vícios de leitura do setor. É a porta do dono, que pode querer o familiar de propósito. A sessão não a favorece nem a sabota.
5. **As direções diferem na organização, e não só na cor**: é para isso que serve a tabela do item 3.
6. **Mostre em tela**, com o conteúdo real do produto e um estado que vale ver (um alerta, um vazio), nunca com blocos de enchimento. O dono escolhe olhando. Quem propõe a aparência de cada direção, o que ela pode decidir e como se registra um conflito com as premissas está em `estetica.md`.

## 4. Três botões, para calibrar com o dono

Cada um vai de 1 a 10. Servem para o dono dizer "mais" ou "menos" sem falar de CSS.

| Botão | Baixo (1 a 3) | Médio (4 a 7) | Alto (8 a 10) |
|---|---|---|---|
| Variação | centrado, mínimo, previsível | equilibrado | ousado, assimétrico |
| Movimento | quase nenhum, só mudança de estado | transições discretas | coreografia |
| Densidade | arejado | padrão | denso, de painel |

Em operar e ler, variação e movimento ficam baixos por padrão, e a densidade segue a frequência de uso: quem usa todo dia aguenta e prefere mais densidade do que quem abre uma vez por mês.

## 5. Do que a identidade é feita

**Claro ou escuro.** Escolhe-se pela cena de uso (quem, onde, com que luz), nunca pela categoria.

**Cor, por papel, e não por amostra.** A paleta nasce da lista de papéis: fundo e superfície elevada; texto principal e de apoio; ação, foco e seleção; bordas; sucesso, atenção, erro e informação; categorias de dado, se houver. Em operar e ler, cor codifica ação, estado, orientação e hierarquia, e é a raridade que dá força a um destaque. A cor do ato principal não é gasta em decoração. Texto de apoio sobre superfície colorida sai do matiz da superfície, e não de um cinza genérico. Todo par de texto e fundo é medido contra a régua antes de ser aprovado.

**Tipo, por papel.** Liste os papéis que a interface precisa (título de tela, título de bloco, texto, rótulo, dado, legenda) e o contraste entre eles: os passos de tamanho e de peso têm de ser evidentes sem ler o texto. Em operar e ler, uma família bem ajustada e uma escala fixa costumam bastar. Números em coluna usam algarismos de mesma largura. Fonte de largura fixa é para código, dado e medida, e não fantasia de "técnico".

**Espaço.** Agrupe por proximidade antes de pôr caixa ou enfeite. Grupos apertados por dentro e separação generosa entre eles; mais espaço acima de um título do que abaixo. Uma escala de espaçamento escrita, em vez de valores avulsos. Teste de apertar os olhos: com a tela borrada, ainda se vê o que é principal, o que é secundário e os grupos, nessa ordem?

**Forma e profundidade.** Declare uma vez: raios, fios, e se a elevação é por borda ou por sombra (as duas juntas no mesmo elemento é excesso). Profundidade só quando esclarece estado ou hierarquia.

**Marcadores e ícones.** Um conjunto só, desenhado em vetor, com o mesmo traço e o mesmo tamanho por nível. Emoji e símbolo de texto (losango, relógio, conjunto vazio) nunca entram no lugar de ícone ou de marcador de estado: trocam de desenho conforme a fonte do sistema, podem virar emoji colorido ou caixa vazia na impressão, e o leitor de tela os lê pelo nome do caractere. Ao lado de palavra visível, o marcador fica escondido do leitor de tela.

**O que o navegador desenha.** Seleção de texto, cursor, barra de rolagem, contorno de foco e sublinhado também são do produto: saem da paleta.

## 6. O que recusar por padrão

São os hábitos da categoria, e não proibições: o pedido do dono pode justificar qualquer um. Usar um deles sem ter decidido é sinal de que ninguém decidiu.

- Grade de cartões iguais, de ícone, título e texto, como estrutura da página; cartão dentro de cartão.
- O bloco de número grande com rótulo pequeno e estatísticas de apoio como abertura de tudo.
- Rótulo pequeno em maiúsculas acima de todo título.
- Numeração de seção (01, 02, 03) quando a ordem não é informação.
- Janela sobreposta para tarefa que não precisa interromper.
- Texto em degradê; vidro e desfoque como enfeite; brilho colorido em volta de caixa.
- Barra de cor em um lado só de uma caixa como único sinal de estado.
- Minigráfico, anel de progresso e retângulo arredondado com sombra no lugar de conteúdo.
- O degradê roxo e rosa e os demais sinais de página gerada.

## 7. De onde tirar opções

O repertório visual vem primeiro da skill de estética que o dono escolheu (`estetica.md`, seção 3). Quando ainda faltar opção para o passo 3, um catálogo ajuda. A UI UX Pro Max mantém um, com estilos nomeados, paletas e pares de fontes por tipo de produto e a lista do que evitar em cada categoria (fonte e contagens em `FONTES.md`). Use-o como lista de opções e de antipadrões. A escolha continua vindo do leitor, da cena e do modo: a recomendação por categoria é ponto de partida, e toda paleta tirada de catálogo é medida de novo contra a régua do projeto.

## 8. Como a identidade fica escrita

- **Um documento geral**, a linha visual do projeto (`assets/molde-linha-visual.md`), que é a única fonte da identidade.
- **Exceções por tela**, cada uma num trecho próprio, dizendo o que diverge do geral e por quê. Tela sem exceção segue o geral.
- **Valores com nome**, como manda a régua (seção 3): a linha visual lista os nomes e os valores.
- **O que é decisão do dono e o que é redação da sessão**, separados. Princípio que o dono não leu um a um vale como descrição do que ele aprovou, e não como decisão.
- **Refinar preserva; redesenhar troca.** Um ajuste mantém a identidade, o comportamento e o texto fora do pedido. Trocar a identidade é decisão do dono, e o documento geral é reescrito, nunca remendado.
