# Do contexto ao desenho

O levantamento junta respostas. Este arquivo diz o que fazer com elas: como uma resposta vira premissa, como a premissa vira decisão na tela e como o contexto ordena as melhorias de um produto que já existe. Leia depois do levantamento, e de novo sempre que for propor premissas ou melhorias.

## 1. A cadeia

Toda resposta que importa percorre cinco passos, e cada passo fica escrito:

1. **Resposta**, com a marca (sabido, suposto, não sei).
2. **Derivação**: o que a skill conclui juntando respostas (seção 2).
3. **Premissa de desenho**: uma frase que liga um fato do contexto a uma consequência que se pode conferir na tela (seção 6).
4. **Decisão na tela**: o número, a estrutura ou o texto que a premissa determina.
5. **Conferência**: como se verifica que a tela cumpre.

Exemplo com resposta sabida: "G-2: há pessoas de 50 a 64 anos (sabido: cadastro de clientes, 2026)" leva à derivação "perfil reforçado", que vira a premissa "Como parte do público tem 50 anos ou mais, todo texto tem contraste de 7:1 e nada fica abaixo de 14 px", que decide a paleta e a escala de texto, e se confere pela régua.

Exemplo com resposta suposta: "T-5: listas de até 50 itens (suposto)" vira a premissa "Como o volume é suposto, a lista é desenhada para 50 e não quebra com 500", que decide por tabela com paginação, e entra na lista do que validar.

Uma resposta que não chega a nenhuma premissa não muda o desenho. Ela fica no arquivo de contexto e não é citada.

## 2. O que a skill deriva das respostas

Devolvido ao dono para confirmar, sempre dizendo de que respostas saiu.

| # | Derivação | De que respostas sai |
|---|---|---|
| 1 | O leitor mais frágil, por conjunto de telas (seção 3) | G-1, G-2, G-3a, G-3b, G-5, G-6, G-8, M-2, M-4b, M-8 |
| 2 | O perfil da régua, base ou reforçado, e os números fora do padrão | G-2, G-3b, G-5, M-3, M-4b, M-8, R-2 |
| 3 | Os tipos de tela e o modo de cada um (seção 4) | N-0, N-3, N-5, G-1, G-7, T-1a, T-3 |
| 4 | As larguras e os aparelhos de teste, e o menor, o típico e o maior conteúdo | M-1, M-2, T-5, D-2 |
| 5 | Os estados que toda tela precisa ter | J-1 e G-3b (primeira vez); T-5 (vazio); M-5, T-9 e T-11 (carga, falha, desatualizado); T-3 e R-3 (sem permissão) |
| 6 | Claro ou escuro, e os três botões: variação, movimento e densidade | M-4b, N-0, G-4, G-5, G-8 |
| 7 | A política de erro, de rascunho e de volta: onde desfazer, onde confirmar com recibo, o que se guarda | N-2, T-4, T-6, T-7, M-5, R-6 |
| 8 | O pacto de vocabulário: termo da profissão ou palavra comum, onde entra legenda, a tabela de tradução | G-3a, G-6, E-5 |
| 9 | Quem vê o quê: o que muda por papel, o que nasce recolhido, o que não vai a projeção nem a papel | G-1, G-10, M-6, R-3 |
| 10 | Os compromissos e os vetos da identidade | R-1, R-4, R-5, G-9, E-3 |
| 11 | As lentes da crítica | G-1, G-3b, G-4, G-5, G-8, M-2 |
| 12 | O que a skill não cobre neste produto | M-1 (aplicativo nativo, programa instalado), N-6 (da direita para a esquerda), N-0 (jogo, mapa, vídeo ao vivo, animação pesada), M-3 (voz), Pub5-2 (uso sem rede) |
| 13 | A lista do que validar (seção 10) | Toda resposta marcada como suposta ou não sei |

## 3. Como escolher o leitor mais frágil

O erro comum é eleger um grupo vencedor para o produto inteiro e perder a restrição do outro.

1. **Mesma tela ou telas diferentes?** Se dois grupos usam telas separadas (G-1, T-1a), cada conjunto de telas tem o seu leitor mais frágil. Só se juntam grupos que abrem a mesma tela.
2. **Na tela compartilhada, vale o limite mais exigente em cada eixo**, mesmo que venha de grupos diferentes:
   - **Visual** (contraste, tamanho de texto, claro ou escuro): idade, baixa visão, luz forte, projeção.
   - **Motor** (alvo, espaço, gesto): uma mão só, luva, movimento, tremor, toque.
   - **De entendimento** (vocabulário, densidade, etapas): quem conhece menos o assunto, tem menos prática ou está sob mais pressão.
   - **De rede e de sessão** (rascunho, estados de falha): a pior conexão e a rotina mais interrompida.
