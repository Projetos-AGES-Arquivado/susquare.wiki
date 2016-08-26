O Intel XDK é da [Intel](https://software.intel.com/pt-br/intel-xdk)!

Para nos familiarizarmos com a ferramenta, vamos fazer esse [estudo dirigido](https://github.com/agespucrs/susquare/wiki/Roteiro-do-estudo-dirigido-em-Intel-XDK).

[Link do curso do estudo dirigido](https://www.udemy.com/minicurso-intel-xdk/)


#Setup Intel® XDK Windows e Linux

## Utilizando o Intel XDK nos computadores da AGES:

Abra o prompt de comandos (windows+R e digite "cmd") ou o terminal no linux:

Confira se você tem git no computador: 
> git --version

Caso isso mostre uma versão, parabéns, você tem git.
Caso contrario use esse [link](https://github.com/agespucrs/susquare/wiki/Git)

Ainda no prompt de comandos(Windows) ou terminal(Linux), navegue para uma pasta apropriada e cole o comando abaixo para clonar o projeto na sua maquina.
>git clone https://github.com/agespucrs/susquare-front.git

Se você estiver no windows rode o IntelXDK com o seguinte comando:
>C:\Sof\intel-xdk\bin\xdk.cmd

No Linux, pesquise por IntelXDK e ele vai aparecer na lista de programas instalados.

Isso deve abrir o intel XDK.

Caso você ainda não tenha uma conta no IntelXDK crie uma conforme as instruções que irão aparecer na tela (sign-up) . Essa conta vai ser usada para logar no aplicativo de celular que você deve baixar na [Google Play](https://play.google.com/store/apps/details?id=com.intel.html5tools.apppreview&hl=pt_BR) ou na [App Store](https://itunes.apple.com/br/app/intel-app-preview/id725023841?mt=8) para rodar os apps.

Após criar sua conta agora é hora de rodar o seu Hello World. 
Para isso é preciso tres cosias:

1 - Abrir o projeto que acabamos de clonar.
	
	Para abrir o projeto, no canto inferior esquerdo tem um botão de "OPEN AN INTEL XDK PROJECT", clique nesse botão e ache o arquivo "susquare.xdk" e abra ele. 

2- Conectar o celular no computador.	

2.1 - Colocar o computador e o celular na mesma rede.

	O Intel XDK roda um servidor local para que seja possível visualizar os Apps no seu dispositivo, logo, o computador e o celular que estão sendo usados devem estar na mesma rede. Ja resolvemos isso pra você, ja que não é possivel fazer isso na eduroam ou na PORTAL. 
Então é só conectar na rede:
>SSID: IntelXDK

>Password: tamojunto

3- Na aba Develop, no canto direito, clique em 
>Live Layout Editing >  View On Device over Wifi.

4 - Dentro do aplicativo, com sua conta logada e na mesma rede do seu computador vá na aba Live Layout, tudo deve funcionar.

 Agora é só ser feliz. : )


# GIT No Intel® XDK

Caso você queira integrar o git no Intel® XDK, dê uma olhada nesse [link](http://stackoverflow.com/a/25827460).