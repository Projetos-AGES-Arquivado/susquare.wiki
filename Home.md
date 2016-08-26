# Bem-vindos à wiki do SUSquare!

O Projeto SUSquare nasceu no primeiro semestre de 2016, na disciplina de Modelagem e Projeto de Banco de Dados e teve continuidade na disciplina de Prática na Agência Experimental II.

A motivação para o desenvolvimento do projeto SUSquare é de usar tecnologia para melhorar a gestão pública através da criação de canais de comunicação diretos entre o cidadão e o governo.

Seu objetivo é desenvolver um aplicativo que permita ao cidadão avaliar a qualidade do atendimento prestado por estabelecimentos de saúde, além de auxiliá-lo a cuidar de sua saúde.

## Quem demandou o projeto?

O projeto foi concebido em parceria pela [FACIN](http://www.pucrs.br/)/[PUCRS](http://www.pucrs.br/), por meio da [AGES](http://www.ages.pucrs.br/) e o [Observatório Social de Porto Alegre](http://portoalegre.osbrasil.org.br), entidade não governamental que tem por missão "atuar como instrumento dos cidadãos Portoalegrenses no incentivo à responsabilidade social e monitoramento proativo e preventivo da gestão pública municipal".

## Qual o resultado esperado com o desenvolvimento deste projeto?

Além de produzir uma ferramenta extremamente útil para sociedade, o projeto permitirá aos alunos trabalhar com o que há de mais moderno em desenvolvimento de software.

Baseada em tecnologia de computação na nuvem, a arquitetura do software contempla uma API (Application Programming Interface - Interface de Programação de Aplicativos) baseada em Restful services, banco de dados no-SQL, desenvolvimento mobile multi-plataforma com interface responsiva, ou seja, adaptada para uso em qualquer dispositivo, e tecnologia de georreferenciamento.

Além disso, a turma terá um desafio adicional: usar toda sua criatividade para desenvolver um chatbot capaz de “conversar” com o cidadão e saber como ele se sente em relação ao atendimento recebido.

O uso de chatbots não chega a ser uma novidade na computação, mas a aplicação de modernas técnicas de inteligência artificial os torna uma forte tendência, já que têm a capacidade de “humanizar” nossa relação com a tecnologia.

## O que o aplicativo fará?

Hmmm..., essa pergunta é difícil! Os requisitos iniciais do projeto estão definidos [aqui](https://github.com/agespucrs/susquare/wiki/Requisitos), mas estão sempre sendo evoluídos, pois, vocês sabem, né... o mundo gira!!!

Na nossa Sprint#3 iremos detalhar os requisitos funcionais a partir da análise e projeto da UX (User eXperience - a experiência do usuário). Acompanhe nosso cronograma por [aqui](https://github.com/agespucrs/susquare/wiki/Cronograma-do-projeto).

# Entenda como estamos tocando o projeto

[Nosso processo de desenvolvimento](https://github.com/agespucrs/susquare/wiki/Processo-de-Desenvolvimento)

Embora as tarefas do nosso cronograma mudem bastante, já que reagimos MUITO rapidamente à mudança, temos um deadline bem definido: 02/12/2016!!!

Veja nosso cronograma [aqui](https://github.com/agespucrs/susquare/wiki/Cronograma-do-projeto).

E acompanhe nosso progresso:
- [Waffle](https://waffle.io/agespucrs/susquare) Waffle é o nosso board (somos 100% digitais!!!)
- [Slack](https://susquare.slack.com/messages) E como conversamos o tempo todo, usamos o Slack para nos comunicarmos (#killTheEMail)

# Meetings

Nossas meetings estão documentadas [aqui](https://github.com/agespucrs/susquare/wiki/Meetings).

# Tecnologias que estamos usando

## IDE

Será utilizada a IDE [*Intel XDK*](https://github.com/agespucrs/susquare/wiki/Intel-XDK) para o desenvolvimento mobile. Ela possui integração com o Apache Cordova.

## Container Mobile

No desenvolvimento da camada de apresentação mobile será utilizado o [*Apache Cordova*](https://github.com/agespucrs/susquare/wiki/Apache-Cordova), um _framework_ para desenvolvimento mobile que permite utilizar tecnologias web (HTML, CSS e JavaScript) para desenvolver aplicativos _cross-platform_. Serão geradas versões para Android e iOS.

## Backend

O backend é constituído de uma Restful API.

Na sua construção será utilizado [*Node.js*](https://github.com/agespucrs/susquare/wiki/Node.js), uma linguagem de programação para server-side baseada no V8 (engine javascript de client-side do Chrome), da Google. Node se destaca por ser assíncrona sendo não bloqueador com I/O de dados, além de facilitar a escrita de uma aplicação Web com apenas uma linguagem: JavaScript.

## Sistema de Gerência de Bancos de Dados

Será utilizado o [*MongoDB*](https://github.com/agespucrs/susquare/wiki/Mongo-DB) para garantir a persistência dos objetos Json a serem manipulados pelo Node.js. O MongoDB fornece uma solução _schema-based_ para modelar a aplicação de forma simples e direta. Ele inclui validações, ganchos de lógica de negócio, construção de _query_, _built-in_ _type_ _casting_ e mais...

## Git
Caso você não tenha no seu computador siga esse [tutorial](https://github.com/agespucrs/susquare/wiki/Git).

Vamos ~~tentar~~ seguir o [successful-git-branching-model](http://nvie.com/posts/a-successful-git-branching-model/) para o git. Esse [link](https://gist.github.com/jbenet/ee6c9ac48068889b0912) mostra um pouco mais sobre esse modelo. Qualquer dúvida sobre isso contatar Marcus Kuquert ou Gabriel Machado.