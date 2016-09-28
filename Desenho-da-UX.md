O desenho da UX foi realizado pelo time em duas sessões de brainstorming.

O resultado foi registrado em mockups construídos na ferramenta [Moqups](http://moqups.com) e podem ser consultados online: [mockups do SUSquare](https://app.moqups.com/mattes8e7@gmail.com/bbOUKJIadb/view/page/adb75cae6).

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

## Épico: realizar checkin
![05-realizar-checkin](https://github.com/agespucrs/susquare/blob/master/doc/ux/05-realizar-checkin.png)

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
