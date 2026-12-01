# Formulários, estados e atos

Leia quando a tela tiver campo, envio, ato destrutivo, carga, vazio ou erro. Cada regra diz como se confere: **código** (dá para ver no código ou automatizar), **tela** (só com a tela aberta) ou **revisão**.

Fontes: Vercel, Web Interface Guidelines; UI UX Pro Max, regras de formulário e retorno (que citam GOV.UK, Baymard, NN/g e a WAI); Impeccable, referências de texto e de endurecimento. Em paráfrase. Detalhe em `FONTES.md`.

## 1. Campos

| # | Regra | Motivo | Confere-se |
|---|---|---|---|
| F-01 | Todo campo tem rótulo visível e permanente. O texto de exemplo dentro do campo é exemplo, nunca rótulo | O exemplo some quando a pessoa digita, e ela esquece o que era pedido | código |
| F-02 | Clicar no rótulo leva ao campo. Em caixa de marcar e botão de opção, rótulo e controle são uma área só, sem zona morta | A área de clique é o rótulo inteiro | código, tela |
| F-03 | O campo usa o tipo certo (e-mail, telefone, número, data) e aceita preenchimento automático | Abre o teclado certo no celular e deixa o navegador ajudar | código |
| F-04 | Nunca bloquear colar, nem em senha, confirmação ou código | Quem usa gerenciador de senha ou copia de outro lugar é barrado sem motivo | código |
| F-05 | O formato e a exigência ficam antes do envio, junto do campo. Campo obrigatório e opcional são marcados sempre do mesmo jeito | A pessoa não deve descobrir a regra errando | revisão |
| F-06 | Aceitar a entrada como a pessoa escreve: aparar espaço, ignorar ponto, traço e parêntese em número e código, aceitar acento e apóstrofo em nome | A máquina normaliza; a pessoa não | código |
| F-07 | Pedir só o que será usado, e nunca pedir de novo o que já foi informado no mesmo processo | Cada campo custa atenção | revisão |
| F-08 | Agrupar campos que pertencem à mesma decisão; em processo de várias etapas, mostrar a etapa e permitir voltar | Uma decisão por vez | revisão |
| F-09 | Campo só de leitura parece diferente de campo desabilitado, e os dois dizem por quê | "Não posso mudar" e "não posso mudar agora" pedem ações diferentes | tela |

## 2. Envio e erro

| # | Regra | Motivo | Confere-se |
|---|---|---|---|
| F-10 | O botão de envio fica ativo até o envio começar. Durante o envio, desabilita e mostra que está trabalhando | Botão desabilitado de antemão não diz o que falta; envio duplo grava duas vezes | código, tela |
| F-11 | Aponte o erro tarde e confirme o conserto cedo: (1) enquanto a pessoa digita num campo pela primeira vez, nenhum erro; (2) ao sair do campo, só acuse o que foi preenchido errado, nunca o obrigatório vazio de quem só passou por ele; (3) no envio, valide tudo, inclusive o obrigatório em branco; (4) campo que já está em erro é conferido a cada alteração, e o erro some assim que o valor fica válido | É o padrão que a pesquisa de formulários sustenta. As fontes divergem no detalhe, e o projeto pode escolher outro instante, com o motivo escrito | tela |
| F-12 | O erro fica junto do campo, em texto, e não só em cor. Com mais de um erro, um resumo no alto com link para cada campo | Quem não distingue cor e quem usa leitor de tela precisam do texto | código, tela |
| F-13 | Depois de um envio que falhou, o foco vai para o resumo de erros ou, sem resumo, para o primeiro campo errado | A pessoa não deve procurar o que deu errado | tela |
| F-14 | O formulário que falhou volta com tudo o que foi digitado, o certo e o errado | Perder o que foi digitado é o pior defeito de um formulário | tela |
| F-15 | Todo erro tem mensagem com o caminho para resolver. A redação segue `texto-de-tela.md`, seção 4 | Nomear o problema sem o caminho deixa a pessoa parada | revisão |
| F-16 | Erro não some sozinho. Aviso que some serve só a confirmação de rotina sem ato dentro. Aviso que traz "Desfazer" fica ao menos 8 segundos, para de contar quando recebe o foco ou o ponteiro, e o ato continua alcançável depois (critério 2.2.1) | Quem estava olhando para outro lugar, ou usa teclado, perde a mensagem e o desfazer | tela |
| F-17 | Avisar antes de sair com alteração não salva, e nunca quando nada mudou. Formulário longo guarda rascunho | Fechar a aba por engano não pode custar o trabalho | tela |

## 3. Atos

| # | Regra | Motivo | Confere-se |
|---|---|---|---|
| F-18 | Ato que tem volta sem efeito para fora e sem custo alto de operação oferece desfazer, no lugar de pedir confirmação. Ato que dispara algo para fora (mensagem a pessoas, integração, lançamento) pede confirmação antes, mesmo que exista estorno | Confirmação repetida vira clique automático; mas o que já saiu não se desfaz de verdade | revisão |
| F-19 | Ato sem volta mostra antes o que muda ou congela, com o nome do ato no botão ("Encerrar o projeto"), nunca "Sim", "Não" ou "OK". Depois, a tela mostra o recibo: o que foi gravado, por quem e quando | A pessoa decide sabendo, e depois tem a prova | tela |
| F-20 | Ato destrutivo fica separado, no espaço e no desenho, do ato principal | Evita o clique errado | tela |
| F-21 | O ato principal da tela é um só e é fácil de achar. A cor dele não é gasta em decoração | Dois atos principais são nenhum | tela |

## 4. Estados

Toda tela é desenhada em todos os estados que pode ter, e não só no dia bom.

| Estado | O que a tela diz |
|---|---|
| Primeira vez | O que vai aparecer ali, por que importa e como começar, com o ato para começar. Ensina fazendo, e não com texto longo |
| Vazio por filtro ou busca | Que não há resultado para o que foi pedido, e como afrouxar o filtro |
| Vazio de fato | Que não há item, e o que precisa acontecer para haver |
| Carregando | O nome da operação real ("Calculando o projeto"). Progresso de verdade quando existe; nunca progresso inventado. O espaço do conteúdo é reservado, para a tela não pular |
| Erro de sistema | O que falhou, o que foi preservado e o que fazer (tentar de novo, voltar). Quando a pessoa não consegue resolver sozinha, a quem recorrer. Tempo esgotado também é erro, com a mesma resposta |
| Sem permissão | Que a pessoa não pode ver ou não pode mudar, por quê e quem pode |
| Sucesso | O que foi concluído, em uma linha. A consequência, só quando muda o que a pessoa deve fazer |
| Parcial ou desatualizado | O que está incompleto ou com que data, e o que isso muda na leitura |

## 5. Conteúdo real

| # | Regra | Confere-se |
|---|---|---|
| F-22 | A tela é desenhada e testada com o menor, o típico e o maior conteúdo que pode receber, e nunca com texto de enchimento | tela |
| F-23 | Dado que vem de fora e não se pode encurtar (razão social, endereço, identificador) quebra em até um número fixo de linhas e abre inteiro por clique; nunca estoura o contêiner nem empurra a tela para o lado. Texto que é do produto segue a P-23 | tela |
| F-25 | Data, número e moeda aparecem no formato do leitor, e não num formato fixo do código | código |
| F-26 | Lista longa tem paginação, busca ou filtro, e o filtro aplicado está sempre visível | tela |
| F-27 | Se a tela vai ser traduzida, o desenho reserva cerca de um terço a mais de espaço para o texto | revisão |