3. **A lente principal da leitura a frio** é o grupo com mais restrições que impedem o uso naquela tela. Em empate, o dono escolhe.

Exemplo: um grupo de 65 anos, com muita prática, sentado ao computador, e um grupo de 22 anos em campo, no celular, sob sol e com uma mão só, na mesma tela. O contraste é o reforçado pelos dois motivos; o tamanho de texto é o que o primeiro pede; o alvo e a ausência de gesto de precisão são os que o segundo pede. A lente principal é o grupo em campo, e o registro diz que a tela carrega também o tamanho de texto do grupo mais velho.

## 4. Como escolher o modo de uma tela

O modo é de cada tipo de tela. Faça os testes na ordem; o primeiro que der sim define o modo.

1. **Persuadir?** Quem abre a tela ainda não decidiu aderir, contratar ou começar (G-7, escolha; ou N-3, tela de quem decide a compra), e o papel da tela é levar a um único ato.
2. **Mostrar?** O centro da tela é um trabalho ou resultado da própria pessoa, para ser visto por ela ou por outro (N-0, opção 4; G-10, mostra a tela; M-6, entrega final), sem edição naquele momento.
3. **Ler?** Para cumprir o papel da tela, a pessoa precisa entender, investigar ou julgar antes de agir, com nenhuma ou pouquíssima entrada de dado (N-0, opção 3; painel, parecer, pauta, documentação).
4. **Senão, operar.** A pessoa entra para executar, preencher, filtrar ou tratar registros.

Tela que mistura dois modos pesados (propaganda no meio de um formulário de trabalho, ou um parecer longo com um formulário de vinte campos) é dividida em duas, ou o modo secundário é recolhido. Se não for dividida, valem os limites do modo mais restrito (regra 5 do `SKILL.md`).

Pontos de partida para os três botões, de 1 a 10, a calibrar com o dono. São sugestão, sem fonte.

| Modo | Variação | Movimento | Densidade |
|---|---|---|---|
| Persuadir | 6 a 8 | 3 a 6 | 2 a 4 |
| Mostrar | 3 a 5 | 1 a 3 | 2 a 4 |
| Ler | 3 a 5 | 1 a 2 | 3 a 6 |
| Operar | 1 a 3 | 1 a 2 | 3 a 4 em uso raro; 7 a 8 em uso diário (G-4) |

## 5. O que a marca muda no desenho

Não existe tela com contraste em branco. Toda tela escolhe um número, e por isso "não sei" não pode cair em silêncio no padrão mais frouxo. A marca muda o desenho assim:

| Marca | Em pergunta de proteção (idade, acessibilidade, luz, consequência do erro: G-2, G-5, M-4b, N-2) | Nas demais (volume, vocabulário, aparelho, frequência) |
|---|---|---|
| Sabido | Desenha-se pelo que a evidência diz | Desenha-se pelo que a evidência diz |
| Suposto | Desenha-se pela suposição, com o padrão protetor quando a dúvida é para menos | Desenha-se com margem: a estrutura aguenta dez vezes o volume suposto, a legenda fica até validar |
| Não sei | **Padrão protetor**: perfil reforçado, alvo folgado, ato com volta ou com confirmação | Margem, e a pergunta vai à lista do que validar |

O padrão protetor é provisório. Sai quando o dono traz evidência em contrário, e a troca fica registrada.

## 6. As premissas de desenho

A premissa é a unidade de trabalho. Ela é o que o dono confirma, o que a tela cita e o que a revisão confere.

**Forma.** Uma frase só: "Como <fato do contexto>, a tela <consequência que se pode conferir>." Sem consequência conferível, não é premissa.

**Cada premissa registra:**

- o número (PR-01, PR-02, ...);
- as perguntas de origem;
- a marca, que é a mais fraca entre as das respostas de origem (uma resposta suposta torna a premissa suposta), ou "protetora", quando vem do padrão protetor;
- o que ela determina: a regra, o número ou a prática da skill;
- como se confere: pela régua, no código, na tela aberta ou por revisão;
- o que muda se estiver errada: a estrutura, um componente ou só a superfície.

**Sete tipos**, para nenhuma área ficar sem premissa: de régua (números), de estrutura (modo, primeira tela, sequência), de comportamento (erro, rascunho, confirmação), de linguagem, de visibilidade, de identidade e de escopo (o que a skill não cobre).

**Quantas.** De oito a quinze por produto. Mais do que isso, o dono não lê, e a tela não consegue citar. Junte as que determinam a mesma coisa e corte a que não muda nada.

