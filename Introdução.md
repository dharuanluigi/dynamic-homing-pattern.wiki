Dynamic Homing Pattern - O Design Pattern para chatbot [Introdução]
Se você deseja melhorar o processo de desenvolvimento e manutenção do seu contato inteligente ou chatbot de acordo com sua cultura, este artigo é para você.

Antes de iniciar
Este artigo é para desenvolvedores e tech leads que desejam implementar um Design Pattern em seu projeto que ajudará na construção, manutenção e escalabilidade de seu Contato Inteligente.
O exemplo que usarei aqui utilizará a plataforma Blip, mas o padrão de projeto pode ser usado com qualquer plataforma que segue o conceito de microsserviços, no qual é possível utilizar a segmentação de grandes responsabilidades em sub-bots com contextos delimitados.

Considerações
Para facilitar o entendimento durante a leitura do artigo, colocarei aqui as palavras que usarei e como são comumente definidas, para utilizarmos uma [linguagem ubíqua.](https://engsoftmoderna.info/artigos/ddd.html#:~:text=1.2-,Linguagem%20Ub%C3%ADqua,-Linguagem%20Ub%C3%ADqua%20%28ou)
Contato Inteligente: Chatbot, bot - uma solução que entrega o valor via automação de fluxo de conversa.
Sub-bots: Skills ou serviços menores que juntos formam um único contato inteligente com todas as habilidades divididas em contextos menores. O conjunto de um ou mais sub-bots compõem o que chamo de chatbot (contato inteligente).
Design Pattern: Pattern - padrão de desenvolvimento, padrão de projeto; o padrão atual sendo apresentado neste artigo.

Visão geral
Esse Pattern vem sendo implementado, estudado e testado por mim pelos últimos 12 meses. Durante esse tempo, pude ajustar e validar o que funciona e o que não funciona. Ele está maduro e, inclusive, está implementado no projeto em que estou trabalhando atualmente e tem funcionado bem para nós.
Durante o artigo, trarei alguns exemplos positivos e negativos para, ao final, você avaliar e ver se faz sentido para sua solução.
O foco desse Pattern é tratar alguns dos assuntos mais complicados e chatos que vejo durante a evolução de um chatbot em que não se segue um padrão de desenvolvimento. Especificamente, quando se trata de transições de sub-bots para atribuição de suas devidas responsabilidades.

Resumo
O propósito do Pattern, resumidamente, é solucionar os problemas de transição entre os sub-bots e diminuir o atrito de um ambiente poluído de blocos utilizados no processo. Ele ajuda a manter um melhor design de código e organização em um sub-bot utilizando do bom e velho [Clean Code](https://gist.github.com/wojteklu/73c6914cc446146b8b533c0988cf8d29) na solução, separando responsabilidades para quem é responsável por executar determinada tarefa e melhorando a reusabilidade dos fluxos, possibilitando melhor manutenção, escalabilidade e evolução.

Contexto
Durante todos esses anos trabalhando com o desenvolvimento de contatos inteligentes, tive a oportunidade de trabalhar com muitas soluções que eu considerava boas, mas que, ao longo da vida do chatbot, iam perdendo a qualidade, tanto em chatbots iniciados do zero ou já desenvolvidos, em que seriam implementadas features sem qualquer tipo de acompanhamento de evolução. Em um determinado momento, sempre acabava sendo necessário comunicar ao GP ou PM que seria necessário fazer a refatoração, pois estava inviável adicionar mais features, ajustar ou até mesmo dar suporte.
Lembro uma vez em que estava tentando resolver uma issue(problema) em um dos chatbots do projeto em que estava e passei quase um mês tentando encontrar e resolver o problema. O chatbot havia crescido sem nenhum tipo de controle nem padrão e já tinha passado na mão de vários desenvolvedores. Foi então que comecei a estudar o caso e me aprofundar para tentar entender o porquê de acontecerem coisas assim. Não foi difícil achar a resposta, visto o conjunto de processos de desenvolvimento que existiam e não eram praticados pelos desenvolvedores.
Então, pude notar quatro itens no padrão desses problemas, resumidamente:
Falta de adequação aos guidelines propostos;
Falta de documentação técnica eficiente e atualizada;
Falta de refatoração constante durante o processo de desenvolvimento;
Falta de um padrão de desenvolvimento.

Eu poderia começar pelo item número 1, mas o artigo ficaria muito extenso. Pretendo trazer estudos mais aprofundados de cada item e sugestões de novos padrões futuramente. No momento, falarei do quarto item: O padrão de desenvolvimento.
O padrão vem para atuar exatamente nesse ponto da dor, ajudar a manter e escalar o chatbot em larga escala e diminuir os atritos durante sua evolução ao longo dos anos, atuando fortemente no ponto entre transição de muitos sub-bots.

Sobre o nome
Acredito que entender o nome do padrão é fundamental para entendermos a abstração que ele carrega da solução que ele se propõe.
Dynamic: palavra vinda do inglês, que significa dinâmico.
Homing: em sua tradução literal, quer dizer "teleguiado". Por exemplo: "A SpaceX tem um foguete com um sistema avançado de homing, que permite que o foguete saia de sua origem para o seu destino e depois volte novamente para sua origem de forma independente".
O Pattern é basicamente isso, mas de forma dinâmica, como o nome sugere.
Utilizando o mesmo exemplo da frase acima, ficaria algo assim: "A SpaceX tem um foguete com um sistema avançado de homing, que permite que o foguete saia da sua origem para o seu destino de forma independente. Caso necessário, no momento de retornar à origem, ele pode alterar sua antiga origem, indo para outro caminho. Caso não seja necessário, ele volta para origem inicial".
No nosso caso, o foguete é o nosso chatbot.

Aplicabilidade
Entendido o porquê do nome, agora vamos ao exemplo, podendo ser usado das seguintes maneiras:
Um sistema de homing dinâmico, que permite que o chatbot saia de um ponto de conversa (um estado/bloco de conversa), vá até um destino em outro sub-bot em um ponto de conversa e volte para sua origem.
Ao sair da sua origem de conversa e chegar em seu destino da primeira vez, ele pode alterar novamente seu novo destino e, ao invés de voltar para sua origem inicial, ele vai para outro ponto de conversa, possibilitando fazer isso por quantas vezes forem necessárias.

Parece confuso? Sim, um pouco. Com os próximos detalhes, ficará mais claro.
Por exemplo, a imagem abaixo:
Cenário simples:
![image](https://user-images.githubusercontent.com/50119686/233516000-2dd3be9b-5521-497e-8e74-4de0f0da25a4.png)

Na conversa acima, podemos notar que há duas mensagens (em laranja) que, teoricamente, não estão no mesmo contexto de responsabilidade das mensagens anteriores.
Isso acontece pelo fato de que, em uma conversa em um chatbot, podemos ter N menus em N pontos diferentes de interação com o usuário. Não é recomendado criar um fluxo de tratativa de erro exclusivamente para cada menu em um mesmo sub-bot e em todos os seus pontos únicos de conversa, pelos seguintes fatos:

Alteração global: caso eu deseje que um menu tenha o mesmo comportamento que outro, terei que duplicar a mesma lógica em outro ponto do chatbot, gerando muitos pontos de correção, o que é péssimo para quando der um problema e eu precisar lembrar onde foi que dupliquei aquela lógica.
Responsabilidade única: quando adicionamos mais de uma responsabilidade em um sub-bot, ele acaba sendo onerado a fazer mais de uma coisa, prejudicando o escopo de atuação. Isso acaba gerando confusão no momento em que precisamos ampliar essa responsabilidade na qual ele foi construído, resultando em um alto número de lógica centralizada (não reusabilidade de lógica).

Ou seja, separando adequadamente, ficaria mais ou menos assim:
![image](https://user-images.githubusercontent.com/50119686/233516045-d718e991-5547-41ba-886a-afc6a174286c.png)

Nesse caso, dando nome aos sub-bots, temos um principal e outro responsável por enviar a mensagem de erro ao usuário.
Quando o sub-bot principal percebe o erro, ele chama o sub-bot de erro para dizer a mensagem que ele precisa que o usuário veja. Na sequência, o sub-bot principal assume a conversa novamente.
Repare que existe apenas uma flecha que sai do sub-bot principal e vai até ao sub-bot de erro, mas não existe uma flecha que sai do sub-bot de erro e volta para o sub-bot principal. Isso acontece porque a skill principal é a responsável por indicar isso para a skill de erro. A skill de erro apenas executa a mensagem e vai para o ponto indicado pela skill principal, aqui no exemplo, voltar para ela mesma. (Guarde essa informação, entrarei em detalhes mais a frente quando falar de skills de serviços e de negócios).
Este é o núcleo do Dynamic Homing Pattern: ele auxilia para que esse processo fique mais automatizado e simples de ser mantido, escalado e melhorado conforme a necessidade de crescimento dos sub-bots e também da solução por completo.
O exemplo acima serviu apenas para explicar no que o Pattern irá solucionar. Agora, vamos imaginar um cenário um pouco mais complexo.
Digamos que queremos coletar algumas informações do nosso usuário antes de podermos fechar seu pedido. A thread de conversa ficaria assim:
Cenário mais complexo:

![image](https://user-images.githubusercontent.com/50119686/233516079-909ab16a-4f67-4265-8836-a90c0ddca1f5.png)

Repare que, na conversa dessa skill, há um ponto desse sub-bot em que precisamos iniciar uma coleta de informações do usuário assim que o usuário inicia a finalização de seu pedido.
Seguindo os princípios de boas práticas, a skill de pedidos não é responsável por pedir essas informações (mensagens em verde) ao usuário. Por mais que ela precise dessas informações para finalizar o pedido, ela não é responsável por pedir nem validar esses dados do usuário. Nesse caso, podemos criar uma skill dedicada para coleta de dados e transferir essa responsabilidade para essa skill.
Resumindo, a skill de pedido fica responsável apenas por fazer o pedido e, quando for necessário pedir algum dado, ela direciona para a skill de coleta de dados dizendo qual dado precisa ser pedido ao usuário. Ela também precisa indicar para onde a skill de coleta de dados deve redirecionar o usuário quando o dado passado estiver válido.
A skill de coleta de dados fica responsável por pedir ao usuário a informação que foi solicitada pela skill de pedidos e validar se a informação está no formato esperado.
Caso a informação passada pelo usuário esteja certa, a skill de coleta de dados manda o usuário para o próximo destino indicado pela própria skill de pedidos. Nesse exemplo, a skill de pedidos pediu que voltasse para ela mesma, mas em outro bloco. Esse outro bloco repetiu o processo, mandando o usuário novamente para skill de coleta de dados e indicando solicitar o CEP, e assim sucessivamente até que a skill de pedidos solicite que o fluxo continue dentro dela mesma, para no final indicar para o bloco que manda a mensagem de "obrigado".
Caso o dado informado pelo usuário esteja inválido, a skill de coleta de dados direciona o usuário para a skill de erros e diz para ela mandar uma mensagem para o usuário informando que aquele dado está inválido. Logo em seguida, a skill de erros diz a mensagem solicitada e redireciona para o ponto indicado pela skill de coleta de dados, que nesse exemplo vai executar a volta para coletar a informação novamente dentro da skill de coleta de dados. Isso se repete até que o dado esteja correto e seja possível voltar para a skill de pedidos.
Ou seja, a validação ocorre por cascata de responsabilidade, e o usuário só volta para a skill de pedido quando o dado estiver correto.
Em uma visão geral, ficaria algo assim:

![image](https://user-images.githubusercontent.com/50119686/233516109-73d7f357-e346-4ac8-ad75-d2aeb4f049ae.png)

Dessa forma, conseguimos modularizar o pedido de dados para cada parte do chatbot em que precisamos coletar uma informação, e então podemos definir e criar formulários customizados com qualquer sequência e qualquer quantidade de dados que precisarmos, o que nos ajuda a ganhar nos seguintes pontos:
Escalabilidade: podemos adicionar independentemente quantos dados forem necessários, visto que está dentro de um mesmo contexto, sem ter dependência de outros fluxos de conversa. Se hoje precisamos pedir apenas 10, amanhã poderemos pedir 300, pois o fluxo não se altera.
Manutenção: caso a validação de CPF dê problema, por exemplo, temos apenas um ponto para dar manutenção e corrigir, que é a validação dos dados. Se forem usadas várias validações de CPF em vários pontos diferentes, teremos uma enorme dor de cabeça para manter atualizado.
Reusabilidade: é possível reutilizar toda a skill de forma independente, podendo ser usada por todos os outros sub-bots que precisarem solicitar coleta e validação de um dado. Se quisermos que outra skill colete uma sequência diferente de dados, ou que colete menos dados que a skill de pedidos, precisamos apenas indicar isso definindo a sequência desses direcionamentos para a skill de coleta de dados.

Esses dois exemplos foram apenas uma introdução do Pattern e do problema que ele nos ajuda a resolver.
Agora, para entender um pouco mais, vamos falar um pouco sobre suas funcionalidades e regras.
