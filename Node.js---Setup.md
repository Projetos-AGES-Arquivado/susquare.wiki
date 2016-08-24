Os computadores da AGES já possuem node.js instalado, mas caso você queira instalá-lo no seu computador, use este artigo!

# Setup do node
Para ver se o node está instalado na sua máquina, siga os seguintes passos:
* Abra o [terminal](https://github.com/agespucrs/susquare/wiki/terminal)
* Digite "node -v"

Uma mensagem similar a esta deve aparecer, apresentando a versão do node instalado:

> v5.4.1

Caso o comando não seja reconhecido, o node não está instalado no seu computador.

## Instalação
### Windows
* Baixe a última versão estável de node.js para Windows neste [site](https://nodejs.org/en/download/)

* Execute o instalador (o arquivo que você acabou de baixar!)

Pronto! Node está pronto para ser usado.

### Linux (Ubuntu, Linux Mint)
* Entre no terminal e digite o seguinte comando:

> curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs

Pronto! Node está pronto para ser usado.
###### Para mais informações acesse este [link](https://nodejs.org/en/download/package-manager/).

### OSX
* Baixe a última versão estável de node.js para OSX neste [site](https://nodejs.org/en/download/);

* Execute o instalador (o arquivo que você acabou de baixar!).

Pronto! Node está pronto para ser usado.

#### Alternativamente...
Baixe pelo terminal, digitando o comando abaixo.

> curl "https://nodejs.org/dist/latest/node-${VERSION:-$(wget -qO- https://nodejs.org/dist/latest/ | sed -nE 's|.*>node-(.*)\.pkg</a>.*|\1|p')}.pkg" > "$HOME/Downloads/node-latest.pkg" && sudo installer -store -pkg "$HOME/Downloads/node-latest.pkg" -target "/"

## Testando a instalação
Para testar a instalação, siga os passos descritos no começo da página ou os abaixo:
* Entre no terminal
* Digite "node"
* Digite "console.log('Hello world!');"

Se a resposta do terminal for a mensagem abaixo, a instalação foi concluída com sucesso!

> Hello world!

Caso o contrário:
# Te vira, magrão.