**Confirmação.** As premissas voltam ao dono numa tabela só, da que mais muda o desenho para a que menos muda, com a marca à vista. Ele confirma, corrige ou recusa cada uma. Premissa recusada sai, e a resposta de origem é revista. Só depois disso se desenha.

**Onde ficam.** No arquivo de contexto do produto, seção de premissas. A régua e a linha visual do projeto nascem delas.

## 7. Como as premissas entram no desenho de uma tela

1. **O resumo da tela cita as premissas que valem para ela**, pelo número (passo 2 da situação B). Em geral, de quatro a oito.
2. **Toda decisão que foge do padrão da skill cita a premissa que a justifica.** "Alvo de 56 px (PR-04: uso com uma mão só)."
3. **Decisão sem premissa e sem regra da skill por trás é escolha da sessão**, e é dita como tal na entrega. O dono precisa saber o que saiu do contexto dele e o que saiu do gosto de quem desenhou.
4. **Premissa suposta deixa marca na tela entregue**: a entrega lista as decisões que dependem de suposição e o que muda se ela cair.
5. **Na revisão, a premissa é critério.** A tela é conferida contra as regras da skill e contra as premissas do produto. Uma tela pode cumprir a régua geral e descumprir a premissa do projeto.

## 8. Como o contexto ordena as melhorias de um produto que existe

Numa revisão, a gravidade diz quanto um defeito dói. O contexto diz em quantas pessoas, com que frequência e em que tarefa. Sem ele, um defeito num ato feito duzentas vezes por dia vale o mesmo que um numa tela aberta uma vez por ano.

**Exposição**, em três graus, tirada do levantamento:

- **Alta**: o defeito está numa das tarefas frequentes (T-1a) de um grupo que usa toda semana ou mais (G-4); ou num ato crítico (T-1b) de um produto em que errar custa caro (N-2, de 3 a 5); ou atinge o leitor mais frágil; ou está num ponto em que as pessoas já erram ou já saem do sistema (T-8, J-3).
- **Média**: tarefa ocasional, ou grupo que usa pouco, sem consequência grave.
- **Baixa**: tela rara, sem consequência.

**Ordem**, pela gravidade e pela exposição. A faixa 1 vem primeiro.

| Gravidade | Exposição alta | Exposição média | Exposição baixa |
|---|---|---|---|
| Impede | 1 | 2 | 3 |
| Atrapalha | 2 | 3 | 4 |
| Incomoda | 3 | 4 | 5 |
| Acabamento | 4 | 5 | 5 |

**Cada melhoria proposta traz:**

- o que se vê na tela;
- a regra da skill ou a premissa do produto que ela descumpre;
- quem é atingido e em que tarefa, com a pergunta de origem;
- a gravidade, a exposição e a faixa;
- a marca da premissa que a sustenta;
- a correção, e o tamanho dela: estrutura, componente ou superfície;
- o que não foi conferido.

**Três regras de honestidade:**

1. Melhoria de estrutura sustentada por premissa suposta vai com o aviso "validar antes de investir", e a suposição sobe na lista do que validar.
2. Melhoria que não se liga a nenhuma premissa nem a nenhuma regra é sugestão da sessão. Vai ao fim, separada, e nunca na faixa 1.
3. O que o levantamento apontou como dor (T-8, J-3, D-3, E-4) e a revisão não encontrou na tela também é resultado: diz-se que não foi encontrado e onde foi procurado.

A entrega de uma revisão de produto abre com as melhorias da faixa 1 e da faixa 2, e deixa as outras recolhidas.

## 9. Contradição, e a vida das premissas

**Trava de contradição.** Quando um pedido contraria uma premissa confirmada, a skill para antes de desenhar e diz, em uma frase: "Este pedido pede <X>, e o contexto confirmado diz <Y>, vindo de <pergunta>. Mantemos a premissa, ou atualizamos o contexto?" O dono decide. Se a premissa muda, o arquivo de contexto registra a data e o motivo, e a skill lista as telas já feitas que dependiam dela.

**Quando uma suposição é validada.** A resposta passa a sabida, com a evidência. A premissa herda a marca nova. Se a suposição cair, a premissa é reescrita, o dono confirma de novo, e a skill lista o que precisa ser refeito, da estrutura para a superfície.

**Quando o produto muda** (público novo, aparelho novo, tarefa nova), o levantamento é reaberto só nas perguntas atingidas, e as premissas que saíam delas são revistas.

## 10. Do suposto ao validado

**O que validar primeiro.** Para cada resposta suposta ou não sabida, dois juízos:

