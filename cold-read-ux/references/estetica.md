# A etapa estética

A Cold Read cuida de a tela ser entendida e usada. Ela não traz gosto próprio. Esta etapa diz como o gosto entra: quando, quem o propõe, o que ele pode decidir e o que acontece quando ele contraria uma premissa. Leia nas situações A e D, e sempre que o dono pedir que uma tela fique mais bonita, mais marcante ou "com mais cara de produto".

Origem: um teste feito em 1 dez 2026 no manual desta skill, em que a mesma primeira tela foi desenhada três vezes, cada uma seguindo as instruções de uma skill de estética diferente, e o dono escolheu olhando. Nenhum texto dessas skills foi copiado para cá. Detalhe em `FONTES.md`.

## 1. Onde a etapa entra

Depois das premissas de desenho confirmadas e da régua do projeto definida. Antes de a linha visual ser escrita.

Ela não entra em revisão (situação C) nem no caminho curto. Se uma revisão mostrar que o defeito é de identidade, a skill propõe ao dono abrir a etapa, em pedido próprio.

## 2. Quem manda

A ordem é fixa, do que vence para o que cede:

1. as premissas de desenho confirmadas pelo dono;
2. a régua do projeto;
3. as regras da Cold Read de texto, formulário, estados e acessibilidade;
4. a orientação da skill de estética.

A estética decide o que as três primeiras deixam livre: paleta, famílias de tipo, composição do primeiro bloco, forma, o gesto próprio e o tom visual. Ela não muda a ordem do conteúdo, o texto da tela, o lugar das coisas em tela de operar ou de ler, nem nenhum mínimo.

Quando uma orientação estética contraria um dos três primeiros níveis, a skill não escolhe em silêncio. Ela registra o conflito nesta forma e mostra a tabela junto das direções:

| O que a skill de estética pede | O que isso contraria | Quem venceu | O que foi feito |
|---|---|---|---|
| Nenhuma legenda sob figura | Dado de exemplo tem de vir rotulado | A regra da Cold Read | O rótulo foi para dentro da moldura da figura |
| De 60 a 80 palavras por tela | Premissa: todo termo novo é explicado onde aparece | A premissa | O texto ficou do tamanho que a explicação pede |
| Uma seção por tela | Premissa: o guia é de consulta, com índice fixo | A premissa | A regra valeu só para a abertura |

As três linhas são do teste de origem. Uma direção com muitos conflitos não está errada: ela serve a outro tipo de tela, e a tabela mostra isso ao dono antes de ele escolher.

## 3. A pergunta sobre a skill de estética

Toda vez que a etapa abre num projeto pela primeira vez, a skill diz isto ao dono, com estas ideias e nesta ordem, e espera a resposta:

1. A Cold Read não propõe o gosto sozinha. Ela trabalha com uma skill de estética, que recebe o contexto do produto e propõe as direções visuais.
2. A recomendação é a **frontend-design**, da Anthropic. Ela não é obrigatória.
3. O motivo da recomendação, dito com o tamanho que ele tem: foi a escolhida pelo autor da Cold Read num teste com três skills, em um produto só, e foi a que aceitou a régua e as premissas sem conflito.
4. A pergunta: você quer usar a frontend-design, outra skill de estética (qual?), ou nenhuma?

Com a ferramenta de perguntas, são três opções, com a recomendada em primeiro lugar e marcada como recomendada. A resposta "tanto faz" vale como a recomendada, dito isso ao dono.

O que a skill faz com cada resposta:

- **frontend-design.** Confere se ela está disponível na sessão. Se não está, diz isso e pergunta se o dono vai instalá-la, se prefere outra ou se segue sem. A Cold Read nunca instala nem baixa uma skill por conta própria.
- **Outra skill.** O dono diz qual. A Cold Read lê as instruções dela como material de consulta e usa só a orientação estética. Programa que essa skill mande baixar ou executar é ferramenta opcional: entra no plano com o comando exato e só roda com o sim do dono, com as mesmas travas do detector (`references/detector.md`).
- **Nenhuma.** As direções saem só do método de `references/identidade.md`. A skill avisa que o repertório visual será o da própria sessão.

