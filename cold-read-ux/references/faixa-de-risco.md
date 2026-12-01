# A faixa de risco do pedido

A regra 7 diz que leitura por modelo não substitui leitura por pessoa. Este arquivo diz quando a pessoa deixa de ser recomendável e passa a ser necessária. Leia ao montar o plano de qualquer pedido que desenhe, mude ou revise tela.

A gravidade (impede, atrapalha, incomoda, acabamento) mede um defeito depois de achado. A faixa de risco mede o pedido antes do trabalho: quanto custa a sessão errar sem perceber.

Origem: os critérios são os que a skill já usava (o custo do erro, o ato sem volta, a exposição). A ideia de classificar o pedido por risco antes de executar é comum em segurança e foi calibrada por leitura de mercado do autor. Detalhe em `FONTES.md`.

## 1. As três faixas

O plano de trabalho declara a faixa e o motivo, em uma linha. As perguntas se respondem com sim ou não, com o que está no arquivo de contexto do produto e no pedido. Vale a faixa mais alta que tiver um sim.

**Alta**, se qualquer uma for sim:

1. A pessoa pode sofrer, por um erro na tela, uma perda que não se desfaz: dado apagado, dinheiro movido, envio a terceiros, conta bloqueada?
2. A tela trata de pagamento, de entrada na conta, de dado pessoal sensível, de saúde ou de texto que uma lei, norma ou contrato obriga a mostrar?
3. O levantamento marcou o custo do erro como perda relevante, risco jurídico grave ou risco à saúde e à vida (N-2, opções 3 a 5)?
4. O pedido muda a navegação, ou um padrão que vale para o produto inteiro?

**Média**, se nenhuma das anteriores e qualquer uma destas for sim:

5. Há formulário, fluxo ou passo novo, que a pessoa nunca percorreu?
6. A tela está no caminho de muita gente ou é usada muitas vezes por dia, de modo que um atrito pequeno se multiplica?
7. A tela pede um jeito de interagir que a pessoa precisa aprender, inclusive resposta gerada por IA que ela terá de julgar, corrigir ou desfazer?
8. O leitor mais frágil tem uma restrição que a sessão não consegue simular (criança, pessoa em campo, uso sob pressão)?

**Baixa**, nos outros casos: ajuste dentro da linha visual, texto ou rótulo, correção que devolve um comportamento que já existia, tela de pouco uso em que errar custa pouco.

Na dúvida entre duas faixas, vale a mais alta. Sem arquivo de contexto do produto, nenhum pedido é de faixa baixa.

Ferramenta interna não é faixa baixa por ser interna: se muita gente a usa todo dia, a pergunta 6 responde sim.

## 2. O que a faixa muda

| | Baixa | Média | Alta |
|---|---|---|---|
| Processo | O normal. O caminho curto só existe aqui | O normal, com os cinco passos | O normal, e a crítica completa é oferecida no plano |
| Leitura a frio | A da sessão basta para entregar | A sessão prepara as imagens e o roteiro para uma leitura de fora | A sessão prepara, além disso, de três a cinco tarefas para alguém do público tentar cumprir |
| Quem precisa ler antes de publicar | Ninguém além da sessão | Alguém de fora do projeto. Um modelo sem contexto é o mínimo; uma pessoa vale mais | Uma pessoa do público, de preferência o leitor mais frágil, e quem responde pela regra em jogo (jurídico, segurança, a área dona do dado) |
| A entrega | Como sempre | Abre dizendo se a leitura de fora foi feita. Se não foi, isso vem no alto, e não só em "o que não foi testado" | Abre com o aviso: a conferência desta sessão não basta para publicar esta tela, e diz quem precisa ler |

A skill informa e registra. Ela não impede: publicar é decisão do dono do produto.

Se o dono publica uma tela de faixa média ou alta sem a leitura pedida, a decisão vai para o arquivo de contexto do produto, com a data e uma das três palavras: **eliminado** (a leitura foi feita depois), **mitigado** (o que foi feito no lugar dela) ou **aceito** (o dono assume o risco). Lacuna sem uma dessas palavras continua aberta.

## 3. Quando não há profissional de UX

A maioria dos times que usa esta skill não tem a quem escalar. A faixa alta não pede um cargo: pede um tipo de leitura.

- **Alguém do público**, que nunca viu a tela, tentando cumprir a tarefa sem ajuda. Três pessoas já mostram os defeitos maiores.
- **Quem responde pela regra**, lendo só o que a regra exige: o texto obrigatório, a confirmação do ato sem volta, o que é gravado.
- **Um profissional de UX**, quando houver, no lugar de nenhum dos dois: ele acrescenta, e não substitui o público.

O que a sessão entrega para isso: as imagens da tela em duas larguras, as tarefas escritas como a pessoa as diria, e uma folha curta para anotar onde cada um parou, errou ou pediu ajuda.

## 4. O sinal para depois

Entrega de faixa média ou alta nomeia uma ou duas medidas de uso que mostram, depois de publicada a tela, se ela funcionou. A escolha sai da tarefa da tela:

- quantos concluem a tarefa sem pedir ajuda;
- quantos desistem, e em que passo;
- quantos erram e mesmo assim concluem;
- quantos pedidos de ajuda ou de suporte a tela gera.

A skill não instrumenta nem mede: ela diz o que olhar, e o dono decide se e como. Em revisão de código, uma regra a mais: se a tela já registra eventos de uso, a mudança não pode quebrá-los, e a entrega diz que foram conferidos.

## 5. Limite

As faixas não foram aplicadas a nenhum produto. O primeiro uso vai mostrar se as oito perguntas separam bem os casos, e se a faixa média pede leitura de fora vezes demais para um time pequeno.
