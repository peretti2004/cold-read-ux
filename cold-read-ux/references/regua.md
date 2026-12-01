# Régua: os mínimos e a lista de veto

A régua torna conferível o que, sem número, vira opinião. Cada valor abaixo é um padrão com faixa e motivo. O projeto escolhe o seu dentro da faixa, e a escolha é do dono do produto.

## 1. A pergunta que vem antes dos números

Quem é o leitor mais frágil, em que aparelho ele lê e em que situação? A resposta define a régua de toda tela.

Nesta tabela, o que é exigência da WCAG vem com o número do critério; o que passa disso é endurecimento desta skill ou do projeto, e é dito como tal. No projeto de origem a resposta foi: conselheiro ou patrocinador com 55 anos ou mais, no computador, e por isso ele adotou o perfil reforçado da WCAG (as diretrizes de acessibilidade para conteúdo web do W3C; nível AAA é o mais exigente). Para um leitor diferente, o número certo pode ser outro: o que a skill carrega é a pergunta e um ponto de partida.

## 2. Os mínimos

| Mínimo | Padrão | Faixa | Motivo e fonte |
|---|---|---|---|
| Contraste do texto contra o fundo | Dois perfis, e o leitor escolhe. **Base**: 4,5:1, e 3:1 em texto grande. **Reforçado**: 7:1, e 4,5:1 em texto grande | 4,5:1 a 21:1 | O perfil base é o critério 1.4.3 da WCAG 2.2 (nível AA); o reforçado é o 1.4.6 (nível AAA). O reforçado é obrigatório quando o leitor mais frágil tem 50 anos ou mais ou baixa visão, lê sob luz forte ou vê a tela projetada. Sem leitor definido, vale o reforçado. Recusar a exceção de texto grande é endurecimento que o projeto pode escolher, e não exigência da WCAG. Texto grande é o de 24 px ou mais, ou de 18,66 px ou mais em negrito |
| Contraste de borda de estado, traço, anel de foco | 3:1 contra as cores vizinhas | 3:1 a 21:1 | WCAG 2.2, critério 1.4.11, que mede contra as cores adjacentes, e não só contra o fundo |
| Menor texto da tela (legenda, selo, cabeçalho de tabela) | 14 px | 12 a 18 px | Decisão de projeto; a WCAG não fixa tamanho mínimo |
| Texto corrido | 16 px em tela de trabalho, 18 px em tela de leitura | 14 a 22 px | A tela de trabalho precisa caber tabela densa; a de leitura pode ser projetada |
| Caracteres por linha de texto corrido | até 80, com alvo de 60 a 75 em texto longo | 40 a 80 | Só o teto de 80 vem da WCAG 2.2, critério 1.4.8 (nível AAA), que tem outras exigências; o alvo é a faixa que as fontes de tipografia recomendam para leitura confortável. Só para texto corrido, nunca para tabela nem diagrama |
| Lado mínimo do que se clica, fora de frase | 44 px | 24 a 64 px | WCAG 2.2, critério 2.5.5 (reforçado); 24 px é o do critério 2.5.8 |
| Espaço entre dois alvos de toque | 8 px | 4 a 16 px | Evita o toque no vizinho; prática das diretrizes da Apple e do Material Design |
| Contorno de foco do teclado | visível, 3:1 contra as cores vizinhas | 3:1 a 21:1 | WCAG 2.2, critérios 2.4.7 e 1.4.11. O foco reforçado, com área mínima, é o critério 2.4.13 (nível AAA), e o projeto decide se o adota |
| Tamanhos em unidade relativa (rem) | sim | | Quem aumenta o texto do navegador aumenta a tela inteira |
| Zoom do navegador | nunca bloqueado; tela usável com o texto a 200% | | WCAG 2.2, critério 1.4.4 |

Razão de contraste é a relação entre a luz da cor mais clara e a da mais escura, de 1:1 (iguais) a 21:1 (preto no branco).

## 2b. Tipografia de leitura

Mínimos de legibilidade que não dependem de identidade. Fonte: regras de qualidade do detector da Impeccable, em paráfrase, ajustadas depois de uma segunda opinião para não dar falso defeito em tela densa (`FONTES.md`). São padrões de projeto, e não exigência da WCAG, salvo onde o critério é citado.