A resposta fica gravada na linha visual do projeto (campo "Origem estética"), com o nome da skill e a data. A pergunta não se repete no mesmo projeto, a não ser que o dono queira trocar.

## 4. O briefing estético

É o texto que a Cold Read monta e entrega à skill de estética. Sai inteiro do arquivo de contexto do produto e das premissas, e o dono o lê antes de as direções serem desenhadas. Sem ele, a skill de estética decide por categoria de produto, que é justamente o que se quer evitar.

| Campo | De onde vem |
|---|---|
| O produto e o que ele faz que o vizinho não faz | Contexto do produto |
| Quem usa, em que cena, e o leitor mais frágil | Derivações do levantamento |
| O modo de cada tela em jogo (persuadir, operar, ler, mostrar) | Derivações |
| O ato principal da tela de teste, e a saída leve, se houver | Resumo da tela |
| A tela de teste e o conteúdo real dela | Pedido |
| As premissas que tocam a aparência, pelo número | Premissas confirmadas |
| Os limites da régua: contraste, tamanho mínimo de texto, alvo de toque, largura de linha | Régua do projeto |
| Os compromissos que não mudam: marca, nome, cores, fontes | Linha visual ou contexto |
| O que faria o resultado parecer errado | Contexto do produto |
| Os três botões (variação, movimento, densidade) | `identidade.md`, seção 4 |
| O que a estética pode decidir e o que não pode | Seção 2 deste arquivo |

O briefing não leva dado pessoal nem informação confidencial do produto. Se a skill de estética usa ferramenta externa, vale a mesma regra para o que essa ferramenta recebe.

## 5. As direções

O método das direções está em `references/identidade.md`, seção 3, e não se repete aqui. Esta etapa acrescenta quatro exigências:

1. **A mesma tela real em todas as direções**, com o mesmo texto. Só assim o dono compara aparência, e não conteúdo.
2. **A abertura e um bloco denso.** Cada direção mostra a primeira tela e também um trecho de conteúdo pesado do produto (uma tabela, um formulário, uma lista longa). A abertura sozinha prova pouco: é no bloco denso que uma direção se sustenta ou quebra.
3. **Contraste medido antes de mostrar.** Todo par de texto e fundo de cada direção é medido contra a régua. Direção com par reprovado é corrigida antes de chegar ao dono.
4. **A tabela de conflitos de cada direção** (seção 2), ao lado dela.

As direções levam letras, e não nomes que vendam uma delas. A sessão dá a sua posição, com o motivo, depois de mostrar todas.

Comparar skills de estética entre si, uma direção por skill, só quando o dono pede. O normal é uma skill, duas ou três direções e a referência da categoria.

## 6. A escolha

O dono escolhe olhando as telas. Ele pode escolher uma direção, combinar partes de duas ou recusar todas, e nesse caso a etapa volta ao briefing.

Escolha feita pela descrição, sem tela, é um desvio do método. Ela pode acontecer, e fica registrada como desvio na linha visual e na entrega.

## 7. Depois da escolha

1. A direção vira a linha visual do projeto (`assets/molde-linha-visual.md`), com o campo "Origem estética" preenchido e os valores com nome.
2. A direção é aplicada ao produto inteiro, ou ao conjunto de telas do pedido, e não só à tela de teste.
3. A tela aberta volta para a régua e para a leitura a frio. O que a direção não sustentou no conteúdo denso entra na entrega por exceção, com gravidade.
4. A autocrítica que a skill de estética faça do próprio trabalho não substitui essa conferência.

## 8. O que esta etapa não faz

Não desenha logotipo nem marca: isso é trabalho próprio, e a etapa só registra a tipografia e as cores que uma marca futura herda. Não escreve nem corta texto de tela. Não decide pelo dono.

## 9. Limite

A etapa foi usada uma vez, em um produto de modo persuadir e ler. Não foi usada em tela de operação, nem com uma skill de estética que não estivesse entre as três do teste.
