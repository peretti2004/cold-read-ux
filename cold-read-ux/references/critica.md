# Crítica completa

A leitura a frio pergunta se a tela se entende. A crítica pergunta se a tela se usa. Faça a crítica depois da leitura a frio, sobre a tela aberta, quando o pedido for de crítica completa ou a tela for importante e estiver para ir a público.

Fonte: Impeccable, referência de crítica (heurísticas de Jakob Nielsen com nota, carga cognitiva e personas), em paráfrase e com três mudanças: não há nota total, as lentes não têm nome inventado e o leitor mais frágil do projeto é sempre a primeira. Detalhe em `FONTES.md`.

## 1. Antes das notas: o veredito de especificidade

Uma pergunta, respondida em duas ou três linhas: a tela parece feita para este produto, ou serviria a qualquer outro da mesma categoria com o nome trocado? Diga o que nela é do produto e o que é hábito da categoria (`identidade.md`, seção 6).

## 2. As dez heurísticas, com nota de 0 a 4

Dê a cada uma a nota e o achado que a justifica. Nota 4 é excelente de verdade; a maioria das telas reais fica entre 2 e 3. Heurística que não se aplica à tela leva "não se aplica", com o motivo (em tela de persuadir, a 7 e a 10 costumam não se aplicar).

**Não some as notas.** Um total esconde que a tela pode ser ótima em nove pontos e impedir a tarefa no décimo. O que se relata é a nota de cada heurística e os defeitos por gravidade.

| # | Heurística | A pergunta | Nota 0 | Nota 4 | Já respondida na leitura a frio |
|---|---|---|---|---|---|
| 1 | Estado do sistema à vista | A tela diz o que está acontecendo e o que aconteceu? | Sem retorno; a pessoa adivinha | Todo ato confirma; o progresso é sempre visível | Pergunta 9 |
| 2 | Linguagem do leitor | As palavras são as de quem usa? | Só jargão de quem construiu | Fala a língua do leitor em tudo | Pergunta 5 |
| 3 | Controle e liberdade | Dá para sair, cancelar, voltar, desfazer? | A pessoa fica presa | Há saída e desfazer em todo lugar | |
| 4 | Consistência | Coisas iguais parecem e funcionam igual? | Parecem produtos diferentes costurados | Sistema coeso e previsível | |
| 5 | Prevenção de erro | A tela impede o erro antes que aconteça? | Errar é fácil; nenhuma proteção | Errar é quase impossível, por restrição inteligente | |
| 6 | Reconhecer em vez de lembrar | A pessoa precisa guardar algo de cabeça? | Tem de lembrar caminhos e comandos | Tudo se descobre olhando | Pergunta 3 |
| 7 | Flexibilidade e eficiência | Quem usa todo dia tem atalho? | Um caminho só, rígido | Vários caminhos, teclado, ação em lote | |
| 8 | Só o necessário | Cada elemento justifica o lugar? | Tudo compete por atenção | Nada sobra | Pergunta 7 |
| 9 | Recuperar do erro | A mensagem de erro diz o problema e o conserto? | Código ou nada | Aponta o problema, sugere o conserto e preserva o trabalho | Pergunta 8 |
| 10 | Ajuda e documentação | A tela dispensa manual no básico e, onde há dúvida, a ajuda é fácil de achar, voltada à tarefa e em passos curtos? | Não existe | A informação certa no momento certo, e documentação fácil de buscar | |

Para as heurísticas com pergunta correspondente na leitura a frio, use a resposta que já foi dada e não refaça a análise.

## 3. Carga de leitura

Carga é o esforço mental que a tela pede. Uma parte vem da tarefa e só pode ser organizada; outra vem do desenho ruim e deve ser eliminada. Oito itens, cada um com sim, não ou parcial. Os itens 2 e 6 conferem a P-31; o 7, a P-32; o 8, a P-33 e a P-11: a regra é a da prática, e aqui só se registra o que a tela faz.

1. **Foco único.** A pessoa conclui a tarefa principal sem que outros elementos disputem a atenção?
2. **Blocos.** A informação vem em grupos de até quatro itens?
3. **Agrupamento.** O que é relacionado está junto, por proximidade, borda ou fundo comum?
4. **Hierarquia.** Fica claro de imediato o que é mais importante?
5. **Uma decisão por vez.** Dá para decidir uma coisa antes de passar à próxima?
6. **Poucas escolhas.** Há até quatro opções visíveis em cada ponto de decisão?
7. **Memória.** A pessoa precisa lembrar algo de outra tela para agir nesta? (Aqui, "sim" é defeito.)
8. **Revelação aos poucos.** A complexidade só aparece quando é necessária?

Os oito defeitos mais comuns, para dar nome ao que se vê: parede de opções; ponte de memória entre telas; navegação escondida; barreira de jargão; ruído visual de fundo; padrão que muda de uma tela para outra; duas tarefas pedidas ao mesmo tempo; troca de contexto no meio da tarefa.

## 4. Lentes de leitor

Percorra a tarefa principal da tela como cada lente, e anote onde ela trava.

A primeira lente é sempre **o leitor mais frágil do projeto**, como o dono o definiu. As outras são escolhidas pelo tipo de tela:

| Lente | O que procura | Onde costuma travar |
|---|---|---|
| Quem usa todo dia e tem pressa | atalho, teclado, ação em lote, densidade | passos obrigatórios, animação que atrasa, confirmação repetida |
| Quem chega pela primeira vez | o que é isto, por onde começo | jargão, tela vazia sem instrução, ato principal difícil de achar |
| Quem depende de teclado ou de leitor de tela | ordem, foco, nome dos controles | controle sem nome, foco invisível, informação só por cor |
| Quem testa os limites | texto enorme, lista vazia, duplo clique, voltar no meio | tela que quebra, dado perdido, erro sem saída |
| Quem está no celular e distraído | retomar de onde parou, alvo grande | sessão que expira, alvo pequeno, formulário que perde o digitado |

| Tipo de tela | Lentes, além do leitor mais frágil |
|---|---|
| Página de apresentação | primeira vez, testa limites, celular |
| Painel ou administração | usa todo dia, teclado e leitor de tela, testa limites |
| Cadastro e fluxo de várias etapas | primeira vez, celular, testa limites |
| Tela de leitura para decisão | primeira vez, teclado e leitor de tela, testa limites |

## 5. O relatório

Nesta ordem:

1. **Veredito de especificidade** (seção 1).
2. **O que funciona**, e que nenhuma correção pode perder.
3. **Defeitos por gravidade** (impede, atrapalha, incomoda, acabamento), cada um com: onde, o que se vê, que heurística, item de carga ou lente o achou, e a correção proposta.
4. **A tabela das dez heurísticas**, com nota e achado, sem total.
5. **Onde cada lente travou.**
6. **Perguntas para o dono**, quando o defeito depende de uma decisão de produto.
7. **O que não foi testado.**

## 6. Comparação entre versões da mesma tela

Sem total, a evolução se acompanha por três medidas que não somam naturezas diferentes:

1. **O piso**: a menor nota entre as heurísticas que se aplicam, e quais estão nele.
2. **A distribuição**: quantas heurísticas com nota 0 ou 1, quantas com 2, quantas com 3 ou 4.
3. **Os defeitos abertos por gravidade**: impede, atrapalha, incomoda, acabamento.

E a tabela de antes e depois, por heurística. Toda nota que caiu pede o motivo escrito, mesmo que outras tenham subido.