| Mínimo | Padrão | Motivo |
|---|---|---|
| Entrelinha | de 1,5 a 1,7 em texto corrido; de 1,15 a 1,3 em título curto; nunca abaixo de 1,3 em texto menor que 20 px | Linha apertada faz o olho perder a linha seguinte; título grande com entrelinha de texto se desmancha |
| Texto justificado | não usar em interface; alinhar à esquerda | Abre rios de espaço em branco entre as palavras, e o critério 1.4.8 da WCAG o recusa |
| Maiúsculas | só em rótulo curto, nunca em passagem longa | Lê-se pela forma da palavra, que a maiúscula apaga |
| Espaço entre letras | até 0,05 em a mais no texto corrido; até 0,10 em em rótulo curto em maiúsculas; aperto, só em título grande e sem as letras se tocarem | Altera o agrupamento natural das letras. A tela não pode quebrar quando o leitor aumenta o espaço por conta própria (critério 1.4.12) |
| Respiro do texto | da borda da janela, 16 px no computador e 12 px em tela estreita; dentro de cartão ou caixa de leitura, de 12 a 16 px; em célula de tabela e em selo, de 6 a 8 px na vertical e de 8 a 12 px na horizontal | Texto colado na borda parece cortado, mas o mesmo respiro de um cartão inviabiliza uma tabela densa |
| Título e o bloco que ele abre | mais espaço acima do título do que abaixo | O título pertence ao que vem depois |
| Passos da escala de texto | ao menos 1,25 vez entre o título da tela e o texto corrido; subtítulo de bloco pode ter passo menor, com peso e espaço fazendo a diferença | Sem isso a hierarquia não se enxerga; exigir o passo em todo degrau engessa a tela de operação |

## 3. Regras sem número

- **Nada depende de passar o mouse.** Passar o mouse só muda aparência. Informação em dica flutuante ou no atributo `title` é recusada: quem usa toque ou teclado não a vê. O que precisa abrir, abre por clique.
- **Fundo de estado é sempre tinta clara.** O texto escuro por cima carrega a leitura; fundo saturado grita igual para tudo.
- **Estado nunca só por cor.** Cor, palavra e marcador (símbolo ou tipo de borda) juntos, para quem não distingue cores e para a impressão.
- **Duas larguras.** Texto corrido em coluna de leitura; diagrama e tabela de comparação usam a largura da tela.
- **Valor com nome.** Cor, tamanho e espaço vêm de valores com nome (tokens); nenhum valor solto no código da tela.

## 4. Lista de veto

Formas de mostrar dado que a tela não usa. A lista padrão tem os itens que valem em qualquer produto; os do método do produto entram na lista do projeto.

| Item | Por que não |
|---|---|
| Semáforo saturado (verde, amarelo e vermelho cheios) | Diz aprovado e reprovado onde a tela só informa, e grita igual para o que é firme e para o que não é |
| Velocímetro | Gasta a tela com um número só e inventa uma faixa boa e uma ruim que ninguém declarou |
| Casa decimal que vende exatidão que não existe | O arredondamento nunca pode fabricar empate nem diferença |
| Fileira de cartões de indicador com ícone | Dá o mesmo peso visual a números de natureza diferente e não responde à pergunta da tela |
| Degradê e sombra decorativos, em operar e ler | Variação de cor ou de luz que não quer dizer nada. Em persuadir, vale o que a linha visual aprovada permitir |
| Chuva de etiquetas em pílula | Quando tudo leva etiqueta, nenhuma marca exceção |
| Percentual ou nota única que soma coisas de natureza diferente | Esconde a parte de tamanho desconhecido e o ponto em que a tela falha |
| Gráfico de pizza com mais de cinco fatias | Ninguém compara ângulos pequenos; barra resolve |
| Emoji no lugar de ícone | Muda de desenho em cada sistema e não segue a paleta |

Exemplos de itens que só fazem sentido pelo método do produto (no projeto de origem, índices que nunca se somam): gráfico de radar, barra empilhada entre índices, ordenação padrão por um índice só.

## 5. Como a régua vive no projeto

- Num arquivo de dados (YAML ou equivalente), com valor, faixa, justificativa, fonte e quem decidiu, para cada mínimo. Nenhum número dentro do código da ferramenta que confere.
- Conferida por ferramenta, com teste, na integração contínua quando houver.
- Com uma seção de pendências: o que hoje descumpre e ainda não foi corrigido aparece ali, com o item de trabalho que corrige. A ferramenta mostra a pendência sem falhar, e falha quando a pendência deixa de existir e continua listada.
- Dizendo, item a item, o que a ferramenta confere de fato, o que só acha pelo nome e o que não confere. Cumprir a conferência não prova que o defeito não existe.
