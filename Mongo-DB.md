O [*Mongo DB*](https://www.mongodb.com/) é legal!

Para integração entre o Node.js e o MongoDB será utilizado o [Moongose] (http://mongoosejs.com/docs/index.html), um ODM/Driver para o MongoDB.


#Iniciando o MongoDB

Para abrir o servidor, abra o cmd/terminal e digite "mongod".
Para parar o servidor, utilize ctrl + C no cmd/terminal.

Caso não esteja abrindo, é necessário criar a pasta "C://data/db".


#Instalação do MongoDB

## Notebooks pessoais (Windows)

Entre no site do [MongoDB] (https://www.mongodb.com)

Vá em Download (Obs.: Role um pouco para baixo até a àrea de download)

Baixe a "Version" que já vem selecionada. Caso seu computador não seja x64, escolha versão x32.
Durante a instalação, é indicado escolher a opção "Complete"
O Mongo será instalado no diretório "C:\Program Files\MongoDB\Server\3.2\bin".

Para iniciar o MongoDB, é utilizado o "cmd", mas para não precisar entrar na pasta do mongo toda vez que for inicializar, é indicado adicionar variável de ambiente, para isso, siga os passos:

Em Windows 10 (Não deve diferenciar muito):

Ir em Meu Computador > Propriedades > Configurações avançadas do sistemas > Variáveis de ambiente
Em variáveis do sistema, selecionar "Path" e "Editar"

Tem duas maneiras de adicionar:
- Clicar em novo e adicionar o caminho do diretório "C:\Program Files\MongoDB\Server\3.2\bin" e depois OK.

ou

- Clicar em "Editar Texto", em "Valor da variável", ir até o fim, adicionar um ";" (ponto e vírgula) caso já não tenho no final e adicionar o diretorio "C:\Program Files\MongoDB\Server\3.2\bin" seguido de um ";" e depois OK.

Antes de testar o servidor, para atualizar a variável de ambiente, de um logoff e entre novamente ou com o gerenciador de tarefas finalize o "explorer.exe" e o abra novamente.

Antes de abrir o servidor, é necessário criar a pasta "C://data/db".