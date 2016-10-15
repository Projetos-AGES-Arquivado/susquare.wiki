Um "esboço" da UX foi realizado pelo time em duas sessões de brainstorm.

Inicialmente, desenvolvemos *mocks* na ferramenta [Moqups](https://moqups.com):
- [Épicos "Registrar usuário", "Localizar posto" e "Fazer checkin"](https://app.moqups.com/mattes8e7@gmail.com/bbOUKJIadb/view/page/adb75cae6)
- [Épico "Registrar atendimento"](https://app.moqups.com/maxzorzetti@gmail.com/NHJXgPKeaz/view/page/ab454c09c)

Após outra sessão de *brainstorm*, unificamos os *mocks* no [Pencil](http://pencil.evolus.vn/) (esses *mocks* estão disponíveis aqui).

Finalmente nossas telas passaram pelas mãos de um designer muito top, o [Alexandre Zettermann Cunha](http://alexandre.esy.es/), que se dispôs a nos dar essa baita mão! Valeu, Alexandre!!!

Elas estão [disponíveis online](https://projects.invisionapp.com/share/RM8SVLP6K#/screens/193778060) e abaixo, junto com as user stories de cada épico.

## Loader

![Loader](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/loader.png)

## Épico: registrar usuário

![Registrar usuário 1](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/registrar-usuario-01.png)
![Registrar usuário 2](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/registrar-usuario-02.png)

### Descrição

- Eu, como um usuário, desejo utilizar a aplicativo e preciso me registrar.

### Pré-condições

- Nenhuma.

### Detalhamento

- A primeira vez que um usuário se conectar ao aplicativo ele deve realizar o Registro.
- Para isso:
    1. Ele informa seu número de telefone
    2. Recebe uma mensagem com o código de ativação
    3. Insere o código recebido no campo designado
- O usuário não precisará se identificar de nenhuma outra forma, a fim de garantir o sigilo dos feedbacks que registrar.

## Épico: autenticar acesso de usuário

Utilizaremos autenticação OAUTH2 provida pela [API Digits do Twitter](https://get.digits.com/), do Twitter, integrada à autenticação provida pela [REST API da Nuvem Cívica](http://mobile-aceite.tcu.gov.br/appCivicoRS/swagger/index.html?url=/appCivicoRS/v2/api-docs#!/pessoas/autenticarUsingGET) do TCU.

## Épico: localizar estabelecimento

![Localizar estabelecimento 1](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/localizar-estabelecimento-01.png)
![Localizar estabelecimento 2](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/localizar-estabelecimento-02.png)

### Descrição

- Eu, como um paciente ou acompanhante de paciente, desejo localizar um estabelecimento de saúde que:
    - seja próximo a mim ou a um ponto de referência,
    - tenha um tempo de espera adequado,
    - tenha determinadas palavras no seu nome, nas especialidades, nos serviços especializados, entre outros,
    - atenda a determinados critérios,
    - combinações das condições anteriores.

### Pré-condições

- Usuário registrado no aplicativo.

### Detalhamento

- O usuário deve ser capaz localizar os estabelecimentos de saúde mais próximos da sua posição atual (GPS) OU através de um ponto de referência (endereço) que ele indicar.
- Caso o usuário não esteja com o GPS ligado quando abrir o aplicativo, deve ser exibida uma mensagem perguntando se ele deseja ligar o GPS.
- Deve ser possível procurar por um estabelecimento através de busca por texto livre.
- Deve ser possível filtrar quais postos devem ser mostrados por diversos critérios: categorias, especialidades, serviços especializados e, futuramente, convênios (SUS, UNIMED etc.) e outros.
- Os estabelecimentos devem aparecer destacados no mapa do aplicativo.
- Quando o usuário clica em um estabelecimento através do mapa do aplicativo, deve ser exibida a tela de informações com a foto e dados do estabelecimento.
- O aplicativo deve ser capaz de indicar o caminho do ponto de referência (GPS ou indicado pelo usuário) até o estabelecimento selecionado.
- O usuário deve ser capaz de "favoritar" um estabelecimento.

## Épico: realizar checkin

![Localizar estabelecimento 3](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/checkin-01.png)

### Descrição

- Eu, como um paciente ou acompanhante de paciente, desejo registrar minha chegada a um estabelecimento de saúde,
Como um paciente ou acompanhante de paciente, desejo registrar minha chegada ("checkin") a um estabelecimento, através da tela de informações do estabelecimento ou pelo mapa. Isto é importante para a contagem do tempo de espera a que serei submetido entre minha chegada e o atendimento inicial ou triagem.

### Pré-condições

- Usuário registrado no aplicativo.
- Usuário localizou um estabelecimento.

### Detalhamento

1. Usuário sinaliza sua chegada clicando no botão de checkin.
2. Quando o usuário clicar neste botão, são coletados os dados de georreferenciamento (GPS) e timestamp.

## Épico: Registrar atendimento

![Registrar atendimento 1](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/atendimento-01.png)
![Registrar atendimento 2](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/atendimento-02.png)
![Registrar atendimento 3](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/atendimento-03.png)
![Registrar atendimento 4](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/atendimento-04.png)

### Descrição

- Eu, como um paciente ou acompanhante de paciente, quero poder acompanhar o progresso do atendimento no estabelecimento de saúde, para que eu possa registrar quanto tempo eu gastei em cada etapa de atendimento.

### Pré-condições

- Usuário registrado no aplicativo.
- Usuário realizou checkin em um estabelecimento.

### Detalhamento

1. O aplicativo possuirá uma barra de progresso no estilo timeline para que as etapas realizadas pelo usuário sejam registradas junto com seus timestamps e dados de georreferenciamento (GPS), para conferência se o usuário está mesmo no estabelecimento.
2. A primeira etapa da barra de progresso sempre é o checkin no estabelecimento.
3. O usuário pode selecionar diversas etapas de uma lista de etapas (pré cadastradas no banco de dados) para serem adicionadas à sua barra de progresso.
4. O usuário pode cancelar qualquer etapa entre o checkin e o checkout da sua barra de progresso, mas não pode remover nem o checkin, nem o checkout.
5. Quando o usuário selecionar uma etapa, ela deve ser incluída na barra de progresso junto com sua timestamp.
6. A etapa de checkout marca o fim da barra de progresso e da sessão.
    - Quando ela for incluída, o usuário deve visualizar uma janela (pop-up) perguntando se ele deseja confirmar a ação. Esta janela deve ser visível por apenas alguns segundos (funciona como um countdown).

## Épico: Registrar feedback

![Registrar feedback 1](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/feedback-01.png)
![Registrar feedback 2](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/feedback-02.png)

### Descrição

- Eu, como um paciente ou acompanhante de paciente, quero poder registrar um feedback (elogio ou reclamação) para os gestores do estabelecimento de saúde.

### Pré-condições

- Usuário registrado no aplicativo.
- Usuário realizou checkin em um estabelecimento.

### Detalhamento

1. A qualquer momento durante a visualização da tela de progresso, o usuário pode fazer reclamações/elogios sobre o atendimento através de um botão.
2. Quando o usuário clicar neste botão, ele deve selecionar se deseja fazer um elogio ou uma reclamação sobre o estabelecimento.
3. Deve surgir um popup na tela onde ele irá selecionar a categoria de seu elogio/reclamação e escrever.
4. As categorias do popup de elogio/reclamação devem ser pré-cadastradas. 

## Épico: Registrar checkout

![Registrar checkout 1](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/checkout-01.png)
![Registrar checkout 2](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/checkout-02.png)

### Descrição

- Eu, como um paciente ou acompanhante de paciente, quero poder registrar minha saída do estabelecimento de saúde.

### Pré-condições

- Usuário registrado no aplicativo.
- Usuário realizou checkin em um estabelecimento.

### Detalhamento

1. A qualquer momento durante a visualização da tela de progresso, o usuário pode registrar a saída ("checkout") do estabelecimento.
2. Quando o usuário clicar neste botão, são coletados os dados de georreferenciamento (GPS) e timestamp.

## Épico: Avaliar atendimento

![Avaliar atendimento 1](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/avaliar-01.png)
![Avaliar atendimento 2](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/avaliar-02.png)
![Avaliar atendimento 3](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/avaliar-03.png)

### Descrição

- Eu, como paciente ou acompanhante de paciente, recebo um questionário de avaliação de atendimento.

### Pré-condições

- Usuário registrado no aplicativo
- Usuário registrou o checkout

### Detalhamento

1. Ao finalizar o atendimento, de acordo com o valor de alguns atributos do atendimento prestado, recebo um questionário de avaliação selecionado pelo aplicativo.
2. O questionário a ser respondido é recuperado e a primeira pergunta é exibida para mim.
3. Eu respondo a pergunta:
    1. Algumas perguntas são "sequenciais": devem ser respondidas uma após a outra.
    2. Algumas perguntas são "condicionais": de acordo com a respostam, determinam a próxima pergunta.
    3. Algumas perguntas são "pontos de saída opcionais": o usuário pode optar por continuar ou encerrar o questionário.
    4. Algumas perguntas são "finais": o usuário responde e encerra o questionário.
4. Quando o usuário chegua à pergunta final ou encerra o questionário antes da pergunta final as respostas são registradas.

## About

![About 1](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-01.png)
![About 2](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-02.png)
![About 3](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-03.png)
![About 4](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-04.png)
![About 5](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-05.png)
![About 6](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-06.png)
![About 7](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-07.png)
