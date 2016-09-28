O desenho da UX foi realizado pelo time em duas sessões de brainstorming.

O resultado foi registrado em mockups construídos na ferramenta [Moqups](http://moqups.com) e podem ser consultados online:
[Épicos "Registrar usuário", "Localizar posto" e "Fazer checkin"](https://app.moqups.com/mattes8e7@gmail.com/bbOUKJIadb/view/page/adb75cae6).
[Épico "Registrar atendimento"](https://app.moqups.com/maxzorzetti@gmail.com/NHJXgPKeaz/view/page/ab454c09c)

## Épico: registrar usuário
![01-registrar-usuario](https://github.com/agespucrs/susquare/blob/master/doc/ux/01-registrar-usuario.png)

	- A primeira vez que um usuário se conectar ao aplicativo ele deve realizar o Registro.
		- Para isso:
			1 Ele informa seu número de telefone
			
			2 O usuário recebe uma mensagem com o código de ativação
			
			3.A O aplicativo le a mensagem recebida e realizada o cadastro automaticamente
			
			3.B O usuário insere o código recebido no campo designado
## Épico: localizar posto
![02-exibir-mapa.png](https://github.com/agespucrs/susquare/blob/master/doc/ux/02-exibir-mapa.png) ![03-localizar-posto](https://github.com/agespucrs/susquare/blob/master/doc/ux/03-localizar-posto.png) ![04-filtrar-mapa](https://github.com/agespucrs/susquare/blob/master/doc/ux/04-filtrar-mapa.png)

	- O usuário deve ser capaz localizar os postos mais pertos da sua posição atual (GPS) OU através de um ponto de referencia que eu indicar.
	
	- Os postos devem aparecer destacados no mapa do aplicativo.
	
	- Quando o usuário clica em um posto atravéz do mapa do aplicativo devem ser exibida a tela de informaçoes e foto do posto.
		
	- O usuário deve ser capaz de realizar a "entrada" no posto através da tela de informações do posto ou pelo mapa.
	
	- O aplicativo deve ser capaz de indicar o caminho do ponto de referencia (GPS/indicado pelo usuário) até o posto selecionado.
		- Pode ser cancelado
	
	- Caso o usuário não estiver com o GPS ligado quando abrir o aplicativo deve ser enviado um pop-up pergunta se ele deseja ligar o GPS/indicado (Estilo Google Maps).
	
	- O usuário deve ser capaz de "favoritar" um posto.
	
	- Deve ser possível filtrar quais postos devem ser mostrados (unimed/sus/ipe)
	
	- O usuário deve poder procurar por um posto atravéz de palavras chaves

## Épico: realizar checkin
![05-realizar-checkin](https://github.com/agespucrs/susquare/blob/master/doc/ux/05-realizar-checkin.png)

##Épico: Registrar atendimento
![06-registrar-atendimento-01](https://github.com/agespucrs/susquare/blob/master/doc/ux/06-registrar-atendimento-01.png)
![07-registrar-atendimento-02](https://github.com/agespucrs/susquare/blob/master/doc/ux/07-registrar-atendimento-02.png)
![08-registrar-atendimento-03](https://github.com/agespucrs/susquare/blob/master/doc/ux/08-registrar-atendimento-03.png)
![09-registrar-atendimento-04](https://github.com/agespucrs/susquare/blob/master/doc/ux/09-registrar-atendimento-04.png)

##Épico: Avaliar atendimento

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
