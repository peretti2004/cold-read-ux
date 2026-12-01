# Práticas de tela

Cinquenta e quatro práticas, em dez grupos. Leia só os grupos que a tela pede: A, C, D, E e F sempre; os outros, conforme a tabela de arquivos do `SKILL.md`. Cada uma tem a regra, o defeito real que a originou e como se confere. "Por ferramenta" quer dizer que dá para automatizar; "por revisão", que vai na tabela da entrega.

Origem dos grupos A a F: avaliação de uma tela de acompanhamento de projeto por um leitor sem contexto, tratada achado por achado, e depois estendida às telas de uma aplicação. As práticas foram generalizadas a partir desse caso; onde a generalização ainda não foi provada em outro projeto, vale como hipótese. Os grupos G e H vêm de fontes externas, em paráfrase. Os grupos I e J vêm de uma segunda opinião de outro modelo e do projeto de origem, sem leitura de fonte primária, e valem como hipótese (`FONTES.md`).

## A. Contexto e primeiro bloco

**P-01. A tela diz o que é e para quem, na primeira linha.**
Defeito de origem: o cabeçalho usava o vocabulário interno do projeto, e quem estava de fora não achava uma linha dizendo o que era o produto.
Confere-se: por revisão.

**P-02. O primeiro bloco responde à pergunta da tela, em estrutura.**
Até três perguntas, nesta ordem quando couberem: onde estamos, o que falta, o que espera decisão. Um conceito por linha ou por bloco.
Defeito de origem: seis conceitos espremidos num parágrafo de abertura.
Confere-se: por revisão.

**P-03. Todo número diz a sua base.**
Ao lado de toda contagem "x de y", a tela diz o que ficou fora de y. Dois números de bases diferentes nunca ficam lado a lado sem isso. A parte de tamanho desconhecido aparece como tal, com o seu próprio número.
Defeito de origem: "39 de 46 critérios" ao lado de "9 de 35 entregáveis". O primeiro media só a parte já detalhada, e o leitor entendia 85% pronto.
Confere-se: por revisão.

**P-04. A legenda fica junto do que explica e só mostra o que a tela usa.**
Defeito de origem: duas faixas de legenda com oito símbolos antes de qualquer conteúdo, uma delas ensinando um estado que nenhum item usava.
Confere-se: por ferramenta (nenhum estado na legenda sem ocorrência na tela); a posição, por revisão.

**P-05. Quando há duas telas do mesmo assunto para públicos diferentes, cada uma diz qual é e aponta a outra.**
Defeito de origem: a tela de controle interno foi avaliada como se fosse a de apresentação, porque nada nela dizia a diferença.
Confere-se: por ferramenta (a presença do link) e por revisão.

## B. Posição e sequência

**P-06. Tela de acompanhamento mostra a travessia inteira e o ponto em que estamos.**
Uma faixa sempre visível, com as etapas na ordem real e a etapa atual marcada por texto ("estamos aqui"), e não só por cor.
Confere-se: por revisão.

**P-07. A ordem em que as coisas aparecem é a ordem lógica, nunca a do código ou do cadastro.**
O que vem depois do fim do ciclo aparece fora do fluxo principal, com desenho diferente e rótulo.
Confere-se: por revisão.

**P-08. A visão do todo vem primeiro.**
A tela abre na visão que mostra o conjunto. Abas são poucas, e o nome de cada uma diz a pergunta de negócio que ela responde.
Defeito de origem: a árvore do projeto estava na sexta aba.
Confere-se: por revisão.

**P-09. Sequência é desenhada como sequência, e a natureza de cada passo é distinta no desenho e no texto.**
Separe ao menos: trabalho da equipe, marco, e espera por decisão ou por terceiro. A espera fora do controle da equipe é a que leva destaque.
Confere-se: por revisão.

**P-10. Histórico não entra na linha do estado.**
O estado em até duas linhas; o histórico recolhido, a um clique.
Defeito de origem: o item atual tinha onze linhas narrando entregas do dia.
Confere-se: por revisão; teto de tamanho no campo, quando houver.

## C. Linguagem e camadas

**P-11. Duas camadas: negócio à vista, rastro técnico recolhido.**
Na camada visível, a frase de negócio. O rastro (arquivo, teste, número de mudança, versão) fica atrás de um "mostrar evidência", fechado por padrão e aberto por clique. O rastro não some, só desce uma camada. Em tela de leitura para público externo, o rastro técnico não aparece.
Confere-se: por ferramenta, com lista de termos proibidos na tela de público externo; por revisão nas demais.

**P-12. A camada visível usa a palavra comum.**
O projeto mantém uma tabela de tradução: como a equipe fala, como a tela diz. Rótulo não inventa etapa, cargo nem órgão que não existe no projeto.
Confere-se: por revisão.

