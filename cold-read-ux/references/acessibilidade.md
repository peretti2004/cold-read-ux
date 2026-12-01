# Acessibilidade além da régua

A régua cobre contraste, tamanho de texto, largura de linha e área de clique. Este arquivo cobre o resto: teclado, foco, leitor de tela, movimento e gesto. Leia em toda tela que tenha controle, e sempre em revisão de código.

Os critérios citados são da WCAG 2.2 (as diretrizes de acessibilidade para conteúdo web do W3C). Fontes das regras: Vercel, Web Interface Guidelines; UI UX Pro Max, regras de acessibilidade; Impeccable, referência de auditoria. Em paráfrase. Detalhe em `FONTES.md`.

Leitor de tela é o programa que lê a página em voz alta para quem não enxerga. Nome acessível é o texto que ele anuncia para um controle.

## 1. Estrutura

| # | Regra | Confere-se |
|---|---|---|
| A-01 | Usar o elemento certo antes de qualquer atributo de acessibilidade: botão para ato, link para navegação, rótulo para campo, tabela para dado tabular. Nunca um bloco genérico com clique | código |
| A-02 | Títulos em ordem, sem pular nível, com um só título principal por tela | código |
| A-03 | O primeiro link da página é "Pular para o conteúdo", visível quando recebe o foco | código |
| A-04 | Imagem com sentido tem texto alternativo; imagem decorativa tem texto alternativo vazio e fica escondida do leitor de tela | código |
| A-05 | Botão só com ícone tem nome acessível. Ícone ao lado de texto visível fica escondido do leitor de tela | código |
| A-06 | A ordem em que o teclado e o leitor de tela percorrem a página é a ordem visual | tela |

## 2. Teclado e foco

| # | Regra | Confere-se |
|---|---|---|
| A-07 | Tudo o que se faz com o mouse se faz com o teclado | tela |
| A-08 | Nunca tirar o contorno de foco do navegador sem pôr outro, visível, no lugar. O contraste do contorno está na régua | código, tela |
| A-09 | Barra fixa, rodapé fixo e aviso sobreposto nunca escondem por inteiro o controle que tem o foco (critério 2.4.11, nível AA). O alvo é não cobrir nenhuma parte dele (critério 2.4.12, nível AAA) | tela |
| A-10 | Janela sobreposta: ao abrir, o foco entra nela; a tecla Tab fica dentro; Esc fecha; ao fechar, o foco volta a quem abriu. Sempre há um jeito visível de fechar | tela |
| A-11 | Depois de trocar de página dentro da aplicação, o foco vai para o conteúdo principal | tela |
| A-12 | Foco automático ao abrir a tela, só em tela de computador e só no campo principal | código |

## 3. O que muda sem a pessoa pedir

| # | Regra | Confere-se |
|---|---|---|
| A-13 | Mudança que acontece sozinha (validação, aviso, contagem que mudou) é anunciada ao leitor de tela como frase completa, sem tirar o foco de onde está | código |
| A-14 | Aviso nunca rouba o foco | tela |
| A-15 | Conteúdo que se move sozinho por mais de cinco segundos tem como pausar, parar ou esconder (critério 2.2.2) | tela |

## 4. Movimento

| # | Regra | Confere-se |
|---|---|---|
| A-16 | Em operar e ler, movimento serve para mostrar mudança de estado, e não para enfeitar. Em persuadir, vale o que a linha visual aprovada permitir, mantida a regra A-17 | revisão |
| A-17 | Quem pediu menos movimento no sistema recebe a mesma informação sem a animação, e não uma tela sem retorno | código, tela |
| A-18 | Animação pode ser interrompida: a tela responde à pessoa no meio dela | tela |

## 5. Gesto, toque e zoom

| # | Regra | Confere-se |
|---|---|---|
| A-19 | Arrastar, deslizar e pinçar têm sempre uma alternativa por clique e por teclado (critérios 2.5.7 para arrastar, 2.5.1 para deslizar e pinçar, 2.1.1 para o teclado) | tela |
| A-22 | Nada exige precisão fina: ícone pequeno e borda fina têm área de clique maior que o desenho | tela |

## 6. Cor e estado

| # | Regra | Confere-se |
|---|---|---|
| A-23 | Informação nunca só por cor (critério 1.4.1). A forma que esta skill adota, cor com palavra e marcador, está na régua e vai além do que o critério exige | tela |
| A-24 | Tema escuro, quando existe, tem o contraste medido à parte. Passar no claro não prova o escuro | código |
| A-25 | Ajuda e navegação mantêm a mesma ordem relativa em todas as telas (critérios 3.2.3 e 3.2.6). A posição na tela é a prática P-27 | código |

## 7. Estrutura de dado, estado e sessão

Regras vindas de uma segunda opinião de outro modelo, com os critérios conferidos pelo número, sem leitura de outra fonte (`FONTES.md`).

| # | Regra | Confere-se |
|---|---|---|
| A-26 | A página declara o idioma principal, e trecho em outro idioma é marcado, para o leitor de tela usar a pronúncia certa (critérios 3.1.1 e 3.1.2) | código |
| A-27 | Tabela de dados tem título acessível, cabeçalho de coluna e de linha marcados como tal, e a coluna ordenada declara a ordenação (critérios 1.3.1 e 4.1.2) | código |
| A-28 | O que a tela mostra, o código declara: erro e ajuda ligados ao campo, campo inválido marcado, bloco que abre dizendo se está aberto, item atual da navegação e da etapa marcado como atual (critérios 1.3.1 e 4.1.2) | código |
| A-29 | A 320 px de largura, nada pede rolagem nas duas direções, salvo tabela de dados e diagrama (critério 1.4.10). Altura fixa nunca corta texto quando o leitor aumenta entrelinha, espaço de parágrafo, de letra e de palavra (critério 1.4.12) | código, tela |
| A-30 | Sessão que expira avisa antes e deixa estender com um ato simples, sem perder o que foi preenchido (critério 2.2.1). Entrar no sistema nunca depende de teste de memória ou de transcrição: aceita gerenciador de senha, colar e código ou link de acesso (critério 3.3.8) | tela |
| A-31 | Vídeo tem legenda, e áudio tem transcrição (critérios 1.2.1 e 1.2.2). Todo alerta sonoro tem um equivalente visual que permanece na tela | código, tela |

Zoom, texto a 200% e espaço entre alvos de toque estão na régua, e não aqui.

## 8. O que este arquivo não prova

Cumprir a lista não é o mesmo que testar com leitor de tela nem com pessoa que depende dele. Diga, na entrega, o que foi conferido no código, o que foi conferido com o teclado na tela aberta e o que não foi testado.
