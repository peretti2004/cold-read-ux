# Texto de tela

Fontes da seção 4: Impeccable, referência de texto; Vercel, Web Interface Guidelines. Em paráfrase (`FONTES.md`).

Direção: todo texto de tela é escrito para quem ainda não domina o produto. Numa leitura a frio, tem de ser intuitivo.

## 1. Dois tipos de texto, com donos diferentes

- **Frase que depende do dado** (o que aconteceu, o que falta, o próximo passo, a base de um número). Vem inteira de onde a regra é calculada (o motor, o serviço, a camada de negócio). A tela não a compõe, não a corta e não a completa. Como essa camada não conhece a tela, a frase não cita tela, botão nem caminho, e tem de fazer sentido em qualquer tela em que apareça.
- **Texto fixo da tela** (título de bloco, rótulo de botão e de navegação, legenda de um termo, rodapé). Vive no modelo da tela, igual para todo registro. É da tela dizer onde se faz o ato e explicar o termo na primeira vez em que ele aparece nela.

A tela nunca junta pedaços soltos de texto com dado para formar frase: gênero, número e ordem das palavras quebram. A frase chega inteira da camada que calcula a regra, ou sai de um molde completo de mensagem, com plural, gênero e formato do leitor resolvidos pelo próprio molde. Qual dos dois o projeto usa é decisão de arquitetura dele; o que a skill recusa é a montagem por pedaços no código da tela.

## 2. Critérios da frase que depende do dado

1. Diz o que aconteceu ou o que falta e, quando há um ato a fazer, qual é e de quem. O que isso significa para quem lê pode vir numa segunda frase.
2. Usa a palavra comum onde ela existe. Onde o termo do produto é necessário, usa-o sem explicar: a explicação é da legenda da tela.
3. Não traz código interno, número de regra nem nome de campo.
4. Cada frase tem até 25 palavras, na ordem sujeito, fato, consequência. A mensagem pode ter mais de uma frase.
5. Quem deve um ato vai em rótulo e valor ("Quem responde: patrocinador."), e não em frase com artigo, porque nome de papel tem masculino, feminino e plural.
6. Não fala "seu" nem "você" quando quem gera a frase não sabe quem está lendo.
7. Corrige-se na origem, com teste que compara a frase por extenso.

## 3. Critérios do texto fixo

1. Todo termo do produto que a tela mostra tem, na primeira vez em que aparece nela, uma legenda de uma linha, fiel ao glossário do projeto.
2. Rótulo de botão diz o ato ("Abrir o escopo"), e não o destino técnico.
3. Título de tela de registro pode ter duas vozes: a primeira diz o fato, a segunda a pergunta que ele responde.
4. Nenhum termo de desenvolvimento em tela de público externo.

## 4. A mensagem por função

Leia o caminho inteiro da interação, e não cada frase isolada. Para cada estado, decida: o único fato de que a pessoa precisa agora, o ato disponível em seguida, e o contexto que muda a decisão. Diga cada ideia uma vez: se o título já explica o estado, a frase seguinte acrescenta algo ou sai.

- **Ato e navegação.** Verbo e objeto específicos ("Salvar a medição", e não "Continuar"). O rótulo diz o que vai acontecer, e não o gesto. O mesmo nome e o mesmo verbo para a mesma coisa no produto inteiro.
- **Erro.** Três respostas: o que falhou, por quê (quando se sabe e ajuda) e como resolver. Sem culpar a pessoa, sem código interno como mensagem principal e sem prometer causa que o sistema não conhece.
- **Carregando, vazio e sucesso.** O que cada estado precisa dizer está em `formularios-e-estados.md`, seção 4. Aqui vale a forma: uma linha, o nome real da operação, e nada de progresso inventado.
- **Ajuda junto do campo.** Responde à pergunta que a pessoa faria, em vez de repetir o rótulo.
- **Link.** O texto do link faz sentido fora da frase; nunca "clique aqui".
- **Texto de apresentação.** Em tela de persuadir, nada de frase de efeito em série ("Não é X. É Y."), de palavra de vitrine ("de ponta", "de classe mundial", "potencialize") nem de travessão em excesso: são marcas de texto gerado, e o leitor as reconhece.
- **Forma.** Voz ativa. Algarismo em contagem ("8 projetos"). O tom acompanha o momento: em perda de acesso, exclusão, pagamento ou trabalho bloqueado, cordialidade sim, graça não.

## 5. Frases que não passam, e o que falta nelas

| Padrão do defeito | Exemplo | O que falta |
|---|---|---|
| Descreve a regra, e não o que a pessoa faz | "Obrigatoriedade sem motivo, quem decidiu ou data" | Dizer o ato: registrar por que é obrigatório, quem decidiu e quando |
| Voz passiva sem dono | "a decisão ainda não foi registrada" | Dizer quem registra |
| Nome interno no lugar da posição | "critérios aprovados e Etapa 1" | Dizer em que ponto se está |
| Frase que repete o selo | "Não alcançado. Etapa ainda não alcançada." | Dizer o que precisa acontecer antes |
| Contagem sem objeto | "5 pendências abertas" | Pendência de quê e de quem |
| Termo do produto sem legenda | o nome do método no título | Uma linha de apoio com a definição |

## 6. Como se confere

Pela leitura a frio, sobre a imagem da tela, sem o código aberto (perguntas 1, 5 e 8). A leitura por pessoa de fora do projeto é a que vale mais; enquanto não for feita, fica dita como não testada.