**P-13. Papel se chama pelo que a pessoa faz.**
Apelido interno de papel não vai a tela de público externo.
Confere-se: por ferramenta (lista de termos proibidos).

**P-14. Decisão de negócio e tarefa de operação nunca ficam na mesma lista.**
A lista de decisões de direção é a única que vai à tela de apresentação.
Confere-se: por revisão.

**P-15. Todo bloco que abre nasce fechado, e nada sensível ou de higiene interna aparece em tela que pode ser apresentada.**
Confere-se: por ferramenta (nenhum bloco aberto por padrão).

## D. Coerência dos sinais

**P-16. Estado que parece contradizer a evidência diz o motivo na mesma linha.**
Defeito de origem: item com todos os critérios cumpridos e situação "em andamento", sem a frase do porquê.
Confere-se: por ferramenta onde o dado permite; por revisão no resto.

**P-17. Conta que o leitor vê fecha à vista.**
Onde a conta aparece, a tela diz o que entra e o que não entra nela.
Confere-se: por revisão.

**P-18. Todo estado é escrito, inclusive o vazio, o erro e o beco sem saída.**
Grupo sem conteúdo diz que está vazio e o que falta ali.
Confere-se: por revisão, na pergunta 8 da leitura a frio.

**P-19. Depois de qualquer ato, a tela diz o que foi gravado.**
A regra do ato sem volta (aviso antes, nome do ato no botão, recibo depois) está em `formularios-e-estados.md`, F-19.
Confere-se: por revisão, na pergunta 9 da leitura a frio.

## E. Desenho

**P-20. Tamanho visual proporcional ao tamanho real.**
Barra que compara conjuntos de tamanhos diferentes mostra a diferença.
Confere-se: por revisão.

**P-21. Nenhuma informação repetida em duas linhas seguidas.**
Confere-se: por revisão.

**P-22. Diagrama de estrutura cabe inteiro, ligado, sem quebrar em fileiras, e nenhum nó aparece duas vezes.**
Confere-se: por imagem, em duas larguras de computador.

**P-23. Nenhum texto do produto cortado no meio da palavra.**
Vale para rótulo, título e nome que o próprio produto escreve: aparece inteiro, em até três linhas, e se não cabe o nome é que está longo, e propõe-se um mais curto. Dado que vem de fora e não se pode encurtar segue a F-23.
Confere-se: por ferramenta (reticência de corte) e por imagem.

**P-24. A fonte que o desenho declara é a fonte que o leitor vê.**
Fonte servida pelo próprio produto ou embutida no arquivo, sem depender de endereço externo.
Confere-se: por ferramenta.

**P-25. Hierarquia de tamanhos que se enxerga, e nenhum estilo declarado sem uso.**
O tamanho de destaque existe para o número que responde à pergunta da tela, em um lugar só. Número em coluna usa algarismos de mesma largura, para as casas alinharem.
Confere-se: por ferramenta (estilo declarado e não usado).

## F. O que preservar

**P-26. Correção não apaga o que já funciona.**
Antes de mudar, liste o que a tela faz bem e que nenhuma correção pode perder. No caso de origem: paleta sóbria de alto contraste, estado em cor, borda e símbolo ao mesmo tempo, e base em evidência real, sem maquiagem.

## G. Navegação e carga de leitura

**P-27. A navegação fica no mesmo lugar em todas as telas, e o lugar em que se está aparece marcado.**
Marcado por texto ou desenho, e não só por cor.
Confere-se: por imagem, comparando telas.

**P-28. O endereço da página guarda o estado.**
Filtro, aba, página e painel aberto ficam no endereço: dá para voltar, recarregar e mandar o link a outra pessoa e ver a mesma coisa.
Confere-se: na tela aberta.

**P-29. Voltar é previsível e devolve a tela como estava.**
Rolagem, filtro e o que foi digitado são preservados. A tela nunca joga a pessoa para o início sem avisar.
Confere-se: na tela aberta.

**P-30. Navegação é link de verdade.**
Abre em outra aba, aceita o clique do meio e o teclado. Janela sobreposta não é caminho principal de navegação.
Confere-se: por ferramenta, no código.

**P-31. Até quatro opções visíveis por decisão, e grupos de até quatro itens.**
O que passa disso é agrupado, ordenado ou recolhido.
Confere-se: por revisão.

**P-32. A pessoa nunca precisa lembrar de outra tela para agir nesta.**
O que ela precisa para decidir está à vista ou a um clique, sem sair.
Confere-se: por revisão.

**P-33. A complexidade aparece quando é necessária.**
O caso comum à vista; o raro, recolhido. Mesma regra do rastro técnico (P-11), aplicada a opções.
Confere-se: por revisão.

**P-34. Destino indisponível diz por quê.**
Item de navegação que a pessoa não pode usar aparece com o motivo, em vez de sumir sem explicação.
Confere-se: por revisão.