- **Alcance**, se estiver errada: estrutura (muda modo, divisão de telas, quem vê o quê, o perfil da régua ou o escopo), componente (muda uma área ou um fluxo) ou superfície (muda rótulo, legenda, ordem).
- **Dano**, se a tela sair errada: grave (impede o leitor mais frágil, provoca erro de consequência 3 a 5 em N-2, ou expõe dado), atrito alto (derruba a tarefa principal, gera chamado ou fuga para a planilha) ou atrito leve.

| Alcance | Dano grave | Atrito alto | Atrito leve |
|---|---|---|---|
| Estrutura | Validar antes | Validar antes | Desenhar e conferir |
| Componente | Validar antes | Desenhar e conferir | Desenhar e conferir |
| Superfície | Desenhar e conferir | Desenhar e conferir | Desenhar e conferir |

"Validar antes" quer dizer antes de fechar o desenho, e a lista tem no máximo cinco itens. Entre dois, vem primeiro o que se confere hoje com dado que já existe. "Desenhar e conferir" quer dizer desenhar com a premissa à vista e conferir no teste da tela pronta.

**O jeito mais barato e honesto de conferir.**

| Suposição sobre | No mesmo dia, com o que já existe | Com usuário real, em poucos dias | O atalho que engana | O que basta para virar sabido |
|---|---|---|---|---|
| Quem é o público (idade, papel, condição) | Cruzar o cadastro, ou perguntar a quem atende quem liga todo dia | Conversar com três a cinco pessoas que usaram na última semana, inclusive quem abriu chamado | Perguntar a quem comprou quem é o operador | Contagem da base ativa, ou confirmação direta com gente da ponta |
| O que ele sabe e como fala | Ler vinte chamados ou mensagens reais, anotando as palavras | Mostrar cinco rótulos e pedir: "com suas palavras, o que você espera achar aqui?" | Perguntar "você entende o termo X?" | Vinte registros de fala real, ou quatro de cinco pessoas explicando sem hesitar |
| Em que aparelho e ambiente usa | Olhar aparelho e largura de janela nos registros de acesso dos últimos trinta dias | Pedir a três pessoas que mostrem o lugar e o aparelho onde fazem a tarefa | Enquete de preferência, que mede desejo e não o aparelho da hora do aperto | Registro de acesso de trinta dias, ou três a cinco postos observados |
| Qual é a tarefa principal e a frequência | Tirar dos registros os atos mais executados e o volume de exportação | Pedir: "me mostre a última coisa que você resolveu aqui" | Pedir para ordenar funções por importância | Registro de eventos, ou o mesmo fluxo repetido em quatro de cinco sessões |
| Onde erra ou trava | Os dez motivos de chamado mais comuns, estornos e pontos de abandono | Observar em silêncio três a cinco pessoas fazendo uma tarefa real | Explicar a tela antes de a pessoa tentar | Erro localizado nos registros, ou duas pessoas travando no mesmo ponto sem ajuda |

**O roteiro de conversa com usuários reais.** A skill escreve; uma pessoa conduz. A skill nunca inventa a resposta de um usuário. Antes de escrever, ela pergunta ao dono quem do público real pode ser ouvido.

- **Alvo**: de três a cinco suposições da lista "validar antes", cada pergunta do roteiro dizendo que resposta do levantamento ela atualiza.
- **Duração**: de vinte a trinta minutos. Poucos minutos de abertura, a maior parte vendo a pessoa fazer a tarefa atual no aparelho dela, e o resto sobre episódios concretos do passado.
- **Abertura**: dizer que não há resposta certa, que o objetivo é achar onde a ferramenta atrapalha, e pedir para ver como a pessoa faz hoje.
- **Perguntas-modelo**: "Da última vez que você precisou fazer isso, onde estava e em que aparelho?"; "Pode me mostrar como fez o último, desde antes de abrir o sistema?"; "Como vocês chamam essa etapa no dia a dia?"; "Qual foi a última vez que deu errado, e o que aconteceu depois?"; "Quando aparece esse número, você confia ou confere em outro lugar?".
- **Proibido**: perguntar no futuro ou no condicional ("você usaria?"); mostrar a tela nova antes de ver como a pessoa faz hoje; ensinar, justificar ou defender o sistema (se ela não achar algo, esperar e perguntar o que esperava encontrar ali); perguntar gosto ("gostou das cores?"); ouvir o gestor no lugar de quem usa, ou ouvir quem usa com o chefe na sala.
- **Leitura do resultado**: cinco pessoas de um grupo servem para achar obstáculo repetido e vocabulário real, e não para calcular proporção de mercado.
