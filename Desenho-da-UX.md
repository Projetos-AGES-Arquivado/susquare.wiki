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

- A primeira vez que um usuário se conectar ao aplicativo ele deve realizar o Registro.
- Para isso:

1. Ele informa seu número de telefone
2. Recebe uma mensagem com o código de ativação
3. Insere o código recebido no campo designado

## Épico: autenticar acesso de usuário

Utilizaremos autenticação OAUTH2 provida pela [API Digits do Twitter](https://get.digits.com/), do Twitter, integrada à autenticação provida pela [REST API da Nuvem Cívica](http://mobile-aceite.tcu.gov.br/appCivicoRS/swagger/index.html?url=/appCivicoRS/v2/api-docs#!/pessoas/autenticarUsingGET) do TCU.

## Épico: localizar estabelecimento

![Localizar estabelecimento 1](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/localizar-estabelecimento-01.png)
![Localizar estabelecimento 2](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/localizar-estabelecimento-02.png)
![Localizar estabelecimento 3](https://github.com/agespucrs/susquare-front/blob/master/ux/pages/localizar-estabelecimento-03.png)

- O usuário deve ser capaz localizar os estabelecimentos de saúde mais próximos da sua posição atual (GPS) OU através de um ponto de referência (endereço) que ele indicar.
- Caso o usuário não esteja com o GPS ligado quando abrir o aplicativo, deve ser exibida uma mensagem perguntando se ele deseja ligar o GPS.
- Deve ser possível procurar por um estabelecimento através de busca por texto livre.
- Deve ser possível filtrar quais postos devem ser mostrados por diversos critérios: categorias, especialidades, serviços especializados e, futuramente, convênios (SUS, UNIMED etc.) e outros.
- Os estabelecimentos devem aparecer destacados no mapa do aplicativo.
- Quando o usuário clica em um estabelecimento através do mapa do aplicativo, deve ser exibida a tela de informações com a foto e dados do estabelecimento.
- O aplicativo deve ser capaz de indicar o caminho do ponto de referência (GPS ou indicado pelo usuário) até o estabelecimento selecionado.
- O usuário deve ser capaz de "favoritar" um estabelecimento.
- O usuário deve ser capaz de registrar a entrada ("checkin") no estabelecimento através da tela de informações do posto ou pelo mapa. Isto é importante para a contagem do tempo de espera.

## Épico: realizar checkin

![05-realizar-checkin](https://github.com/agespucrs/susquare/blob/master/doc/ux/pages/tela_de_mapa_posto_selecionado.png)

##Épico: Registrar atendimento
![06-registrar-atendimento-01](https://github.com/agespucrs/susquare/blob/master/doc/ux/pages/tela_de_eventos.png)
![07-registrar-atendimento-02](https://github.com/agespucrs/susquare/blob/master/doc/ux/pages/tela_de_eventos_2.png)
![08-registrar-atendimento-03](https://github.com/agespucrs/susquare/blob/master/doc/ux/pages/tela_de_eventos_thumbs.png)
![09-registrar-atendimento-04](https://github.com/agespucrs/susquare/blob/master/doc/ux/pages/tela_de_eventos_elogio.png)
![09-registrar-atendimento-04](https://github.com/agespucrs/susquare/blob/master/doc/ux/pages/tela_de_eventos_3.png)
![10-registrar-atendimento-04](https://github.com/agespucrs/susquare/blob/master/doc/ux/pages/tela_de_eventos_fui_embora.png)


###Pré-condições
- Usuário registrado no aplicativo.
- Usuário realizou Check In em um posto.

###Descrição
- Como um paciente, eu quero poder acompanhar o meu progresso dentro do posto (minha sessão), para que eu possa saber quanto tempo eu gastei em cada etapa de atendimento e reclamar/elogiar o posto.

###Detalhamento
1. O aplicativo deve possuir uma barra de progresso para que as etapas realizadas pelo usuário sejam registradas junto com suas timestamps.

2. A primeira etapa da barra de progresso sempre é o check in.

3. O usuário pode selecionar diversas etapas de uma lista de etapas (pré cadastradas no banco de dados) para serem adicionadas à sua barra de progresso.

4. As atividades da lista são... (TBD)

5. O usuário pode remover qualquer etapa entre o check in e o check out da sua barra de progresso. (não pode remover nem check in, nem check out).

6. Quando o usuário selecionar uma etapa, ela deve ser incluída na barra de progresso junto com sua timestamp.

7. A etapa de check out marca o fim da barra de progresso e da sessão. Quando ela for incluída, o usuário deve visualizar uma janela (pop-up) perguntando se ele deseja cancelar a ação. Esta janela deve ser visível por apenas alguns segundos (funciona como um countdown).

8. A qualquer momento durante a visualização da tela de progresso, o usuário pode fazer reclamações/elogios sobre o atendimento através de um botão.

9. Quando o usuário clicar neste botão, ele deve selecionar se deseja fazer um elogio ou uma reclamação sobre o posto. Deve surgir um pop-up na tela onde ele irá selecionar a categoria de seu elogio/reclamação e escrever.

10. As categorias do pop-up de elogio/reclamção devem ser pré cadastradas no banco de dados. 

11. As categorias são ... (TBD).

##Épico: Avaliar atendimento
![10-avaliar-atendimento-01](https://github.com/agespucrs/susquare/blob/master/doc/ux/pages/tela_de_pesquisa.png)
![10-avaliar-atendimento-02](https://github.com/agespucrs/susquare/blob/master/doc/ux/pages/tela_de_pesquisa_abstrato.png)

###Pré-condições
- Usuário registrado no aplicativo
- Usuário finalizou um atendimento
- Usuário aceita avaliar atendimentos (preferências do usuário)

###Descrição
- Eu como usuário do aplicativo recebo uma solicitação de avaliação de atendimento

###Detalhamento
1. Ao finalizar o atendimento, de acordo com o valor de alguns atributos do atendimento prestado (@TODO: detalhar) e seleciona um questionário de avaliação a ser respondido.
2. O questionário a ser respondido é recuperado pelo frontend e a primeira pergunta é exibida para mim
3. Eu respondo a pergunta
3.1. Algumas perguntas são "pontos de saída": o usuário pode optar por continuar ou encerrar
3.2. Algumas perguntas são "finais": o usuário responde e encerra o questionário
4. Caso o usuário chegue à pergunta final ou encerre o questionário antes de finalizar, as respostas são enviadas para o backend