## H. Números em gráfico e em tabela

**P-35. O tipo de gráfico vem do tipo de dado.**
Tendência no tempo, linha; comparação entre categorias, barra; parte de um todo, barra empilhada de uma só série ou pizza de até cinco fatias; relação entre duas medidas, dispersão. Com menos de quatro pontos, um número com rótulo diz mais que um gráfico.
Confere-se: por revisão.

**P-36. O valor vai escrito junto do dado sempre que couber.**
Rótulo direto na barra ou no ponto poupa a viagem do olho até a legenda. O valor exato nunca depende só de passar o mouse. Em série densa, em que rotular cada ponto vira borrão, a legenda que acompanha o ponteiro é aceita se o teclado percorre os mesmos pontos e mostra o mesmo, e se a tabela da P-38 existe.
Confere-se: por imagem.

**P-37. Série nunca só por cor.**
Cor mais traço, textura ou forma, e a legenda junto do gráfico.
Confere-se: por imagem, em tons de cinza.

**P-38. Todo gráfico tem a tabela ou o resumo em texto ao lado ou a um clique.**
Quem usa leitor de tela, quem imprime e quem quer o número exato precisam dela.
Confere-se: por revisão.

**P-39. Eixo com unidade e escala legível; grade discreta.**
A grade não compete com o dado. Série temporal diz a granularidade (dia, semana, mês).
Confere-se: por imagem.

**P-40. Gráfico e tabela têm os mesmos estados de qualquer tela.**
Sem dado, carregando e erro são desenhados, e nunca um eixo vazio.
Confere-se: na tela aberta.

**P-41. Tabela que se compara tem ordenação visível e dita.**
A coluna e o sentido da ordenação aparecem; a ordem padrão é uma decisão, escrita, e não um acaso do banco.
Confere-se: por revisão.

## I. Tabela de trabalho, filtro e operação longa

**P-42. Tabela densa mantém o cabeçalho à vista na rolagem vertical e a coluna que identifica a linha na rolagem horizontal.**
Confere-se: na tela aberta.

**P-43. Alinhamento pelo tipo do dado.**
Texto à esquerda; número e moeda à direita, com o mesmo número de casas na coluna.
Confere-se: por imagem.

**P-44. Seleção de várias linhas traz a barra de ação em lote, com a contagem do que está selecionado.**
Confere-se: na tela aberta.

**P-45. Filtro diz quando age.**
Filtro que responde na hora age ao escolher. Filtro que custa segundos ou muda vários blocos tem botão "Aplicar". Há sempre um ato único de limpar filtros.
Confere-se: na tela aberta.

**P-46. A tela diz quanto está mostrando.**
"Mostrando x de y", e, com filtro, de quantos no total. É a P-03 aplicada à lista.
Confere-se: por imagem.

**P-47. Sem rolagem infinita onde há comparação por página ou linha de total.**
Confere-se: por revisão.

**P-48. Edição simultânea é tratada.**
Se outra pessoa mudou o registro enquanto o formulário estava aberto, a tela diz quem e o quê, e não grava por cima em silêncio.
Confere-se: na tela aberta.

**P-49. Operação que leva minutos sai do botão.**
Importação, fechamento e geração de relatório viram tarefa acompanhável, com estado, e a pessoa pode sair da tela e voltar.
Confere-se: na tela aberta.

## J. Leitura para decisão: corte, cenário e papel

**P-50. Toda tela de decisão diz o corte dos dados.**
A data e a hora da posição, a fonte e a versão do cálculo aparecem na tela e em cada página impressa.
Confere-se: por imagem.

**P-51. Realizado, estimado e simulado nunca se confundem.**
A natureza do número vai escrita, e não só em cor. Na comparação lado a lado (cenário contra cenário, período contra período), a variação aparece em valor e em proporção.
Confere-se: por imagem.

**P-52. Tela de leitura tem folha de impressão própria.**
Cabeçalho de tabela repetido em cada página, gráfico e bloco de decisão nunca partidos ao meio, controles de navegação fora do papel, e o contraste conferido em preto e branco. Quando a tela vai ser projetada, o fundo de estado em tinta muito clara é conferido na projeção, porque some em sala iluminada.
Confere-se: pela página impressa e pela projeção.

**P-53. Número de que as pessoas desconfiam mostra de onde veio, a um clique.**
A origem, a conta e o corte do dado ficam recolhidos junto do número, para quem quiser conferir sem sair da tela.
Confere-se: na tela aberta.

**P-54. Em operação crítica, a tela diz sobre quem ou sobre o quê se está agindo.**
O alvo do ato (a pessoa, o equipamento, o ambiente) fica num cabeçalho fixo, com um segundo identificador, e a unidade de medida fica junto do campo.
Confere-se: por imagem, em todas as etapas do ato.
