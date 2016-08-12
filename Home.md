# Bem-vindos à wiki do SUSquare!

Este projeto está sendo conduzido em parceria pela FACIN/PUCRS, por meio da AGES - Agência Experimental de Engenharia de Software - e pelo Observatório Social de Porto Alegre, entidade não governamental que tem por missão "atuar como instrumento dos cidadãos Porto Alegrenses no incentivo à responsabilidade social e monitoramento proativo e preventivo da gestão pública municipal".

# Processo de Desenvolvimento

## Sprint
* Período quinzenal no qual serão trabalhados os requisitos do projeto, decididos durante a Sprint Planning.

## Sprint Planning
* Reunião realizada no primeiro dia de cada Sprint, após a Sprint Review, na qual serão decididos quais serão decididos quais requisitos do projeto serão trabalhados durante a Sprint.

## Sprint Review
* Reunião realizada no primeiro dia de cada Sprint na qual serão revisados o estado dos Requisitos quais foram trabalhados durante a Sprint anterior e discutir o que pode ser feito de maneira melhor na próxima sprint.

## Daily Scrum
* Daily Scrums são "reuniões", de 10 a 15 minutos (no máximo), que acontecerão no começo dos períodos JK da Quarta e Sexta e nas quais cada um informa basicamente 3 coisas:

1. O que foi feito desde a última daily.
2. Se há algo impedindo o avanço do que está fazendo.
3. O que irá trabalhar/continuar trabalhando.

# Ferramentas

## Gerenciamento de Projeto
* [Waffle](https://waffle.io/) é uma ferramenta integrada com as issues e os pull requests do  GitHub. Permite que você interaja com um ou mais repositórios na forma de cartões em um quadro. Trabalhe junto com o seu time em um ambiente amigável que funciona para todos.
[Waffle do projeto.](https://waffle.io/agespucrs/susquare/join)

## Comunicação
* [Slack](https://slack.com/is) é uma ferramenta em nuvem, integrada com o GitHub, que propicia um ambiente de colaboração para a equipe. 
[Slack do projeto.](https://susquare.slack.com/)

# Tecnologia
## Backend
* [Node.js](https://github.com/agespucrs/susquare/wiki/Node.js) é uma linguagem de programação para server-side baseada no V8 (engine javascript de client-side do chrome), da google. Node se destaca por ser assíncrona sendo não bloqueador com I/O de dados. Além de facilitar a escrita de uma aplicação Web com apenas uma linguagem: JavaScript.


##Container e IDE
* [Apache Cordova] (https://cordova.apache.org/) é um _framework_ para desenvolvimento mobile que permite utilizar tecnologias web (HTML, CSS e JavaScript) para desenvolver aplicativos _cross-platform_. A IDE [IntelXDK](https://software.intel.com/pt-br/intel-xdk), que possui integração com o Apache Cordova, será utilizada para o desenvolvimento do projeto.

##Banco de Dados
* [Moongose] (http://mongoosejs.com/docs/index.html) é um ODM/Driver de [_MongoDB_](https://www.mongodb.com/) com modelagem de objetos usado junto do [_Node.js_] (https://github.com/agespucrs/susquare/wiki/Node.js). Ele fornece uma solução _schema-based_ para modelar a aplicação de forma simples e direta. Ele inclui validações, ganchos de lógica de negócio, construção de _query_, _built-in_ _type_ _casting_ e mais...